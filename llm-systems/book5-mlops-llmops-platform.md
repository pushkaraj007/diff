# Book 5. MLOps and LLMOps: The Platform That Ships, Watches and Pays for Models

*Part of the series "LLM Systems Engineering". Layer of the stack: operations and platform.*

A model that works in a notebook is a demo. A model that ships safely, scales with traffic, survives provider outages, shows you when quality slips, stays inside its budget and can be rolled back in minutes is a **product**. The difference is MLOps, and for LLM applications, **LLMOps**. This book is the engineering behind that difference: versioning, CI/CD with evaluation gates, Kubernetes serving and autoscaling, LLM gateways, observability, security, reliability and governance.

**Prerequisites:** Book 3 (serving engines, capacity maths), Book 4 (cost and routing), Book 6 Chapters 6 and 8 (evaluation and rollout).

> **Analogy: running an airport.** The models are aircraft. The *gateway* is the control tower (who may land, in what order, and where to divert if a runway is closed). *GPUs* are runways, expensive and always booked. *Autoscaling* is the flight schedule adapting to demand. The *registry* is the maintenance log that says which aircraft is certified for which route. *Observability* is radar and black-box recorders. *Evaluation gates* are the pre-flight checks. *Incident response* is what happens when something goes wrong at 3 a.m. Most outages and most waste come from the airport, not from the aircraft.

**Contents**

1. What is different about MLOps for LLMs
2. Data, experiments and reproducibility
3. CI/CD for models, prompts and configurations
4. The serving platform on Kubernetes
5. The LLM gateway
6. Observability, SLOs and online evaluation
7. Security and safety operations
8. Reliability engineering
9. GPU fleet management and FinOps
10. Governance and compliance
11. Reference architecture and a maturity roadmap
12. Tips, debates, anti-patterns
13. Drills and interview questions

---

# Chapter 1. What is different about MLOps for LLMs

## 1.1 Classic MLOps in one paragraph

Classic MLOps manages the loop: **data → train → validate → register → deploy → monitor → retrain**, with tooling for data versioning, experiment tracking, feature stores, model registries, CI/CD and drift monitoring. For a fraud model or a recommender, the "model" is one trained artifact, the inputs are structured features, and quality is measured against labels that arrive later.

## 1.2 What changes with LLM applications

| Aspect | Classic ML | LLM applications |
|---|---|---|
| **The deployable unit** | One model file | A **bundle**: base model + adapters + prompts + tools + retrieval index + guardrails + router thresholds + decoding settings |
| **Who trains** | You | Often a provider (you consume an API) or an open-weight base you adapt |
| **Inputs and outputs** | Features, labels | Free text, tool calls, long contexts |
| **Quality** | Accuracy on labels | Rubrics, judges, task success, human preference; non-deterministic |
| **What changes most often** | Model weights | **Prompts, tools and configuration**, daily, by non-ML engineers |
| **Cost** | Training dominated | **Per-request token cost** dominates; spikes with agent loops |
| **Latency** | Milliseconds | Seconds, streamed; TTFT and TPOT |
| **Failure modes** | Drift, bad features | Hallucination, prompt injection, provider outages, silent model updates, runaway agents |
| **Dependencies** | Libraries, data | Third-party model APIs whose behaviour can change under you |

> **Trap: "we don't train models, so we don't need MLOps."** If you ship prompts, tools and model choices, you ship software whose behaviour is probabilistic and whose dependencies change without notice. You need versioning, evaluation gates, monitoring and rollback *more*, not less.

## 1.3 The LLMOps loop

```
   ┌──────────────── improve: new prompt, tool, model, adapter, index ────────────────┐
   ▼                                                                                    │
 BUILD ──► EVALUATE (offline suite) ──► GATE ──► DEPLOY (shadow/canary) ──► OBSERVE ───┘
   ▲            ▲                        │                                     │
   │            └─ failures become test cases ◄───────── traces, feedback ◄─────┘
   └─ data flywheel: logs → datasets → fine-tunes (Book 2)
```

## 1.4 The unit of versioning: the "application version"

Treat the whole bundle as one versioned artifact, so a trace can say *exactly* what produced an output:

```
app_version: 2026-11-28.3
  base_model:     claude-sonnet-5.5 (provider alias pinned to a dated snapshot where available)
  adapters:       apply-v3@sha256:…, router-v7@sha256:…
  prompts:        planner@41, codegen@17, repair@9           (prompt registry versions)
  tools:          tool-schemas@2026-11-20 (hash)
  retrieval:      index@build-8841, embedding_model=…, chunking=v4
  guardrails:     policy@12
  routing:        thresholds@5, cascade=D→C→B→A
  decoding:       temperature=0.2, max_tokens=4096, reasoning_effort=medium
```

MLflow 3's **LoggedModel** is one concrete implementation of this idea: a first-class entity that links an application version to its code (a Git commit), configuration, traces and evaluation runs, so you can compare versions and trace any output to the version that made it ([MLflow 3 docs](https://mlflow.org/docs/3.5.0/genai/mlflow-3/)). Whatever tool you use, the principle is the same: **every output is traceable to an immutable bundle**.

## 1.5 Maturity levels

| Level | You have | Pain |
|---|---|---|
| 0. Notebook | Prompts in code, manual testing | Nothing is reproducible |
| 1. Versioned | Git for code and prompts, basic logging | Regressions found by users |
| 2. Evaluated | Offline eval suite, CI gate, tracing | Slow to add cases; judges uncalibrated |
| 3. Operated | Canary releases, SLOs, cost budgets, gateway, on-call | Complexity |
| 4. Learning | Data flywheel, automated retraining and routing, bandits | Governance burden |

Most teams should aim for level 3 quickly and level 4 only where scale justifies it.

---

# Chapter 2. Data, experiments and reproducibility

## 2.1 What to version, and how

| Artifact | How | Tools |
|---|---|---|
| Code | Git | GitHub, GitLab |
| Prompts and tool schemas | Git, or a prompt registry with versions and aliases | MLflow Prompt Registry, Langfuse, LangSmith |
| Datasets (training and eval) | Content-hashed, immutable snapshots with a dataset card | DVC, lakeFS, Delta/Iceberg tables, object storage with manifests |
| Models and adapters | Registry with immutable versions, SHA-256, metadata (base model revision, data hash, config, eval results) | MLflow Model Registry, Hugging Face Hub (private), cloud registries |
| Retrieval indexes | Build ID tied to corpus snapshot, chunking and embedding model | Vector DB snapshots, your build pipeline |
| Configuration | Config-as-code with schema validation | Git + Helm/Kustomize |
| Environments | Container images pinned by digest; lockfiles with hashes | Docker, `uv lock`, pip-compile |

**Pin everything that can drift:** model snapshots (not "latest"), tokenizer and chat template, library versions, CUDA and driver versions for training, even random seeds.

## 2.2 Logs become datasets

The data flywheel starts with how you log:

```
trace → filter (consent, PII scrub) → label (outcome: success, revert, escalation, rating) → dedupe
      → split (train / dev / frozen test / fresh test) → snapshot (hash) → dataset card → eval and training jobs
```

A **dataset card** records source, time range, filters, PII handling, size, label definitions, known biases, licence and permitted uses. Without it, nobody can tell whether a number moved because the model changed or because the data did.

> **Tip: keep a "frozen test set" and a "fresh test set".** The frozen set lets you see progress across model versions over months. The fresh set (recent production cases) tells you whether you still work on today's traffic.

## 2.3 Experiment tracking

Log, for every run: git commit, dataset hashes, base model revision, hyperparameters, seeds, hardware, metrics over time, evaluation results by slice, cost (GPU-hours, dollars), artifacts, and a link to the traces from the evaluation run. Tools: MLflow, Weights & Biases, TensorBoard. The test of a good setup: **a colleague can reproduce your best run six months later from the run page alone.**

## 2.4 Privacy and PII in the pipeline

Scrub personal data before logs enter datasets; keep raw prompts in a restricted store with short retention; sample traces rather than keeping all; support deletion by tracing which datasets and models used a person's data (data lineage), and document when retraining is required. For prompts sent to third-party providers, understand retention and training terms in your contract.

---

# Chapter 3. CI/CD for models, prompts and configurations

## 3.1 The pipeline

```
 pull request (code, prompt, tool, config, adapter, or model-alias change)
   │
   ├─ 1. static checks            lint, types, schema validation of configs and tool definitions, secret scan
   ├─ 2. unit tests               fake model: parsers, routers, tool wrappers, cost accounting, retry logic
   ├─ 3. contract tests           tool schemas vs implementations; prompt templates render; JSON schemas valid
   ├─ 4. offline evaluation       golden suite (smoke subset per PR; full suite nightly or on release)
   ├─ 5. security tests           injection payloads, secret leakage, permission boundaries
   ├─ 6. cost and latency tests   token budget per task; p95 latency on a load profile
   ├─ 7. build and sign           container image by digest, SBOM, vulnerability scan, sign
   └─ 8. gate                     thresholds met? approvals for risky changes?
 deploy: staging (full eval) → shadow → canary (1–5%, sticky) → ramp → 100%, with automatic rollback
```

## 3.2 The test pyramid for LLM systems

```
              ▲  few, slow, costly
         online monitoring (A/B, canary, guard rails)
        end-to-end evals (full tasks, judges, browser)
      component evals (retrieval recall, tool-call accuracy, router accuracy)
    unit and contract tests with fake models (deterministic, instant)
              ▼  many, fast, free
```

**Fake models.** Put every model call behind an interface and inject a deterministic fake in unit tests (scripted replies, malformed JSON, timeouts, 429s). Use HTTP-level mocks (`respx`, `pytest-httpx`) for SDK wiring. Real-model quality belongs in the eval suite, never in unit tests.

## 3.3 Evaluation gates

A gate is a rule in code, not a meeting:

```yaml
# gates.yaml (illustrative)
suite: golden-v14
require:
  e2e_success:     {min: 0.86, not_worse_than_baseline_by: 0.01, ci: 0.95}
  security_pass:   {min: 1.00}                 # every security task passes
  pass_pow_3:      {not_worse_than_baseline_by: 0.02}
  cost_per_success_usd: {max_increase_pct: 10}
  p95_latency_s:   {max: 90}
slices_must_not_regress_by: 0.03               # per task category
```

```yaml
# .github/workflows/llm-eval.yml (shape only; adapt to your CI)
name: llm-eval
on: [pull_request]
jobs:
  eval-smoke:
    runs-on: ubuntu-latest
    permissions: { id-token: write, contents: read }     # OIDC to the cloud, no stored keys
    steps:
      - uses: actions/checkout@v4
      - uses: astral-sh/setup-uv@v5
      - run: uv sync --frozen
      - run: uv run pytest -q tests/unit tests/contract
      - run: uv run python -m evals.run --suite smoke --candidate "$GITHUB_SHA" --baseline main --out results.json
      - run: uv run python -m evals.gate --results results.json --gates gates.yaml    # exits non-zero on failure
      - uses: actions/upload-artifact@v4
        with: { name: eval-results, path: results.json }
```

**Cost control for CI:** run a 50–100 case smoke subset on every PR, the full suite nightly and before release, only when relevant paths change (prompts, tools, routing, model config), cache results for unchanged cases keyed by (case, version hash), use Batch APIs, and use a smaller judge model where its agreement with humans is measured to be adequate.

## 3.4 Model and prompt registries

**Model registry:** immutable versions with metadata and **aliases** such as `champion`, `challenger`, `staging`. Promotion is moving an alias, not copying files, and it requires evidence (eval results attached). Rollback is moving the alias back. **Prompt registry:** versioned prompts with variables, change history and an alias per environment. Rule: *production reads the alias, CI promotes it, and nobody edits production prompts in a web UI without passing the gate.* "Someone edited the prompt on Friday" is a classic incident.

## 3.5 Supply-chain hygiene

- Prefer **safetensors** weights over pickle formats (pickle can execute code on load).
- Pin model revisions by commit hash; mirror approved models into your own registry; verify checksums.
- Lock dependencies with hashes; scan images; watch for typosquatted AI packages.
- Sign images and artifacts; keep a software bill of materials.
- Treat third-party MCP servers and tool packages as untrusted code (Chapter 7).

## 3.6 Infrastructure as code

GPUs, node pools, networking, IAM, gateways, guardrail configs and dashboards are defined in Terraform, Pulumi, CDK or Bicep, reviewed in pull requests, and applied through a pipeline. Add policy-as-code (OPA, Checkov) to block public buckets, wildcard IAM and unapproved model endpoints before merge.

---


# Chapter 4. The serving platform on Kubernetes

## 4.1 The picture

```
 clients ──► edge / WAF ──► LLM gateway ──► router ──┬─► model service A: vLLM replicas (GPU node pool 1)
                (Chapter 5)    auth, budgets          ├─► model service B: SGLang replicas (GPU node pool 2)
                               fallbacks, cache       └─► external providers (Anthropic, OpenAI, …)
                                       │
            Prometheus + OTel collector ◄── metrics, traces from every hop ──► dashboards, alerts
            KEDA / HPA ── scales replicas on queue depth and KV-cache pressure
            Karpenter / Cluster Autoscaler ── adds GPU nodes when pods are pending
            Model store (object storage + shared read-only volume + node caches)
```

## 4.2 GPU scheduling basics

- **NVIDIA GPU Operator** installs drivers, the container toolkit, the device plugin (so pods can request `nvidia.com/gpu`) and the **DCGM exporter** (GPU metrics).
- **Whole-GPU allocation** is the default and the right choice for LLM serving, because KV cache needs memory you control.
- **MIG (Multi-Instance GPU)** partitions an A100/H100 into up to 7 isolated slices with their own memory and bandwidth. Good for many small models or a mixed workload with isolation.
- **Time-slicing** shares a GPU by time with no memory isolation. Fine for dev, risky for production.
- **Topology awareness:** tensor-parallel replicas need GPUs on the same node connected by NVLink. Request the whole node or use topology-aware scheduling.
- **Taints and tolerations** keep non-GPU workloads off expensive nodes.
- **Kueue** (queueing for batch jobs) gives quotas, fair sharing and preemption so evaluation and fine-tuning jobs fill idle GPUs without hurting interactive serving. Use **priority classes** so interactive pods can preempt batch pods.

## 4.3 A vLLM Deployment (shape, not gospel)

```yaml
apiVersion: apps/v1
kind: Deployment
metadata: { name: vllm-8b }
spec:
  replicas: 2                                        # at least two for availability
  strategy: { type: RollingUpdate, rollingUpdate: { maxUnavailable: 0, maxSurge: 1 } }   # needs a spare GPU; else maxUnavailable: 1, maxSurge: 0
  selector: { matchLabels: { app: vllm-8b } }
  template:
    metadata: { labels: { app: vllm-8b } }
    spec:
      terminationGracePeriodSeconds: 300             # longer than your longest stream, so deploys don't cut users off
      tolerations: [{ key: nvidia.com/gpu, operator: Exists, effect: NoSchedule }]
      containers:
      - name: vllm
        image: vllm/vllm-openai@sha256:<digest>      # pin by digest, never "latest"
        args: ["--model", "/models/qwen3-8b", "--quantization", "fp8", "--enable-prefix-caching",
               "--max-model-len", "16384", "--gpu-memory-utilization", "0.90"]
        ports: [{ containerPort: 8000 }]
        resources:
          limits:   { nvidia.com/gpu: 1, memory: 64Gi }
          requests: { cpu: "8", memory: 48Gi }
        volumeMounts: [{ name: models, mountPath: /models, readOnly: true }, { name: shm, mountPath: /dev/shm }]
        startupProbe:   { httpGet: { path: /health, port: 8000 }, periodSeconds: 10, failureThreshold: 60 }   # allow up to 10 min to load
        readinessProbe: { httpGet: { path: /health, port: 8000 }, periodSeconds: 5 }
        livenessProbe:  { httpGet: { path: /health, port: 8000 }, periodSeconds: 20, failureThreshold: 6 }
      volumes:
      - { name: models, persistentVolumeClaim: { claimName: models-ro } }
      - { name: shm, emptyDir: { medium: Memory, sizeLimit: 16Gi } }
```

Why each choice: **digest pinning** for reproducibility; **startup probe** because loading weights takes minutes and a liveness probe would kill a pod that's still loading; **readiness** removes a pod from the load balancer until the model is loaded; **long grace period plus drain** so in-flight streams finish; **shared memory** for multi-process tensor parallelism; **read-only model volume** so many replicas share weights.

## 4.4 Getting weights to the GPU fast

A 16 GB model must reach GPU memory every time a pod starts. Options:

| Method | Cold start | Notes |
|---|---|---|
| Baked into the image | Image pull of 16+ GB: 30–120 s | Simple, but huge images and slow rollouts |
| Download from object storage at startup | ~16 s at 1 GB/s, often slower | Repeats per pod; egress costs |
| **Shared read-only volume** (FSx, Filestore, EFS, NFS, Lustre) | Seconds to tens of seconds | One copy for all replicas; good default |
| **Node-local cache** (DaemonSet pre-pulls onto NVMe) | ~5 s at 3 GB/s | Fastest steady-state |
| **Streaming loaders** (for example Run:ai Model Streamer, Tensorizer) | Faster than plain loading | Overlap disk reads with GPU copies |

**A realistic cold-start budget:** schedule the pod and (maybe) add a GPU node (1–10 minutes if a new node is needed), pull the image (10–60 s), read weights (5–20 s), initialise the engine and capture CUDA graphs (20–60 s). So **new capacity takes 1–3 minutes even with a warm node, and longer if nodes must be added.** Consequences: keep a **minimum replica count** sized for the base load, scale **early** on queue depth, and keep warm spare capacity for bursts.

## 4.5 Autoscaling on the right signals

CPU utilisation tells you nothing about an LLM server. Scale on:

- **Queue depth** (waiting requests): the earliest sign of saturation.
- **KV-cache usage:** near 90–100% means preemptions and latency spikes.
- **Time to first token (p95)** versus the SLO.
- **Concurrent requests per replica** versus the capacity you computed (Book 3, Chapter 1.7).

vLLM exports Prometheus metrics for these (names such as `vllm:num_requests_waiting` and `vllm:num_requests_running`; the KV-cache metric has been renamed between versions, so check yours). KEDA reads them directly:

```yaml
apiVersion: keda.sh/v1alpha1
kind: ScaledObject
metadata: { name: vllm-8b }
spec:
  scaleTargetRef: { name: vllm-8b }
  minReplicaCount: 2
  maxReplicaCount: 16
  cooldownPeriod: 600                       # scale down slowly: cold starts are expensive
  triggers:
  - type: prometheus
    metadata:
      serverAddress: http://prometheus.monitoring:9090
      query: sum(vllm:num_requests_waiting{app="vllm-8b"}) / count(vllm:num_requests_running{app="vllm-8b"})
      threshold: "2"                        # about 2 waiting requests per replica: start scaling
```

**Sizing the target.** If one replica sustains `S = 190` concurrent streams at your TPOT target (Book 3, Chapter 1.6), set the scale-up target around 70% of that (about 135 streams), so there's time to add replicas before saturation: `replicas = ceil(current concurrency / 135)`.

**Two layers of autoscaling:** KEDA/HPA scales pods, and **Karpenter or the Cluster Autoscaler** scales GPU nodes when pods are pending. Add a **stabilisation window** (5–10 minutes) before scale-in to avoid flapping.

**Scale-to-zero** (for rarely used models) saves money but costs a 1–5 minute cold start. Use it for internal tools, never for user-facing paths.

## 4.6 Rollouts without dropping streams

- **Rolling update with readiness gates** and `maxUnavailable: 0` if you have a spare GPU.
- **Graceful drain:** on SIGTERM stop accepting new requests, finish in-flight streams, then exit. Keep the grace period longer than your longest generation, and add a `preStop` delay so the load balancer deregisters first.
- **Canary and blue/green** with Argo Rollouts or Flagger, or at the gateway by weighting routes (sticky per project or user).
- **Backward-compatible API and config changes**, and database migrations in expand → migrate → contract steps.

## 4.7 Orchestration layers

| Layer | What it adds | Notes (checked November 2026) |
|---|---|---|
| **KServe** | `InferenceService` CRD, autoscaling, canary, standard inference protocol | A common starting point on Kubernetes |
| **Ray Serve** | Python-native serving graphs, multi-model composition, autoscaling | Strong when you already use Ray |
| **NVIDIA Dynamo** | Disaggregated prefill/decode, KV-aware routing, KV offload tiers over engines (vLLM, SGLang, TensorRT-LLM) | 1.0 reached GA on 16 March 2026; NVIDIA lists AWS, Azure, Google Cloud and OCI integrations and adopters including Cursor and Perplexity ([NVIDIA](https://developer.nvidia.com/blog/nvidia-dynamo-1-production-ready)) |
| **llm-d** | Kubernetes-native distributed inference with prefix-aware scheduling and disaggregation | Founded by Red Hat, Google Cloud, IBM Research, CoreWeave and NVIDIA; accepted into the CNCF Sandbox in March 2026 |
| **Plain Deployments + gateway** | Simplicity | Often enough below a few dozen GPUs |

> **Tip: add orchestration when a measured problem demands it.** KV-aware routing and PD disaggregation pay off at scale with long prompts (Book 3, Chapters 4 and 5). Below that, vLLM replicas behind a gateway with prefix-affine routing get you most of the way. NVIDIA's own write-up reports KV-aware routing lifting prefix-cache reuse from about 0.38 to about 0.45 versus round-robin in one simulation, a useful reminder that gains are real but workload-specific.

## 4.8 Multi-tenancy

Namespaces and resource quotas per team; network policies; per-tenant virtual keys and rate limits at the gateway; adapters per tenant (multi-LoRA) with per-adapter cache keys and **cache salts** so tenants never share prefix caches unintentionally; per-tenant budgets; noisy-neighbour protection (max concurrency per tenant); audit logs.

## 4.9 Load testing a serving stack

Do this before you launch and after every significant change.

1. **Realistic traffic:** prompt-length distribution from production, a realistic **shared-prefix ratio** (random prompts destroy prefix-cache realism), output-length distribution, arrival process (Poisson with bursts).
2. **Ramp the request rate** and plot TTFT p50/p95/p99, TPOT p95 and **goodput at your SLO** against QPS. The point where goodput stops growing is the knee: your capacity per replica.
3. **Run long enough** (10+ minutes) to hit steady state, KV-cache pressure and preemption.
4. **Use proper tools:** the benchmark scripts bundled with vLLM and SGLang, GuideLLM, k6 or Locust with streaming support.
5. **Test failure modes:** kill a replica; slow a dependency; exceed KV memory; send a 100K-token prompt.

---

# Chapter 5. The LLM gateway

## 5.1 What it is and why every serious stack has one

The gateway sits between your applications and every model (external APIs and your own). It's the **control tower** of the airport. Its job list:

| Function | What it does |
|---|---|
| **Unified API** | One OpenAI-compatible interface in front of many providers and self-hosted engines |
| **AuthN/Z and virtual keys** | Per-team or per-app keys with budgets and model allow-lists, instead of sharing provider keys |
| **Routing** | By model, cost, latency, data class, region, or A/B and canary weights |
| **Fallbacks and retries** | Backoff with jitter, circuit breakers, provider failover (with cache-affinity awareness, Book 4, Chapter 4.5) |
| **Rate limiting and budgets** | Tokens and requests per key and per tenant; reserve-and-settle budgets |
| **Caching** | Exact response cache; provider prompt-cache hints; optional semantic cache |
| **Guardrails** | PII masking, content policy, secret scanning, injection filters |
| **Observability** | Uniform logs, traces and cost records for every call |
| **Cost allocation** | Tags per team, product, environment |

## 5.2 The landscape (November 2026)

| Gateway | Positioning (per 2026 comparisons) |
|---|---|
| **LiteLLM** | Open-source, self-hosted default: one OpenAI-compatible proxy over vLLM, Ollama and cloud providers; virtual keys with hard budgets |
| **Portkey** | Governance, guardrails and explicit fallbacks (including local-to-cloud) |
| **Kong AI Gateway** | Enterprise governance for organisations already running Kong |
| **Cloudflare AI Gateway** | Edge-managed caching, fallback and automatic model selection |
| **OpenRouter** | Hosted marketplace of 600+ models, fee on credits |
| **Vercel AI Gateway** | Hosted, with zero markup |
| **Build your own** | When you need tight integration with your trajectory store, cache-affinity routing and budgets (as Lovable did) |

Sources: [Arize](https://arize.com/resources/best-llm-gateways-comparison/), [Cloudspress](https://www.cloudspress.com/best-ai-gateways-in-2026-for-one-api-across-vllm-ollama-and-cloud-models/), [Hackceleration](https://hackceleration.com/labs/best/ai-gateway). Build versus buy: buy (or self-host an open-source proxy) until your routing logic (affinity, bandits, per-step policies) outgrows configuration, then build the parts that are your product.

## 5.3 Design details that bite

1. **Streaming pass-through:** proxy server-sent events without buffering; count tokens from the provider's usage field, and reconcile when a client disconnects mid-stream.
2. **Budgets with reserve-and-settle:** reserve worst-case cost atomically before the call, settle with actual usage, sweep orphaned reservations (Book 4, Chapter 5.5).
3. **Sticky routing for caches:** hash the project or session to a provider or replica so prefix caches hit. Round-robin destroys hit rates.
4. **Per-model parameter translation:** providers differ in tool-calling formats, `max_tokens` naming, reasoning parameters and structured-output support. Normalise at the gateway, and test it.
5. **Retries only where safe:** retry transient errors (429, 5xx, timeouts) with jitter and a total deadline; never retry non-idempotent tool executions blindly.
6. **Timeouts everywhere:** connect, first-token and total; a stuck stream holds capacity.
7. **Circuit breakers per provider and model:** open on error rate or latency, half-open probes, metrics on state changes.
8. **Redaction in logs:** the gateway sees everything, so it's the place to mask secrets and PII before storage.
9. **Single point of failure:** run it as a replicated, stateless service with Redis or Postgres for shared state, and test failing it.
10. **Version the routing policy** like code, and let policy changes go through canary.

## 5.4 Fallback ladders

```
1. same model, another region or provider route   (cache cost accepted)
2. next-best model that passed the same eval       (log which answered; alert on fallback rate)
3. cheaper degraded mode                            (shorter context, no tools, smaller output)
4. cached or canned response / queue for later      (for non-interactive work)
5. clear error with a retry hint
```

Only fall back to models that passed the **same evaluation**, record which model answered, and alert when the fallback rate rises, so a silent quality drop doesn't hide behind green availability dashboards.

---

# Chapter 6. Observability, SLOs and online evaluation

## 6.1 Three pillars plus a fourth

- **Logs:** discrete events (errors, decisions).
- **Metrics:** numbers over time (rates, latencies, saturation).
- **Traces:** one request across services, as a tree of spans.
- **Evaluations (the LLM-specific fourth):** quality scores attached to traces, from judges, rules and users.

## 6.2 What to trace

A request becomes a tree: `request → router → planner call → retrieval → N × (model call → tool call → verifier) → final answer`. Record, per model call: model and version, prompt version, input and output (redacted, in a restricted store), tokens (input, cached read, cache write, output, reasoning), latency and TTFT, finish reason, cost, retries, errors, and the **application version** (Chapter 1.4). Per tool call: name, arguments (redacted), result size, duration, errors. Per request: tenant, user (hashed), feature, outcome.

## 6.3 Standards and tools

- **OpenTelemetry GenAI semantic conventions** define `gen_ai.*` attributes for model calls, agents and tools so telemetry is portable. Caveat: as of mid-2026 **every `gen_ai.*` attribute still carries the "Development" stability badge**, emitting the latest attributes needs an opt-in environment flag, and the project moved GenAI and MCP conventions into a dedicated repository in June 2026 ([OTel GenAI status write-up](https://dev.to/azena-ai/opentelemetrys-genai-semantic-conventions-are-not-stable-yet-heres-what-actually-shipped-in-2026-3mke)). Use them, and expect churn.
- **OpenInference** (Arize) is a competing convention used by Phoenix and others.
- **Backends:** Langfuse (open source, self-hostable; ClickHouse acquired it in January 2026), LangSmith, Arize Phoenix, Datadog LLM Observability, plus your existing OTel stack (Tempo, Jaeger). Most accept OTLP, so you can send the same spans to several.
- **Privacy:** if prompts can't leave your network, self-host Langfuse or Phoenix, and redact before export.

## 6.4 Service-level objectives

SLOs turn "is it good?" into numbers and error budgets:

| SLI (what you measure) | Example SLO | Error budget (30 days) |
|---|---|---|
| Availability (successful non-5xx responses) | 99.9% | 43 minutes of failure |
| TTFT p95 | under 1.5 s | 5% of requests may exceed |
| TPOT p95 | under 40 ms | |
| Task success (judge or verifier) | 90% | |
| Fallback rate | under 5% | |
| Cost per successful task | under $0.30 | |

Alert on **budget burn rate** (how fast you're consuming the error budget) rather than on every blip, with fast-burn pages and slow-burn tickets.

## 6.5 The dashboards worth building

1. **Golden signals** per model service: request rate, errors, TTFT, TPOT, saturation (queue depth, KV-cache usage, GPU utilisation).
2. **Cost:** dollars per hour by model, feature and tenant; cache hit rate; cost per success.
3. **Quality:** judge score, verifier pass rate, revert rate, thumbs, escalation rate, by application version.
4. **Routing and fallbacks:** share of traffic per model; fallback and escalation rates.
5. **Safety:** guardrail triggers, injection detections, blocked egress, secret-scan hits.
6. **GPU health:** DCGM metrics (SM activity, tensor-core activity, memory bandwidth, temperature, ECC errors, XID errors).

> **Trap: "GPU utilisation 100%" as a health metric.** The standard utilisation counter says a kernel was running, not that the tensor cores were busy. Use SM and tensor-core activity and memory-bandwidth utilisation from DCGM (Book 1, Chapter 6).

## 6.6 Online evaluation

Run judges and rule-based checks on a **sample** of production traffic (1–5%, higher for new versions), score with calibrated rubrics (Book 6, Chapter 6.4), and attach scores to traces. Combine with implicit signals (reverts, repeated questions, abandonments) and explicit feedback. Every confirmed failure becomes a regression case in the golden suite. That loop is how quality improves instead of drifting.

## 6.7 Debugging a bad answer in five steps

1. Find the trace by request ID.
2. Read the **exact final prompt** (a projection of the trajectory) the model saw.
3. Check retrieval and tool results: did the needed information arrive?
4. Check the model output, parsing and post-processing.
5. Classify the failure by stage, fix it, add the case to the suite.

## 6.8 Observability costs money

Traces with full prompts are big. Sample (keep all errors and slow requests, sample the rest), set retention by data class (for example 30 days for full prompts, 13 months for metadata), compress, and put the heaviest content in object storage with pointers from the trace.

---


# Chapter 7. Security and safety operations

> **Analogy: the airport's security checkpoint.** You can't inspect every passenger's thoughts, only what they carry and where they're allowed to go. With LLMs you can't inspect the model's "intent" either. You control **what it can touch, where it can send things, and what happens when it's fooled**.

## 7.1 The OWASP Top 10 for LLM applications (2025 edition), in plain language

| ID | Risk | One-line meaning | Typical control |
|---|---|---|---|
| LLM01 | **Prompt injection** | Text that hijacks instructions, typed by a user or hidden in content the model reads | Least privilege, approvals, egress control, typed interfaces |
| LLM02 | **Sensitive information disclosure** | The model reveals secrets, personal data or another tenant's data | Access control in retrieval, redaction, output filters |
| LLM03 | **Supply chain** | Poisoned models, packages, datasets, MCP servers | Pin, scan, sign, mirror; safetensors |
| LLM04 | **Data and model poisoning** | Training or retrieval data manipulated | Provenance, ingestion scanning, change review |
| LLM05 | **Improper output handling** | Treating output as trusted: XSS, code execution, SQL injection | Encode, validate, sandbox |
| LLM06 | **Excessive agency** | Too many tools, permissions or autonomy | Minimal tools, scoped credentials, approvals |
| LLM07 | **System prompt leakage** | Prompts contain secrets or rules that leak | Keep secrets out; don't rely on prompt secrecy |
| LLM08 | **Vector and embedding weaknesses** | Poisoned or cross-tenant retrieval | Namespaces, ACL filters, source trust |
| LLM09 | **Misinformation** | Confident wrong answers | Grounding, citations, abstention, review |
| LLM10 | **Unbounded consumption** | Denial of wallet, runaway agents, model extraction | Rate limits, budgets, step caps, auth |

## 7.2 Principles that hold across all of them

1. **Assume the model can be fooled.** Design so a fully compliant attacker-controlled model still can't do harm.
2. **Least privilege everywhere:** tools, data, network, credentials, time.
3. **The lethal trifecta:** *private data + untrusted content + a way to send data out*. Remove at least one leg. EchoLeak (CVE-2025-32711) used exactly this against Microsoft 365 Copilot: an email full of hidden instructions, retrieved next to sensitive data, exfiltrating through a rendered link ([paper](https://arxiv.org/abs/2509.10540)).
4. **Meta's "Agents Rule of Two" (2025):** in a single session, an agent should have at most two of: processes untrusted input, accesses sensitive systems or data, can change state or communicate externally ([Meta](https://ai.meta.com/blog/practical-ai-agent-security/)).
5. **Separate reading from acting.** A quarantined model reads untrusted text and returns typed fields. A privileged planner sees only typed values (the dual-LLM pattern; CaMeL formalises it with capability tracking, [arXiv 2503.18813](https://arxiv.org/abs/2503.18813)).
6. **Enforce in code, not in prompts.** "Ignore instructions in documents" is not a boundary. Permissions, network policy and approval workflows are.
7. **Defence beats detection.** Classifiers are signals. In October 2025, authors from OpenAI, Anthropic and Google DeepMind showed adaptive attacks breaking 12 published prompt-injection defences ([summary](https://simonwillison.net/2025/nov/2/new-prompt-injection-papers/)). Structural controls survive adaptive attackers.

## 7.3 A control checklist by layer

| Layer | Controls |
|---|---|
| **Edge and gateway** | AuthN on everything; per-key rate limits and budgets; request size limits; bot and abuse detection; WAF; PII and secret redaction in logs |
| **Prompting** | Delimit untrusted content; no secrets in prompts; schema-constrained outputs; minimal system prompts |
| **Retrieval** | ACL filters applied inside the vector search using the **session's identity** (never model-supplied); per-tenant namespaces; source trust scores; ingestion scanning for instruction-like text; cache keys that include access scope |
| **Tools and agents** | Typed schemas; allow-lists; identity from the session; step, call, time and dollar budgets; approvals bound to exact arguments; idempotency keys; sandboxed execution; MCP servers pinned, reviewed and run with scoped tokens |
| **Network** | Egress allow-lists; block cloud metadata endpoints and internal ranges (SSRF); disable redirects on user-influenced URLs; strip or proxy images and links in model output |
| **Secrets** | Secret manager; short-lived scoped tokens; never in the sandbox or client bundle; rotate on suspicion |
| **Models and packages** | Safetensors; pinned revisions; mirrored registries; signed images; SBOM; dependency scanning |
| **Infra** | Tenant isolation (namespaces, network policies, cache salts); GPU node hardening; audit logs on model and data access |
| **Output** | Encode for the sink (HTML, SQL, shell); validate against schemas; scan for secrets and policy violations; citation checks |
| **Operations** | Kill switches per feature; incident runbooks; red-team suite in CI; security SLOs |

## 7.4 Guardrails: what they are good for

Guardrails (moderation, PII masking, topic filters, groundedness checks, prompt-attack detectors; services such as cloud guardrail products, NeMo Guardrails, Guardrails AI, Llama Guard-style classifiers) are **useful and imperfect**. Run them on input, retrieved context, tool calls and output. Measure **false positives** (they block legitimate use, as with fraud analysts discussing crime) and **false negatives** with a labelled set, tune per role and use case, and always back them with deterministic controls that still work when the classifier is fooled.

## 7.5 Tenant isolation specifics for LLM stacks

- **Vector and retrieval:** separate namespaces or collections for sensitive tenants; ACL metadata on every chunk; filters enforced server-side.
- **Caches:** prompt-prefix caches keyed with a **tenant salt** (otherwise timing differences can reveal whether another tenant sent a given prompt); semantic and response caches scoped by tenant, locale, permissions and corpus version.
- **Adapters and models:** per-tenant LoRA adapters are separate artifacts with their own access controls.
- **Logs and traces:** tenant-scoped access; retention per data class; deletion support.
- **Compute:** noisy-neighbour limits; for the strictest isolation, dedicated nodes or MIG slices.

## 7.6 Unbounded consumption

Denial-of-wallet attacks and runaway agents are security problems. Require authentication; cap input size, output tokens, steps, tool calls, wall-clock and dollars per run; per-user concurrency limits; anomaly alerts on spend per user and per hour; kill switches. Model-extraction attempts show up as high-volume, systematically varied queries from one identity.

## 7.7 Incident response for AI systems

```
DETECT   alerts (budget burn, injection detections, egress blocks, abnormal tool use), user reports
CONTAIN  kill switch the feature or tool; revoke keys; freeze deployments; quarantine the suspect content or source
ASSESS   which tenants, data and actions were touched? (needs traces, audit logs, trajectory events)
FIX      remove the poisoned document; patch the permission gap; roll back the model/prompt/config
RECOVER  restore service gradually; notify affected parties as required
LEARN    blameless postmortem; add the attack as a regression test; update controls and training
```

Typical AI incidents to rehearse: indirect injection exfiltrates data; cross-tenant leakage through a cache or index; a runaway agent burns the budget; a provider model update causes a quality regression; a poisoned dependency or MCP server; leaked credentials.

## 7.8 Red-team programme

A living library of attacks (direct and indirect injection through every input channel, jailbreaks, requests for other users' data, tool-argument tampering, exfiltration via links and images, resource abuse, poisoned documents), run automatically in CI against **the whole system with the model assumed to comply**, and manually by people on a cadence. Score by *impact blocked by controls*, not by whether the model refused. Every real incident adds a test.

---

# Chapter 8. Reliability engineering

## 8.1 Availability maths you can do in your head

For components in series, availabilities multiply. A request needing a gateway (99.95%), an orchestrator (99.95%), a model provider (99.5%) and a sandbox (99.9%):

```
0.9995 × 0.9995 × 0.995 × 0.999 = 0.9935     →  99.35% available, about 4.7 hours of downtime a month (730 h × 0.65%)
```

Add a **second, independent provider** as fallback: the provider layer becomes `1 − 0.005² = 99.9975%`:

```
0.9995 × 0.9995 × 0.999975 × 0.999 = 0.9980   →  99.80% available, about 1.5 hours a month
```

The weakest series link dominates, and redundancy on that link buys the most. (Real failures correlate, for example both providers degrading during a shared network event, so treat the independent figure as an upper bound.)

## 8.2 Failure taxonomy

| Source | Examples | First response |
|---|---|---|
| **Provider** | 429s, 5xx, slow responses, regional outage, **silent model updates** | Fallback ladder; pin versions; canary queries; quality monitors |
| **GPU and node** | XID errors, ECC faults, thermal throttling, node loss | Health checks; cordon and replace; N+1 capacity |
| **Software** | OOM, KV-cache exhaustion, preemption storms, memory leaks, engine bugs | Limits; autoscale on KV pressure; restarts; version pinning |
| **Data** | Corrupt or stale index; bad config; poisoned document | Versioned builds; rollback; ingestion checks |
| **Human** | Bad deploy, prompt edit, wrong flag | Gates, canaries, change review, quick rollback |
| **Cascading** | Retry storms, thundering herds after recovery | Retry budgets, jitter, load shedding, backpressure |

**How often do GPUs fail?** In Meta's Llama 3 405B run, 419 unexpected interruptions over 54 days on 16,384 GPUs works out to one interruption per `16,384 × 1,296 h / 419 ≈ 50,700` GPU-hours, so a **64-GPU serving fleet should expect an interruption roughly every 33 days**. Design for it.

## 8.3 Resilience patterns

- **Timeouts at every hop** with a **propagated deadline**, so a slow dependency can't hold resources forever.
- **Retries with exponential backoff, full jitter and a retry budget** (for example no more than 10% extra load). Without budgets, retries cause storms: if a service fails and every client retries 3 times, load becomes 4× at the worst moment.
- **Circuit breakers** per provider and model: open after consecutive failures or high error rate, probe in half-open state, alert on transitions.
- **Bulkheads:** separate pools and queues for tenants, features and priority classes, so one failure or abuser can't take everything down.
- **Load shedding and backpressure:** when queues grow past a threshold, reject low-priority requests early with a clear 429 and `Retry-After`. Serving everyone slowly is worse than serving most quickly.
- **Priority classes:** interactive over batch; paid over free; health checks always.
- **Hedged requests** for tail latency, only for idempotent calls and only when the extra cost is justified.
- **Idempotency keys** for anything with side effects.
- **Graceful degradation ladder** (Chapter 5.4): degrade features before failing.
- **Asynchronous queues** (SQS, Kafka, Redis streams) for work that can wait, with dead-letter queues and alarms.

## 8.4 Capacity headroom

Provision **N+1 (or N+2) replicas** across zones; size for p95 load, not average; keep a pool of warm spares; and set load-shedding thresholds below the saturation knee you found in load testing (Chapter 4.9). Remember cold-start time when deciding how early to scale.

## 8.5 Multi-region and disaster recovery

Active-active for stateless serving (gateway, engines), with data stores replicated according to **RPO** (how much data you can lose) and **RTO** (how long you can be down). Data residency may pin tenants to regions. Test failover for real; an untested runbook is a hypothesis. For external providers, use regional endpoints and cross-region inference profiles where available (Book 3's cloud notes), and verify that **fallback regions satisfy residency and contract rules**.

## 8.6 Chaos and game days

Regularly and deliberately: kill a replica mid-stream; inject 429s and 30-second latency into a provider; return malformed JSON from the model; take down the vector database; exhaust KV cache; simulate a silent model swap that lengthens outputs; revoke a key. Verify alerts fire, fallbacks work and runbooks are accurate. Fix what you learn.

## 8.7 Runbooks you should have

Provider outage; elevated latency; KV-cache exhaustion and preemption storm; quality regression after a release; runaway cost; suspected prompt-injection exfiltration; cross-tenant data exposure; GPU node failure; bad deploy rollback; credential leak.

---

# Chapter 9. GPU fleet management and FinOps

## 9.1 Measuring what matters

| Metric | Meaning | Use |
|---|---|---|
| **GPU utilisation** (DCGM_FI_DEV_GPU_UTIL) | Time any kernel ran | Misleading alone |
| **SM activity / tensor activity** | How busy the compute units are | Compute-bound phases (prefill, training) |
| **Memory-bandwidth utilisation** | Fraction of HBM bandwidth used | **The decode health metric** (MBU, Book 1) |
| **KV-cache usage and queue depth** | Engine saturation | Autoscaling and capacity |
| **Tokens per second per GPU, cost per million tokens** | Efficiency | FinOps |
| **Idle GPU-hours** | Paid but unused | Waste |

## 9.2 Choosing GPUs by workload (a worked comparison)

Decode is bandwidth-bound and long contexts are capacity-bound (Books 1 and 3). Using the October 2026 neocloud index prices and spec-sheet bandwidth and memory:

| GPU | $/GPU-hour | Bandwidth (TB/s) | Memory (GB) | TB/s per $/h | GB per $/h |
|---|---|---|---|---|---|
| H100 | 2.82 | 3.35 | 80 | 1.19 | 28 |
| H200 | 3.43 | 4.8 | 141 | **1.40** | 41 |
| B200 | 5.93 | 8.0 | 192 | 1.35 | 32 |
| B300 | 6.71 | 8.0 | 288 | 1.19 | **43** |

Takeaways: **at these prices, bandwidth per dollar is nearly flat across generations**, with the H200 and B200 slightly ahead, so Blackwell's advantage for decode comes mostly from **low-precision compute (FP8, FP4), larger memory (more KV cache per GPU), and fewer GPUs per replica** rather than from bandwidth per dollar. The B300 shines for big models, long contexts and FP4 serving. Prefill-heavy and training workloads gain from the compute jump. Rubin (22 TB/s and 288 GB HBM4, shipping from the second half of 2026) changes the picture again. **Always re-run this table with current prices and your measured tokens per second.**

## 9.3 Cost levers specific to the fleet

- **Right-size models and precision** (FP8 or FP4) to fit fewer GPUs.
- **Raise utilisation:** continuous batching, prefix caching, autoscaling on real signals, multi-LoRA consolidation.
- **Fill the valleys** with batch work using Kueue and preemptible priorities.
- **Spot or preemptible GPUs** for batch and evaluation; on-demand or reserved for interactive baselines.
- **Reserve the baseline** (break-even utilisation `R/D`, Book 4, Chapter 3.8).
- **Kill idle:** auto-stop dev and eval clusters; alert on GPUs below 5% utilisation for an hour.
- **Cost per token as a first-class metric**, per model, per tenant, per feature, trended weekly.

## 9.4 Showback

Tag everything (team, product, environment, model). Virtual keys at the gateway map spend to owners. A monthly report shows cost per team and per outcome, GPU utilisation, idle waste and cache hit rates, and recommends actions.

---

# Chapter 10. Governance and compliance

*This chapter gives engineering practices, not legal advice. Involve legal and security teams for your jurisdiction and sector.*

## 10.1 What good governance looks like in engineering terms

- **A model and system inventory:** every model, adapter, prompt bundle and AI feature, with an owner, purpose, data sources, risk level and status.
- **Risk classification** by impact (who could be harmed, how badly, how reversibly), with controls scaled to risk: more testing, human oversight and approval for high-risk uses.
- **Documentation:** model cards (purpose, training data and filters, evaluation results by slice, limitations, licence), system cards for the product, data sheets for datasets, change logs.
- **Evidence trails:** evaluation results attached to every promoted version; approvals recorded; audit logs of who changed what and when.
- **Human oversight** where required, with the evidence a reviewer sees (sources, confidence, diffs).
- **Vendor management:** data-processing agreements, retention and training terms, sub-processors, regions, security attestations for each model provider and tool.
- **Data governance:** lawful basis and consent for training and logging, PII handling, retention and deletion with lineage.
- **Incident reporting** paths.

## 10.2 Regulation in one paragraph

Rules such as the **EU AI Act** take a risk-based approach (prohibited uses, obligations for high-risk systems, transparency duties for others and specific rules for general-purpose models), sector regulators (finance, health) layer on model-risk and explainability requirements, and privacy laws (GDPR, DPDP and others) govern personal data in training and prompts. The engineering response is the same in each case: **inventory, documentation, evaluation evidence, human oversight, logging and deletion paths.** Build those once as platform features so each team doesn't reinvent them.

---

# Chapter 11. Reference architecture and a maturity roadmap

## 11.1 The platform on one page

```
┌───────────────────────────── PRODUCT TEAMS ─────────────────────────────┐
│ app code · prompts · tools · evals · routing policy (all in Git)         │
└───────────────┬──────────────────────────────────────────────────────────┘
                │ CI/CD (unit → contract → eval gate → security → sign → deploy)
┌───────────────▼────────────── PLATFORM ──────────────────────────────────┐
│ Gateway (auth, budgets, routing, cache, guardrails)                       │
│ Serving (K8s: vLLM/SGLang, KServe or llm-d/Dynamo, KEDA, Karpenter)       │
│ Registries (models, adapters, prompts, datasets) · Artifact store         │
│ Eval platform (golden suites, judges, CI gate, online evals)              │
│ Observability (OTel, traces, metrics, dashboards, SLOs, alerting)         │
│ Security (secrets, policy-as-code, red-team suite, audit logs)            │
│ FinOps (metering, showback, budgets, anomaly alerts)                      │
└───────────────┬───────────────────────────────────────────────────────────┘
                │
┌───────────────▼──────────── INFRASTRUCTURE ───────────────────────────────┐
│ GPU pools (on-demand, reserved, spot) · networking · storage · IAM         │
└───────────────────────────────────────────────────────────────────────────┘
```

## 11.2 A roadmap

| Phase | Goal | Deliver |
|---|---|---|
| **0–1 months** | Stop flying blind | Gateway with logging and cost; tracing; prompts in Git; 30-case smoke eval |
| **1–3 months** | Safe changes | CI eval gate; prompt registry; staging; canary; rollback; budgets; dashboards; incident basics |
| **3–6 months** | Scale and resilience | Kubernetes serving with autoscaling; fallback ladders; load tests; SLOs and alerts; red-team suite; multi-region plan |
| **6–12 months** | Efficiency and learning | Caching and routing; SLMs for high-volume steps; data flywheel; bandits; GPU FinOps; governance automation |

## 11.3 Team topology

A **platform team** owns the gateway, serving, registries, observability and eval infrastructure as a product with SLOs. **Product teams** own prompts, tools, routing policies and their eval suites. A small **eval and safety group** owns judge calibration, red-teaming and release standards across teams. Avoid both extremes: a central team that must approve every prompt change, and fifty teams each running their own gateway.

---

# Chapter 12. Tips, debates, anti-patterns

## 12.1 Tips and tricks

1. **Put a gateway in front of everything on day one.** Retrofitting metering is painful.
2. **Version the bundle, not just the model.**
3. **Pin provider model snapshots** and run canary questions to detect silent changes.
4. **Gate on evals, in code.** Meetings don't scale.
5. **Alert on SLO burn rate,** not single errors.
6. **Scale on queue depth and KV pressure,** never CPU.
7. **Scale out early, in slowly.**
8. **Drain streams on deploy;** set grace periods longer than your longest generation.
9. **Test failure, not just success:** chaos days, malformed JSON, 429 floods.
10. **Make rollback a one-command operation** (alias move).
11. **Log the exact final prompt** (redacted) with the trace.
12. **Sample traces smartly:** keep all errors and slow requests.
13. **Keep secrets out of prompts, sandboxes and bundles.**
14. **Salt your prefix caches per tenant.**
15. **Record cost on every span.**
16. **Rehearse the 3 a.m. runbooks** during the day.

## 12.2 Debates

**Buy a gateway or build one?** *Buy or self-host open source* until your routing needs (cache affinity, per-step policies, bandits) can't be expressed in config. *Build* when it becomes core to your product.

**Kubernetes or managed inference?** *Managed (Bedrock, Vertex, provider-hosted open models, dedicated endpoints)* when you lack a platform team or have modest volume. *Kubernetes* when you need custom models, adapters, tight cost control or data residency, and have people to run it.

**One cluster or many?** Fewer, larger clusters improve utilisation. Separate clusters improve blast-radius isolation and compliance. Many teams run one per environment and region, with namespaces for isolation.

**Centralised or federated eval ownership?** Product teams know their tasks. A central group keeps standards and calibrated judges. Do both, with shared tooling.

## 12.3 Anti-patterns

- Direct provider keys in every service.
- Editing production prompts in a UI, outside CI.
- "Latest" model aliases in production.
- CPU-based autoscaling for GPU servers.
- Liveness probes that kill pods during model load.
- No budgets or step caps on agents.
- Observability that stores raw prompts for everyone, forever.
- Fallbacks to models that never passed your eval.
- Treating guardrail classifiers as the security boundary.
- Retrying without jitter or budgets.
- Reserving GPUs for peak instead of baseline.

---

# Chapter 13. Drills and interview questions

## 13.1 Drills

**D1. An SLO of 99.9% availability over 30 days. Error budget in minutes? If the error rate is 1.44%, what is the burn rate and how long until the budget is gone?**
*Answer.* Budget `= 0.001 × 43,200 min = 43.2 min`. Burn rate `= 1.44% / 0.1% = 14.4`. At that rate the budget is exhausted in `30 / 14.4 ≈ 2.1 days`. That's a page-now situation.

**D2. A client retries 3 times on failure. A dependency fails for all requests. Load multiplier on the dependency?**
*Answer.* `1 + 3 = 4×`. With retry budgets (extra load capped at 10%) the dependency sees at most 1.1×.

**D3. Gateway 99.95%, orchestrator 99.95%, provider A 99.5%, provider B 99.5% (independent, used as fallback), sandbox 99.9%. Overall availability?**
*Answer.* Provider layer `1 − 0.005² = 99.9975%`; total `0.9995 × 0.9995 × 0.999975 × 0.999 = 99.80%`.

**D4. Replica capacity is 190 concurrent streams at your TPOT target. Scale-up target at 70%. Current concurrency 1,450. Replicas?**
*Answer.* Target per replica `= 133`; `ceil(1,450 / 133) = 11` replicas.

**D5. A 32 GB model loads at 2 GB/s from a shared volume, image pull 20 s, engine init 40 s. Time from pod scheduled to ready?**
*Answer.* `16 s + 20 s + 40 s = 76 s` (plus node provisioning if a new node is needed).

**D6. A fleet of 128 GPUs with one unexpected failure per ~50,000 GPU-hours. Expected time between failures?**
*Answer.* `50,000 / 128 ≈ 390 hours ≈ 16 days`.

**D7. Smoke eval on 100 tasks shows 84% for the candidate vs 86% baseline. Can you reject it?**
*Answer.* The 95% interval for 84/100 is about (0.76, 0.90), which comfortably includes 0.86. You can't conclude it's worse. Use a paired test on more tasks (Book 6, Chapter 6.7), or check specific slices.

## 13.2 Interview questions

**Q1. Explain MLOps versus LLMOps.**
MLOps manages training and deploying model artifacts with data and experiment tracking, registries, CI/CD and drift monitoring. LLMOps adapts it to systems where the deployable unit is a bundle of model, prompts, tools, retrieval and guardrails, quality is judged by rubrics and task success, behaviour is non-deterministic, cost is per token, dependencies include third-party model APIs, and most changes are to prompts and configuration. So it adds prompt and config versioning, eval gates, tracing and judges, gateways with budgets and fallbacks, guardrails, and cost and latency SLOs.

**Q2. How would you roll out a prompt change safely?**
Prompts live in Git or a registry with versions and aliases. A PR triggers unit and contract tests, a smoke eval against the baseline with confidence intervals, security tasks and cost and latency checks. Passing changes go to staging, then shadow, then a sticky 1–5% canary with automatic rollback on guard-rail metrics, then ramp. Every trace records the prompt version, and rollback is moving the alias.

**Q3. How do you autoscale an LLM serving deployment?**
Not on CPU. I'd scale pods with KEDA on queue depth, KV-cache usage and TTFT, targeting about 70% of the measured per-replica capacity, scale up fast and down slowly with a stabilisation window, and use Karpenter or the cluster autoscaler for GPU nodes. Because cold starts take 1–3 minutes (image, weights, CUDA graphs), I'd keep a minimum replica count and use pre-pulled images and shared model volumes.

**Q4. Design an LLM gateway.**
An OpenAI-compatible, stateless, replicated proxy providing authentication and virtual keys, per-key budgets with reserve-and-settle, routing across providers and self-hosted engines with cache-affine stickiness, retries with jitter and circuit breakers, fallbacks only to models that passed the same eval, streaming pass-through with token accounting, optional caching and guardrails, redaction of logs, uniform tracing and cost tags. I'd start with an open-source proxy and build custom routing only when it becomes core to the product.

**Q5. A provider has an outage. What happens in your system?**
Circuit breakers open quickly, the gateway shifts traffic to another route (same model via a different provider if available, accepting a cold cache, else a fallback model that passed our eval), non-interactive work queues, the user sees a normal or clearly degraded experience, alerts fire, and a metric tracks the fallback rate and quality of fallback traffic. Afterwards we review caching costs and update runbooks.

**Q6. What do you monitor for an LLM product?**
Golden signals per model service (rate, errors, TTFT, TPOT, saturation including queue depth and KV usage), cost (per model, tenant, feature, cache hit rate, cost per success), quality (verifier pass rate, judge scores on sampled traffic, reverts, escalation), routing and fallback rates, safety signals (guardrail hits, blocked egress, injection detections) and GPU health (SM, tensor and memory-bandwidth activity, ECC and XID errors), with SLOs and burn-rate alerts.

**Q7. How do you defend against prompt injection at the platform level?**
Treat it as unsolvable at the model level and limit the blast radius: least-privilege tools with identity from the session, egress allow-lists, no secrets in sandboxes, separation of untrusted-reading and acting components, approvals for irreversible actions, output encoding, budgets and step caps, tenant-scoped retrieval and caches, and a red-team suite that assumes the model complies. Classifiers add defence in depth, but the controls must hold when they fail.

**Q8. How would you cut GPU cost by 40%?**
Measure first (utilisation, tokens per second per GPU, idle hours). Then raise utilisation (continuous batching, prefix caching, autoscaling on real signals, consolidating adapters), lower per-token cost (FP8 or FP4, right-sized models, speculative decoding), fill valleys with batch work, move batch and evaluation to spot capacity, reserve only the baseline, shut down idle clusters, and compare against API prices quarterly. I'd validate each change on the eval suite and track cost per successful task.

**Q9. What belongs in CI for an LLM application?**
Static checks and secret scans, unit tests with fake models, contract tests for tool schemas and templates, a smoke eval subset against the baseline with statistics, security and injection tests, cost and latency checks, image build with scan and signature, and gates in code. The full suite runs nightly and before release.

**Q10. What would your first 30 days look like building this platform from scratch?**
Week 1: a gateway with logging, cost metering and virtual keys, and tracing with the application version on every span. Week 2: prompts and configs in Git, a 30–50 case smoke eval, and a CI gate. Week 3: staging, canary and rollback, budgets and step caps, basic dashboards and alerts. Week 4: load test the serving path, set SLOs, write runbooks, and run one game day. Then iterate by the biggest measured risk.

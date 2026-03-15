# AIBrix Codebase Analysis

This document analyzes the AIBrix codebase architecture: directory purpose, module responsibilities, design philosophy, and code size distribution.

---

## Table of Contents

1. [High-Level Architecture](#high-level-architecture)
2. [Language Split](#language-split)
3. [Directory-by-Directory Breakdown](#directory-by-directory-breakdown)
4. [Module Design Philosophy](#module-design-philosophy)
5. [Code Size Distribution](#code-size-distribution)
6. [Key Patterns and Conventions](#key-patterns-and-conventions)

---

## High-Level Architecture

AIBrix splits cleanly into two planes and two languages:

```
┌───────────────────────────────────────────────────────────┐
│                  CONTROL PLANE  (Go)                       │
│  cmd/controllers → pkg/controller/*, pkg/webhook/          │
│  cmd/kvcache-watcher → pkg/kvevent/                        │
└───────────────────────────────────────────────────────────┘
┌───────────────────────────────────────────────────────────┐
│                  DATA PLANE  (Go + Python)                 │
│  cmd/plugins → pkg/plugins/gateway/*, pkg/cache/*          │
│  python/aibrix  (AI Runtime sidecar)                       │
│  python/aibrix_kvcache  (distributed KV cache layer)       │
└───────────────────────────────────────────────────────────┘
┌───────────────────────────────────────────────────────────┐
│               SHARED INFRASTRUCTURE  (Go)                  │
│  api/   pkg/client/  pkg/metrics/  pkg/utils/              │
│  pkg/types/  pkg/constants/  pkg/features/                 │
└───────────────────────────────────────────────────────────┘
```

---

## Language Split

| Language | Source Lines | Source Files | Role |
|----------|-------------|--------------|------|
| **Go**   | ~57,961     | ~288         | Control plane, gateway, shared libs |
| **Python** | ~53,324   | ~239         | AI Runtime sidecar, KV cache layer |
| **Go tests** | ~42,836 | 140          | Unit + integration tests |
| **Total** | ~154,121   | ~667+        | |

Go accounts for **~52%** and Python for **~48%** of source code. Go owns all Kubernetes-facing logic; Python owns the runtime-side model management and inference tooling.

---

## Directory-by-Directory Breakdown

### `api/` — CRD Type Definitions
**Lines:** ~3,301 | **Files:** 17 | **Language:** Go | **% of Go:** 5.7%

Defines the Kubernetes Custom Resource types (Go structs annotated for `controller-gen`):

| Sub-package | CRD kinds |
|-------------|-----------|
| `api/autoscaling/v1alpha1/` | `PodAutoscaler` |
| `api/model/v1alpha1/` | `ModelAdapter` |
| `api/orchestration/v1alpha1/` | `StormService`, `RoleSet`, `PodSet`, `KVCache`, `RayClusterFleet` |

Each sub-package follows the standard Kubebuilder layout:
- `*_types.go` — struct definitions with validation markers
- `groupversion_info.go` — scheme registration
- `zz_generated.deepcopy.go` — auto-generated `DeepCopyObject` implementations

**Design note**: Types here are pure data — no business logic. They are the contract between the user (YAML) and the controllers (Go reconcilers).

---

### `cmd/` — Entrypoints
**Total Lines:** ~1,227 | **Files:** 3 | **Language:** Go | **% of Go:** 2.1%

Thin entrypoints only — flag parsing, signal handling, manager setup, and controller registration. All real logic lives in `pkg/`.

| Binary | Lines | Purpose |
|--------|-------|---------|
| `cmd/controllers/main.go` | 359 | Starts the Controller Manager; registers all 6 controllers |
| `cmd/plugins/main.go` | 163 | Starts the Gateway Plugins gRPC server |
| `cmd/kvcache-watcher/main.go` | 705 | Standalone watcher for KV cache events |

**Design note**: Following the Kubebuilder convention of keeping `main.go` below ~400 lines. The 705-line kvcache-watcher is larger because it bootstraps its own standalone event loop rather than using controller-runtime.

---

### `pkg/controller/` — Kubernetes Controllers (Control Plane)
**Lines:** ~18,243 | **Files:** 68 | **Language:** Go | **% of Go:** 31.5%

The largest Go package. Implements all reconciliation logic using the controller-runtime watch-react pattern.

#### Sub-packages

| Controller | Lines | Files | Responsibility |
|------------|-------|-------|----------------|
| `podautoscaler/` | 4,526 | 20 | KPA scaling algorithm, metric scraping, replica calculation |
| `roleset/` | 2,319 | 6 | Manages PodSet lifecycle within a role |
| `rayclusterfleet/` | 2,632 | 7 | RayCluster fleet management for distributed inference |
| `modeladapter/` | 2,668 | 11 | LoRA adapter injection into running vLLM pods |
| `kvcache/` | 2,018 | 7 | Distributed KV cache provisioning (Vineyard/Redis) |
| `stormservice/` | 1,382 | 5 | Top-level service reconciliation, update strategies |
| `podset/` | 522 | 1 | Pod lifecycle management (create, delete, health) |

**Why `podautoscaler` is the largest**: It implements the full KPA algorithm, handles stable/panic windows, rate limiting, scale-down delay, and multi-metric aggregation — all of which require significant state machine complexity.

**Why `podset` is the smallest**: It delegates most decisions upward (to `roleset`) and downward (to Kubernetes itself). Its only job is translating the PodSet spec into actual pod CRUD operations.

**Resource hierarchy enforced by controllers**:
```
StormService Controller
  └─ creates/updates RoleSets
       RoleSet Controller
         └─ creates/updates PodSets
              PodSet Controller
                └─ creates/updates Pods
```

---

### `pkg/plugins/` — Gateway Plugins (Data Plane)
**Lines:** ~8,996 | **Files:** 41 | **Language:** Go | **% of Go:** 15.5%

Implements the Envoy External Processor that makes all LLM-aware routing decisions.

#### Sub-packages

| Package | Lines | Files | Responsibility |
|---------|-------|-------|----------------|
| `gateway/algorithms/` | 5,734 | 27 | All routing algorithms |
| `gateway/` (top-level) | ~2,277 | 9 | gRPC server, request/response parsing, metrics |
| `gateway/queue/` | 731 | 2 | Request queue management |
| `gateway/ratelimiter/` | 125 | 2 | Per-user rate limiting |
| `gateway/configprofiles/` | 129 | 1 | Algorithm configuration profiles |

**Why `algorithms/` dominates plugins**: Each routing algorithm is a complete, independently-testable strategy implementation. AIBrix ships 6 algorithms:

| Algorithm | Use Case |
|-----------|----------|
| `prefix-cache` (default) | Route to pod with highest KV prefix match |
| `least-request` | Simple count-based load balancing |
| `least-load` | GPU/KV cache utilization-aware |
| `vtc-basic` | Virtual Token Counter — per-user fairness |
| `pd-disaggregation` | Prefill/decode on separate pod pools |
| `session-affinity` | Sticky sessions for stateful workloads |

**Communication pattern**: Envoy → gRPC stream → `ProcessRequest()` → routing decision → Envoy forwards to selected pod IP.

---

### `pkg/cache/` — In-Process State Cache
**Lines:** ~6,243 | **Files:** 31 | **Language:** Go | **% of Go:** 10.8%

Maintains in-memory state shared between the gateway plugin and the routing algorithms:
- **Pod registry**: which pods serve which model, their IPs/ports, readiness
- **Prefix hash table**: per-pod prefix block cache hit tracking
- **Load tracker**: per-pod running request count
- **User token tracker**: per-user token consumption for VTC fairness

**Design note**: This is not a distributed cache — it's in-process state within the Gateway Plugins pod, rebuilt via Kubernetes Watch on startup. This keeps routing decisions at sub-millisecond latency with no external dependency.

---

### `pkg/client/` — Generated Kubernetes Clients
**Lines:** ~7,764 | **Files:** 87 | **Language:** Go | **% of Go:** 13.4%

Mostly auto-generated by `controller-gen` and `code-generator`. Contains:
- **Typed clients** for all CRDs (`clientset/`)
- **Informers** for cache-backed reads (`informers/`)
- **Listers** for indexed reads (`listers/`)

**Design note**: Highest file count of any package because code generation produces one file per resource per group. Rarely hand-edited.

---

### `pkg/metrics/` — Metrics Instrumentation
**Lines:** ~2,464 | **Files:** 8 | **Language:** Go | **% of Go:** 4.2%

Centralizes Prometheus metric definitions for all Go components:
- Controller reconciliation counters and latencies
- Gateway routing decision histograms
- PodAutoscaler scaling event counters
- Cache hit/miss rates

**Design note**: All metric names follow the `aibrix_` prefix convention. Defined centrally here rather than inline to prevent metric name collisions and enable easy auditing.

---

### `pkg/utils/` — Shared Utilities
**Lines:** ~4,665 | **Files:** 30 | **Language:** Go | **% of Go:** 8.0%

General-purpose helpers used across controllers and plugins:
- Pod label/annotation helpers
- Kubernetes resource comparison utilities
- Retry and backoff helpers
- String and slice utilities
- HTTP client helpers for calling vLLM APIs

---

### `pkg/webhook/` — Admission Webhooks
**Lines:** ~984 | **Files:** 6 | **Language:** Go | **% of Go:** 1.7%

Validating and mutating admission webhooks registered against the Kubernetes API server. Runs as part of the Controller Manager:
- Validates StormService specs on create/update
- Injects defaults for optional fields
- Validates PodAutoscaler metric names

---

### `pkg/kvevent/` — KV Cache Event Bus
**Lines:** ~701 | **Files:** 6 | **Language:** Go | **% of Go:** 1.2%

Defines the event types and subscription interface for KV cache state changes. Used by the `kvcache-watcher` binary to propagate cache topology changes to the routing layer.

---

### `pkg/types/`, `pkg/constants/`, `pkg/features/`, `pkg/config/` — Shared Primitives
**Combined Lines:** ~861 | **% of Go:** 1.5%

| Package | Lines | Purpose |
|---------|-------|---------|
| `pkg/types/` | 506 | Shared struct types (e.g., `PodInfo`, `ModelPods`) |
| `pkg/constants/` | 195 | Label keys, annotation keys, well-known values |
| `pkg/features/` | 119 | Feature gate definitions |
| `pkg/config/` | 41 | Global config struct (parsed from env/flags) |

**Design note**: `pkg/constants/` is the single source of truth for Kubernetes label keys like `model.aibrix.ai/name`. This prevents typos scattered across the codebase.

---

### `python/aibrix/` — AI Runtime Sidecar
**Lines:** ~36,213 | **Files:** 157 | **Language:** Python | **% of Python:** 67.9%

The AI Runtime runs as a sidecar container in every inference pod. It is the Python counterpart to the Go control plane — handling the per-pod model lifecycle.

#### Sub-packages

| Sub-package | Lines | Files | Responsibility |
|-------------|-------|-------|----------------|
| `batch/` | 5,178 | 16 | Batch inference scheduling and chunked request processing |
| `gpu_optimizer/` | 4,365 | 24 | GPU memory profiling, optimal batch size calculation |
| `storage/` | 3,922 | 10 | Model artifact storage backends (local, S3, HuggingFace, TOS) |
| `metadata/` | 3,754 | 18 | Pod metadata registration and discovery service |
| `downloader/` | 1,558 | 8 | Model weight downloading with resume, validation, caching |
| `runtime/` | 953 | 3 | vLLM engine lifecycle management (start, health, restart) |
| `openapi/` | 720 | 6 | OpenAI-compatible API schema definitions |
| `metrics/` | 342 | 5 | Prometheus metric standardization for vLLM outputs |
| `common/` | 69 | 2 | Shared utility functions |
| `protos/` | 13 | 1 | gRPC proto definitions |
| `app.py`, `config.py`, `envs.py`, etc. | ~15,000+ | — | Top-level entry point and config |

**Why `batch/` and `gpu_optimizer/` are large**: Optimal batching for LLMs is complex — it must balance token budget, sequence length, memory constraints, and latency SLOs. The GPU optimizer profiles actual hardware to determine safe batch sizes.

**Why `storage/` is large**: Supporting S3, HuggingFace Hub, and ByteDance TOS with resumable downloads, integrity verification, and concurrent chunk fetching requires substantial code.

---

### `python/aibrix_kvcache/` — Distributed KV Cache Layer
**Lines:** ~17,111 | **Files:** 82 | **Language:** Python | **% of Python:** 32.1%

A dedicated Python package for the distributed KV cache subsystem. Abstracts over multiple backends:
- **Vineyard** (in-memory object store, preferred for low latency)
- **Redis** (for simpler deployments)

Enables cross-pod KV reuse: when pod A computes KV states for a prompt prefix, pod B can retrieve them instead of recomputing — directly reducing prefill latency and GPU utilization.

---

### `apps/` — Supplementary Applications
**Lines:** ~2,797 | **Files:** 26 | **Language:** Go | **% of Go:** 4.8%

Stand-alone tools and auxiliary services that ship alongside AIBrix but are not part of the core control/data plane:
- Benchmarking tools
- Administrative CLI utilities
- Integration test harnesses

---

### `benchmarks/` — Performance Benchmarks
**Lines:** ~4,819 | **Files:** 28 | **Language:** Python |

Load generation scripts and benchmarking harnesses for measuring:
- Request throughput (tokens/sec)
- Time-to-first-token (TTFT) latency
- Prefix cache hit rates under realistic workload distributions
- Autoscaling responsiveness

---

### `config/` — Kubernetes Manifests
YAML-only. Kustomize overlays for deploying AIBrix components:
- `config/default/` — base installation
- `config/dependency/` — Envoy Gateway, Redis, KubeRay Operator
- `config/rbac/` — RBAC roles and bindings
- `config/crd/` — generated CRD manifests

---

### `deployment/` — Helm / Cloud Deployment
Supplementary deployment artifacts for cloud-managed environments and Helm chart packaging.

---

### `docs/` — Documentation Source
reStructuredText source for the ReadTheDocs site. Key subdirectories:
- `docs/source/designs/` — Architecture and feature design docs
- `docs/source/features/` — User-facing feature documentation
- `docs/source/assets/` — Diagrams and images

---

### `observability/` — Dashboards and Alerting
Grafana dashboard JSON and Prometheus alerting rules for production deployments.

---

## Code Size Distribution

### Full Codebase Heatmap

```
┌──────────────────────────────────────────────────────────────┐
│ pkg/controller/        18,243 lines ██████████████████░░░░░░ │ 31.5% of Go
│ pkg/plugins/            8,996 lines ██████████░░░░░░░░░░░░░░ │ 15.5%
│ pkg/client/             7,764 lines █████████░░░░░░░░░░░░░░░ │ 13.4%
│ pkg/cache/              6,243 lines ███████░░░░░░░░░░░░░░░░░ │ 10.8%
│ pkg/utils/              4,665 lines █████░░░░░░░░░░░░░░░░░░░ │  8.0%
│ api/                    3,301 lines ████░░░░░░░░░░░░░░░░░░░░ │  5.7%
│ apps/                   2,797 lines ███░░░░░░░░░░░░░░░░░░░░░ │  4.8%
│ pkg/metrics/            2,464 lines ███░░░░░░░░░░░░░░░░░░░░░ │  4.2%
│ pkg/webhook/              984 lines █░░░░░░░░░░░░░░░░░░░░░░░ │  1.7%
│ cmd/kvcache-watcher/      705 lines █░░░░░░░░░░░░░░░░░░░░░░░ │  1.2%
│ pkg/kvevent/              701 lines █░░░░░░░░░░░░░░░░░░░░░░░ │  1.2%
│ pkg/types/                506 lines ░░░░░░░░░░░░░░░░░░░░░░░░ │  0.9%
│ cmd/controllers/          359 lines ░░░░░░░░░░░░░░░░░░░░░░░░ │  0.6%
│ pkg/constants/            195 lines ░░░░░░░░░░░░░░░░░░░░░░░░ │  0.3%
│ cmd/plugins/              163 lines ░░░░░░░░░░░░░░░░░░░░░░░░ │  0.3%
│ pkg/features/             119 lines ░░░░░░░░░░░░░░░░░░░░░░░░ │  0.2%
│ pkg/config/                41 lines ░░░░░░░░░░░░░░░░░░░░░░░░ │  0.1%
│ ─────────────────────────────────────────────── │
│ Go Total                57,961 lines             │ 52% of source
└──────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────────────────────────────┐
│ python/aibrix/         36,213 lines ████████████████████░░░░ │ 67.9% of Py
│   ├─ batch/             5,178 lines ██████░░░░░░░░░░░░░░░░░░ │ 14.3%
│   ├─ gpu_optimizer/     4,365 lines █████░░░░░░░░░░░░░░░░░░░ │ 12.1%
│   ├─ storage/           3,922 lines ████░░░░░░░░░░░░░░░░░░░░ │ 10.8%
│   ├─ metadata/          3,754 lines ████░░░░░░░░░░░░░░░░░░░░ │ 10.4%
│   ├─ downloader/        1,558 lines ██░░░░░░░░░░░░░░░░░░░░░░ │  4.3%
│   ├─ runtime/             953 lines █░░░░░░░░░░░░░░░░░░░░░░░ │  2.6%
│   ├─ openapi/             720 lines █░░░░░░░░░░░░░░░░░░░░░░░ │  2.0%
│   └─ (top-level + tests) ~15,763    ████████████████░░░░░░░░ │ 43.5%
│ python/aibrix_kvcache/ 17,111 lines ████████████░░░░░░░░░░░░ │ 32.1% of Py
│ ─────────────────────────────────────────────── │
│ Python Total           53,324 lines              │ 48% of source
└──────────────────────────────────────────────────────────────┘
```

### Controller Breakdown (within `pkg/controller/`)

```
podautoscaler/     4,526 ████████████████████░░░░ 24.8%
modeladapter/      2,668 ████████████░░░░░░░░░░░░ 14.6%
rayclusterfleet/   2,632 ████████████░░░░░░░░░░░░ 14.4%
roleset/           2,319 ██████████░░░░░░░░░░░░░░ 12.7%
kvcache/           2,018 █████████░░░░░░░░░░░░░░░ 11.1%
stormservice/      1,382 ██████░░░░░░░░░░░░░░░░░░  7.6%
podset/              522 ██░░░░░░░░░░░░░░░░░░░░░░  2.9%
(shared/base)     ~2,176 ██████████░░░░░░░░░░░░░░ 11.9%
```

### Gateway Plugins Breakdown (within `pkg/plugins/gateway/`)

```
algorithms/        5,734 ████████████████████████ 63.7%
gateway top-level  2,277 █████████░░░░░░░░░░░░░░░ 25.3%
queue/               731 ███░░░░░░░░░░░░░░░░░░░░░  8.1%
ratelimiter/         125 ░░░░░░░░░░░░░░░░░░░░░░░░  1.4%
configprofiles/      129 ░░░░░░░░░░░░░░░░░░░░░░░░  1.4%
```

### Test Coverage by Lines

```
Go test lines:   ~42,836  (74% of Go source — high coverage)
File count:        140 test files
Ratio:             0.74 test lines per source line
```

---

## Module Design Philosophy

### 1. Strict Layering

The codebase enforces a strict dependency graph:

```
cmd/ → pkg/controller/ → api/ → (k8s types)
cmd/ → pkg/plugins/   → pkg/cache/ → pkg/types/
                        pkg/client/
                        pkg/metrics/
                        pkg/utils/
                        pkg/constants/
```

`pkg/controller/` never imports `pkg/plugins/` and vice versa. The control plane and data plane communicate only through the Kubernetes API server (labels, annotations, custom resources).

### 2. Kubernetes-Native Everything

Every operational concept is expressed as a Kubernetes resource:
- Scaling → `PodAutoscaler` CRD (not a config file)
- LoRA adapters → `ModelAdapter` CRD (not a sidecar API)
- KV cache topology → `KVCache` CRD (not an env var)

This enables `kubectl` as the universal control surface and integrates with existing k8s RBAC, auditing, and GitOps tooling.

### 3. Generated vs. Hand-written Code

| Package | Mostly Generated? | Tool |
|---------|-------------------|------|
| `api/*/zz_generated.deepcopy.go` | Yes | `controller-gen` |
| `pkg/client/` | Yes | `code-generator` |
| `config/crd/` | Yes | `controller-gen` |
| `pkg/controller/` | No | Hand-written |
| `pkg/plugins/` | No | Hand-written |
| `python/` | No | Hand-written |

### 4. Python for Runtime, Go for Control

The boundary is clear and intentional:
- **Python**: Model downloading (rich ecosystem — `huggingface_hub`, `boto3`), GPU profiling (`pynvml`, `torch`), inference engine interop (vLLM is Python-native)
- **Go**: Kubernetes API interaction (controller-runtime is Go-first), low-latency request routing (sub-ms gRPC processing), resource-constrained controller loops

### 5. Algorithm Extensibility

Routing algorithms implement a single interface in `pkg/plugins/gateway/algorithms/`. Adding a new algorithm requires:
1. One new file in `algorithms/`
2. Registration in the algorithm factory
3. No changes to the gateway core

This is why `algorithms/` has 27 files for 6 live algorithms — many are helpers, tokenizers, and shared building blocks.

### 6. Thin Entrypoints

`cmd/` directories average ~410 lines each and contain zero business logic. This is a deliberate Kubebuilder convention that makes it trivial to write integration tests against `pkg/` without spawning the actual binary.

---

## Key Patterns and Conventions

| Pattern | Where Used | Purpose |
|---------|------------|---------|
| Watch-React (Informer + WorkQueue) | All controllers | Async, at-least-once reconciliation |
| External Processor (gRPC) | Gateway Plugins | Envoy integration for request routing |
| Sidecar | AI Runtime | Per-pod metrics and model management |
| Owner References | StormService→RoleSet→PodSet→Pod | Garbage collection cascade |
| Label Selectors | Gateway discovery of pods | Dynamic pod registration without central registry |
| Status Subresource | All CRDs | Separates spec (desired) from status (observed) |
| Feature Gates | `pkg/features/` | Safe rollout of experimental functionality |
| Prometheus Metrics | Every component | Unified observability across Go and Python |

---

## Summary

AIBrix is a **~111k-line bilingual codebase** (52% Go, 48% Python) with a clean plane separation:

- **Control plane** (`pkg/controller/`, ~31% of Go): Kubernetes reconcilers managing the resource hierarchy StormService→RoleSet→PodSet→Pod, with `podautoscaler` being the most complex controller.
- **Data plane Go** (`pkg/plugins/`, `pkg/cache/`, ~26% of Go): Sub-millisecond LLM-aware routing via Envoy External Processor, dominated by routing algorithm implementations.
- **Data plane Python** (`python/aibrix/`, 68% of Python): Per-pod AI Runtime sidecar covering model downloading, GPU optimization, batch scheduling, and metric standardization.
- **KV cache layer** (`python/aibrix_kvcache/`, 32% of Python): Distributed prefix KV sharing across pods using Vineyard or Redis backends.
- **Shared infrastructure** (`api/`, `pkg/client/`, `pkg/metrics/`, `pkg/utils/`, `pkg/types/`, `pkg/constants/`): ~25% of Go, mostly generated client code and shared primitives.

The high test-to-source ratio (~74% in Go) and the strict layering between control and data planes are the most architecturally distinctive characteristics of this codebase.

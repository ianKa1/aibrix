# AIBrix End-to-End Flow: Complete Example

This document explains how AIBrix works end-to-end using a concrete example of deploying and serving 10 Qwen3-omni model instances.

## Table of Contents

1. [Overview](#overview)
2. [Initial Setup](#initial-setup)
3. [Component Architecture](#component-architecture)
4. [Deployment Flow](#deployment-flow)
5. [Request Processing Flow](#request-processing-flow)
6. [Autoscaling Flow](#autoscaling-flow)
7. [Complete Request Lifecycle](#complete-request-lifecycle)

---

## Overview

**Scenario**: Deploy 10 replicas of Qwen3-omni model (7B parameters) with autoscaling, intelligent routing, and distributed KV cache.

**Key Components in Play**:
- **Control Plane**: Controller Manager, PodAutoscaler Controller, ModelAdapter Controller
- **Data Plane**: Gateway Plugins (Router), Envoy Gateway, AI Runtime (sidecar)
- **Storage**: Distributed KV Cache, Redis (for metadata)
- **Inference**: vLLM engines running in pods

---

## Initial Setup

### 1. AIBrix Installation

When you install AIBrix, the following happens:

```bash
# Install dependencies (Envoy Gateway, KubeRay Operator, Redis)
kubectl apply -k config/dependency --server-side

# Install AIBrix core components
kubectl apply -k config/default
```

**What Gets Deployed**:

1. **aibrix-system namespace** is created
2. **Controller Manager** pod starts:
   - Runs reconciliation loops for all custom resources
   - Location: `cmd/controllers/main.go`
   - Watches: StormService, RoleSet, PodSet, PodAutoscaler, ModelAdapter, KVCache, RayClusterFleet

3. **Gateway Plugins** pod starts:
   - Envoy Gateway external processor
   - Location: `cmd/plugins/main.go`
   - Handles: Request routing, load balancing, prefix cache awareness

4. **Envoy Gateway** deployment:
   - Manages ingress traffic
   - Routes to Gateway Plugins for LLM-specific processing

5. **Custom Resource Definitions (CRDs)** registered:
   - `orchestration.aibrix.ai/v1alpha1`: StormService, RoleSet, PodSet, KVCache, RayClusterFleet
   - `autoscaling.aibrix.ai/v1alpha1`: PodAutoscaler
   - `model.aibrix.ai/v1alpha1`: ModelAdapter

---

## Component Architecture

### Control Plane Components

```
┌─────────────────────────────────────────────────────────────────┐
│                    Control Plane (Go)                            │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Controller Manager (cmd/controllers/main.go)            │   │
│  │  ┌────────────────────────────────────────────────────┐  │   │
│  │  │ StormService Controller                            │  │   │
│  │  │  - Manages RoleSet lifecycle                       │  │   │
│  │  │  - Handles updates (InPlace, RollingUpdate)        │  │   │
│  │  │  - Location: pkg/controller/stormservice/          │  │   │
│  │  └────────────────────────────────────────────────────┘  │   │
│  │  ┌────────────────────────────────────────────────────┐  │   │
│  │  │ RoleSet Controller                                 │  │   │
│  │  │  - Creates and manages PodSets                     │  │   │
│  │  │  - Handles role-specific configurations            │  │   │
│  │  │  - Location: pkg/controller/roleset/               │  │   │
│  │  └────────────────────────────────────────────────────┘  │   │
│  │  ┌────────────────────────────────────────────────────┐  │   │
│  │  │ PodSet Controller                                  │  │   │
│  │  │  - Creates actual Kubernetes Pods                  │  │   │
│  │  │  - Manages pod lifecycle                           │  │   │
│  │  │  - Location: pkg/controller/podset/                │  │   │
│  │  └────────────────────────────────────────────────────┘  │   │
│  │  ┌────────────────────────────────────────────────────┐  │   │
│  │  │ PodAutoscaler Controller                           │  │   │
│  │  │  - Watches metrics from AI Runtime                 │  │   │
│  │  │  - Scales replicas based on load                   │  │   │
│  │  │  - Location: pkg/controller/podautoscaler/         │  │   │
│  │  └────────────────────────────────────────────────────┘  │   │
│  │  ┌────────────────────────────────────────────────────┐  │   │
│  │  │ ModelAdapter Controller                            │  │   │
│  │  │  - Manages LoRA adapters                           │  │   │
│  │  │  - Handles dynamic adapter loading                 │  │   │
│  │  │  - Location: pkg/controller/modeladapter/          │  │   │
│  │  └────────────────────────────────────────────────────┘  │   │
│  │  ┌────────────────────────────────────────────────────┐  │   │
│  │  │ KVCache Controller                                 │  │   │
│  │  │  - Manages distributed KV cache                    │  │   │
│  │  │  - Configures cache backend (Vineyard/Redis)       │  │   │
│  │  │  - Location: pkg/controller/kvcache/               │  │   │
│  │  └────────────────────────────────────────────────────┘  │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

### Data Plane Components

```
┌─────────────────────────────────────────────────────────────────┐
│                      Data Plane                                  │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Envoy Gateway                                            │   │
│  │  - Receives incoming HTTP/HTTPS requests                  │   │
│  │  - Forwards to Gateway Plugins for processing             │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              ↓                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Gateway Plugins (cmd/plugins/main.go)                    │   │
│  │  ┌────────────────────────────────────────────────────┐  │   │
│  │  │ Request Processing Pipeline                        │  │   │
│  │  │  1. Parse request body & headers                   │  │   │
│  │  │  2. Extract model name, tokens, user info          │  │   │
│  │  │  3. Route using selected algorithm                 │  │   │
│  │  │  4. Return target pod to Envoy                     │  │   │
│  │  │  Location: pkg/plugins/gateway/                    │  │   │
│  │  └────────────────────────────────────────────────────┘  │   │
│  │  ┌────────────────────────────────────────────────────┐  │   │
│  │  │ Routing Algorithms (pkg/plugins/gateway/algorithms)│  │   │
│  │  │  - prefix-cache (default): prefix cache awareness  │  │   │
│  │  │  - least-request: load balancing                   │  │   │
│  │  │  - least-load: GPU/KV cache utilization            │  │   │
│  │  │  - vtc-basic: fairness-based routing               │  │   │
│  │  │  - pd-disaggregation: prefill-decode split         │  │   │
│  │  │  - session-affinity: sticky sessions               │  │   │
│  │  └────────────────────────────────────────────────────┘  │   │
│  └──────────────────────────────────────────────────────────┘   │
│                              ↓                                   │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Inference Pods (vLLM + AI Runtime)                      │   │
│  │  ┌────────────────────────────────────────────────────┐  │   │
│  │  │ Pod 1-10: Qwen3-omni instances                     │  │   │
│  │  │  ┌──────────────────────────────────────────────┐  │  │   │
│  │  │  │ vLLM Engine Container                        │  │  │   │
│  │  │  │  - Serves inference requests on :8000        │  │  │   │
│  │  │  │  - Uses GPU for model execution              │  │  │   │
│  │  │  │  - Exposes metrics on /metrics               │  │  │   │
│  │  │  └──────────────────────────────────────────────┘  │  │   │
│  │  │  ┌──────────────────────────────────────────────┐  │  │   │
│  │  │  │ AI Runtime Sidecar (Python)                  │  │  │   │
│  │  │  │  - Model downloading from HF/S3/TOS          │  │  │   │
│  │  │  │  - Metric standardization & collection       │  │  │   │
│  │  │  │  - Metadata service integration              │  │  │   │
│  │  │  │  Location: python/aibrix/aibrix/app.py       │  │  │   │
│  │  │  └──────────────────────────────────────────────┘  │  │   │
│  │  └────────────────────────────────────────────────────┘  │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
```

---

## Deployment Flow

This section uses **prefill-decode disaggregation** as the example to clearly show how multiple roles work through the controller hierarchy.

### Why Disaggregation?

In a standard single-role deployment all pods do both prefill (processing input tokens) and decode (generating output tokens). In disaggregated inference these two phases run on separate pods because they have different hardware needs:

- **Prefill pods**: compute-intensive (processes the full prompt in one shot)
- **Decode pods**: memory-bandwidth-intensive (generates tokens one at a time)

Separating them allows independent scaling and better GPU utilization.

### Step 1: Define StormService with Two Roles

User creates a YAML manifest with a `prefill` role (2 replicas) and a `decode` role (4 replicas):

```yaml
apiVersion: orchestration.aibrix.ai/v1alpha1
kind: StormService
metadata:
  name: qwen3-omni-service
  namespace: default
spec:
  selector:
    matchLabels:
      app: qwen3-omni
  template:
    metadata:
      labels:
        app: qwen3-omni
    spec:
      roles:
        # Role 1: Prefill — processes input prompt, produces KV cache
        - name: prefill
          replicas: 2
          upgradeOrder: 2        # updated second during rollouts
          stateful: false        # stateless, compute-focused
          template:
            metadata:
              labels:
                model.aibrix.ai/name: qwen3-omni
                model.aibrix.ai/port: "8000"
                model.aibrix.ai/engine: vllm
                role-name: prefill
            spec:
              containers:
                - name: vllm
                  image: vllm/vllm-openai:latest
                  args:
                    - "--model"
                    - "/models/Qwen3-Omni"
                    - "--kv-transfer-role"
                    - "producer"   # sends KV cache to decode pods
                    - "--port"
                    - "8000"
                  resources:
                    limits:
                      nvidia.com/gpu: 1  # compute GPU (e.g., A100)
                - name: runtime
                  image: aibrix/runtime:latest
                  env:
                    - name: AIBRIX_MODEL_SOURCE
                      value: "huggingface://Qwen/Qwen3-Omni"

        # Role 2: Decode — consumes KV cache, generates output tokens
        - name: decode
          replicas: 4
          upgradeOrder: 1        # updated first during rollouts
          stateful: true         # stateful, maintains KV cache state
          template:
            metadata:
              labels:
                model.aibrix.ai/name: qwen3-omni
                model.aibrix.ai/port: "8000"
                model.aibrix.ai/engine: vllm
                role-name: decode
            spec:
              containers:
                - name: vllm
                  image: vllm/vllm-openai:latest
                  args:
                    - "--model"
                    - "/models/Qwen3-Omni"
                    - "--kv-transfer-role"
                    - "consumer"   # receives KV cache from prefill pods
                    - "--port"
                    - "8000"
                  resources:
                    limits:
                      nvidia.com/gpu: 1  # memory GPU (e.g., L40S)
                - name: runtime
                  image: aibrix/runtime:latest
                  env:
                    - name: AIBRIX_MODEL_SOURCE
                      value: "huggingface://Qwen/Qwen3-Omni"
```

Key differences between the two roles:
- Different `--kv-transfer-role` args (producer vs consumer)
- Different `upgradeOrder` (decode=1 means it updates before prefill)
- Different `stateful` flag (decode pods maintain identity for KV state)

### Step 2: Apply Configuration

```bash
kubectl apply -f qwen3-omni-service.yaml
```

### Step 3: Controller Reconciliation Chain

The full resource tree that gets created:

```
StormService: qwen3-omni-service
└── RoleSet: qwen3-omni-roleset-abc          ← one RoleSet holds both roles
        ├── PodSet: qwen3-omni-prefill        ← one PodSet per role
        │       ├── Pod: qwen3-omni-prefill-0
        │       └── Pod: qwen3-omni-prefill-1
        └── PodSet: qwen3-omni-decode
                ├── Pod: qwen3-omni-decode-0
                ├── Pod: qwen3-omni-decode-1
                ├── Pod: qwen3-omni-decode-2
                └── Pod: qwen3-omni-decode-3
```

#### 3.1 StormService Controller (`pkg/controller/stormservice/`)

**Triggered**: StormService created event

**Actions**:
1. Validates the StormService spec
2. Creates one **RoleSet** resource containing **both** roles (prefill + decode)
3. Sets ownership reference (RoleSet → StormService)
4. Updates StormService status

The StormService creates a single RoleSet, not one per role. The RoleSet is the unit of one deployment version — during a rolling update StormService may temporarily have two RoleSets (old version + new version).

**Code Path**:
- `pkg/controller/stormservice/sync.go` — main reconciliation
- `pkg/controller/stormservice/rolesetoperations.go` — RoleSet creation

#### 3.2 RoleSet Controller (`pkg/controller/roleset/`)

**Triggered**: RoleSet created event

**Actions**:
1. Reads the RoleSet spec — sees **two** roles: `prefill` (replicas=2) and `decode` (replicas=4)
2. Creates **one PodSet per role**:
   - PodSet `qwen3-omni-prefill` with replicas=2, prefill pod template
   - PodSet `qwen3-omni-decode` with replicas=4, decode pod template
3. Creates a **PodGroup** spanning both roles for gang scheduling — ensures all 6 pods (2+4) are scheduled together; if the cluster can only place 5, none start
4. Sets ownership (PodSets → RoleSet)
5. Updates RoleSet status aggregated from both PodSets

This is why RoleSet exists as a separate layer: it is the only component that sees all roles together and can coordinate across them (gang scheduling, update ordering).

**Code Path**:
- `pkg/controller/roleset/sync.go` — creates PodSets per role
- `pkg/controller/roleset/rolling.go` — `RollingManagerSequential` sorts by `upgradeOrder`

#### 3.3a PodSet Controller — Prefill (`pkg/controller/podset/`)

**Triggered**: PodSet `qwen3-omni-prefill` created event

**Actions**:
1. Reads PodSet spec (replicas=2, prefill pod template)
2. Creates 2 prefill pods:
   - `qwen3-omni-prefill-0`
   - `qwen3-omni-prefill-1`
3. Each pod gets injected env vars:
   ```
   ROLE_NAME=prefill
   ROLE_REPLICA_INDEX=0   # or 1
   STORM_SERVICE_NAME=qwen3-omni-service
   ```
4. Monitors readiness, updates PodSet status

The PodSet controller only knows about its own role's pods. It has no knowledge of decode pods.

#### 3.3b PodSet Controller — Decode (`pkg/controller/podset/`)

**Triggered**: PodSet `qwen3-omni-decode` created event

**Actions**:
1. Reads PodSet spec (replicas=4, decode pod template)
2. Creates 4 decode pods:
   - `qwen3-omni-decode-0`
   - `qwen3-omni-decode-1`
   - `qwen3-omni-decode-2`
   - `qwen3-omni-decode-3`
3. Each pod gets injected env vars:
   ```
   ROLE_NAME=decode
   ROLE_REPLICA_INDEX=0   # through 3
   STORM_SERVICE_NAME=qwen3-omni-service
   ```
4. Monitors readiness, updates PodSet status

3.3a and 3.3b run **concurrently** — there is no ordering between PodSet controllers. Ordering only applies at the RoleSet level during **updates** (via `upgradeOrder`), not during initial creation.

### Responsibility Split Summary

| Layer | Sees | Responsible For |
|-------|------|-----------------|
| StormService | All RoleSets (versions) | Version lifecycle, update strategy |
| RoleSet | All roles (prefill + decode) | Cross-role coordination, gang scheduling, update ordering |
| PodSet (prefill) | Only prefill pods | Prefill pod lifecycle |
| PodSet (decode) | Only decode pods | Decode pod lifecycle |

### Step 4: Pod Initialization Sequence

For each of the 10 pods:

#### 4.1 AI Runtime Sidecar Starts First (Init or Parallel)

**Location**: `python/aibrix/aibrix/app.py`

**Actions**:
1. **Model Download** (if not cached):
   ```python
   # python/aibrix/aibrix/downloader/
   - Detects model source: HuggingFace
   - Downloads Qwen3-Omni from HF Hub
   - Validates model files
   - Stores in /models/Qwen3-Omni
   ```

2. **Metric Collection Setup**:
   ```python
   # python/aibrix/aibrix/metrics/
   - Initializes Prometheus metrics
   - Connects to vLLM metrics endpoint
   - Standardizes metrics format for AIBrix
   ```

3. **Metadata Registration**:
   ```python
   # Registers pod with metadata service
   - Model name: qwen3-omni
   - Engine: vllm
   - Port: 8000
   - Capabilities: chat, completions
   ```

#### 4.2 vLLM Engine Starts

**Actions**:
1. Loads Qwen3-Omni model weights into GPU memory
2. Initializes KV cache allocator
3. Starts HTTP server on port 8000
4. Exposes endpoints:
   - `/v1/chat/completions`
   - `/v1/completions`
   - `/metrics` (Prometheus)
   - `/health`

#### 4.3 Pod Becomes Ready

**Readiness Checks**:
- vLLM health endpoint returns 200
- Prometheus metrics available
- Model loaded successfully

**Pod Registration**:
- Kubernetes marks pod as Ready
- Service endpoints updated
- Gateway Plugins discover pod via label selectors

### Step 5: Gateway Configuration

#### 5.1 Gateway Plugins Discovery

**Location**: `pkg/plugins/gateway/gateway.go`

**Process**:
1. Gateway Plugins watches for pods with labels:
   ```
   model.aibrix.ai/name=qwen3-omni
   model.aibrix.ai/engine=vllm
   ```

2. Maintains internal routing table:
   ```go
   // pkg/cache/cache_impl.go
   type ModelPods struct {
       ModelName: "qwen3-omni"
       Pods: []PodInfo{
           {Name: "qwen3-omni-inference-0", IP: "10.1.2.3", Port: 8000, Status: "Ready"},
           {Name: "qwen3-omni-inference-1", IP: "10.1.2.4", Port: 8000, Status: "Ready"},
           // ... 8 more pods
       }
   }
   ```

3. Subscribes to pod metrics via Prometheus or direct vLLM metrics:
   - Running requests per pod
   - GPU KV cache utilization
   - Token throughput
   - Latency percentiles

#### 5.2 Prefix Cache Initialization

**Location**: `pkg/plugins/gateway/algorithms/prefix_cache.go`

**Process**:
1. Initializes tokenizer (character or tiktoken)
2. Creates hash table for prefix blocks
3. Configures parameters:
   ```bash
   AIBRIX_PREFIX_CACHE_BLOCK_SIZE=128
   AIBRIX_PREFIX_CACHE_BLOCK_NUMBER=200000
   AIBRIX_ROUTING_ALGORITHM=prefix-aware
   ```

---

## Request Processing Flow

### Complete Request Journey

Let's trace a chat request through the entire system:

```
User Request → Envoy Gateway → Gateway Plugins → Selected vLLM Pod → Response
```

### Step 1: User Sends Request

**HTTP Request**:
```bash
curl -X POST https://api.example.com/v1/chat/completions \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer user-123-token" \
  -d '{
    "model": "qwen3-omni",
    "messages": [
      {"role": "user", "content": "What is the capital of France?"}
    ],
    "max_tokens": 100
  }'
```

### Step 2: Envoy Gateway Receives Request

**Location**: Envoy Gateway (external dependency)

**Actions**:
1. TLS termination
2. Rate limiting (if configured)
3. **External Processing**: Forwards request to Gateway Plugins
   ```
   POST http://gateway-plugins:9000/process
   Headers: Original request headers
   Body: Original request body
   ```

### Step 3: Gateway Plugins Processing

**Location**: `pkg/plugins/gateway/gateway.go`

#### 3.1 Request Parsing

**Code**: `pkg/plugins/gateway/gateway_req_body.go`

```go
func ProcessRequestBody(body []byte) (*RequestInfo, error) {
    // Parse JSON
    var chatRequest ChatCompletionRequest
    json.Unmarshal(body, &chatRequest)

    // Extract information
    return &RequestInfo{
        ModelName: "qwen3-omni",
        Messages: chatRequest.Messages,
        User: extractUserFromAuth(), // "user-123"
        Prompt: "What is the capital of France?",
        MaxTokens: 100,
    }
}
```

#### 3.2 Tokenization

**Code**: `pkg/plugins/gateway/algorithms/tokenizer_pool.go`

```go
func TokenizeRequest(prompt string) ([]int, error) {
    // Using character tokenizer with block_size=128
    tokens := characterTokenizer.Encode(prompt)
    // tokens = [87, 104, 97, 116, 32, 105, 115, ...]  (ASCII values)
    return tokens
}
```

#### 3.3 Routing Algorithm Execution

**Code**: `pkg/plugins/gateway/algorithms/prefix_cache.go`

**Routing Decision Process**:

```go
func Route(tokens []int, pods []*PodInfo) *PodInfo {
    // Step 1: Check load imbalance
    if isLoadImbalanced(pods) {
        // Running requests: [2, 3, 18, 2, 1, 3, 2, 4, 2, 3]
        // Max=18, Min=1, Diff=17 > threshold(16)
        return selectLeastLoadedPod(pods)  // Returns pod-4 with 1 request
    }

    // Step 2: Calculate prefix hashes
    hashes := calculatePrefixHashes(tokens, blockSize=128)
    // hashes = ["hash_block_0", "hash_block_1", ...]

    // Step 3: Check prefix cache hits
    matchedPods := checkPrefixCache(hashes, pods)
    // Example result:
    // pod-0: 60% prefix match (3/5 blocks cached)
    // pod-2: 80% prefix match (4/5 blocks cached)
    // pod-5: 40% prefix match (2/5 blocks cached)

    // Step 4: Select pod with highest prefix match and acceptable load
    sortedPods := sortByPrefixMatch(matchedPods)
    for _, pod := range sortedPods {
        meanLoad := calculateMean(pods)  // 4.0
        stdDev := calculateStdDev(pods)   // 4.5
        threshold := meanLoad + 2*stdDev  // 13.0

        if pod.RunningRequests < threshold {
            updatePrefixCache(pod, hashes)  // Update cache with new blocks
            return pod  // Returns pod-2 (80% match, 18 requests < 13.0 fails)
                       // Falls through to pod-0 (60% match, 2 requests < 13.0)
        }
    }

    // Fallback: least loaded pod
    return selectLeastLoadedPod(pods)
}
```

**Result**: Gateway selects **pod-0** (`qwen3-omni-inference-0`) at IP `10.1.2.3:8000`

#### 3.4 Response to Envoy

**Code**: `pkg/plugins/gateway/gateway_rsp_headers.go`

```go
func BuildResponse(selectedPod *PodInfo) *ExternalProcessorResponse {
    return &ExternalProcessorResponse{
        HeaderMutation: {
            SetHeaders: {
                "x-aibrix-pod": selectedPod.Name,
                "x-aibrix-cache-hit": "0.6",  // 60% prefix match
            }
        },
        RouteDirective: {
            Cluster: "qwen3-omni-inference",
            Host: selectedPod.IP,
            Port: selectedPod.Port,  // 8000
        }
    }
}
```

### Step 4: Envoy Forwards to Selected Pod

**Envoy Action**:
```
POST http://10.1.2.3:8000/v1/chat/completions
Headers:
  Content-Type: application/json
  Authorization: Bearer user-123-token
  x-aibrix-pod: qwen3-omni-inference-0
  x-aibrix-cache-hit: 0.6
Body: {original request body}
```

### Step 5: vLLM Processing

**vLLM Engine** (`qwen3-omni-inference-0` pod):

1. **Request Receipt**:
   - Receives chat completion request
   - Adds to request queue

2. **Tokenization** (vLLM internal):
   ```python
   # vLLM tokenizes using model's tokenizer
   input_tokens = tokenizer.encode("What is the capital of France?")
   # input_tokens = [3838, 374, 279, 6864, 315, 9822, 30]  (model-specific)
   ```

3. **KV Cache Check**:
   - Checks if prefix exists in local KV cache
   - 60% cache hit means some blocks are cached
   - Reuses cached KV states for cached blocks

4. **Inference**:
   ```python
   # Prefill phase: Process input tokens
   # - Uses cached KV for matching prefix blocks
   # - Computes KV for new blocks
   # - Generates first output token

   # Decode phase: Auto-regressive generation
   # - Generates tokens one by one
   # - Updates KV cache with new states
   # - Continues until max_tokens or EOS
   ```

5. **Response Generation**:
   ```python
   response = {
       "id": "chatcmpl-123",
       "object": "chat.completion",
       "model": "qwen3-omni",
       "choices": [{
           "message": {
               "role": "assistant",
               "content": "The capital of France is Paris."
           },
           "finish_reason": "stop"
       }],
       "usage": {
           "prompt_tokens": 7,
           "completion_tokens": 7,
           "total_tokens": 14
       }
   }
   ```

### Step 6: Response Flow Back

**vLLM** → **Envoy** → **User**

**AI Runtime Sidecar Actions** (parallel to response):
```python
# python/aibrix/aibrix/metrics/
- Records request metrics:
  - Request latency: 250ms
  - Prompt tokens: 7
  - Completion tokens: 7
  - Throughput: 28 tokens/sec
  - Cache hit ratio: 0.6

- Updates Prometheus metrics:
  vllm_prompt_tokens_total{pod="qwen3-omni-inference-0"} += 7
  vllm_completion_tokens_total{pod="qwen3-omni-inference-0"} += 7
  vllm_request_duration_seconds{pod="qwen3-omni-inference-0"} = 0.25
  vllm_cache_hit_ratio{pod="qwen3-omni-inference-0"} = 0.6
```

**Gateway Plugins Post-Processing**:
```go
// pkg/plugins/gateway/gateway_rsp_body.go
func ProcessResponseBody(body []byte, podInfo *PodInfo) {
    // Extract token counts
    var response ChatCompletionResponse
    json.Unmarshal(body, &response)

    // Update metrics for user "user-123"
    metrics.RecordUserTokens("user-123",
        response.Usage.PromptTokens,
        response.Usage.CompletionTokens)

    // Update pod load tracking
    cache.UpdatePodLoad(podInfo.Name, -1)  // Decrement running requests

    // Update prefix cache statistics
    prefixCache.RecordCacheHit(podInfo.Name, 0.6)
}
```

---

## Autoscaling Flow

### Scenario: Traffic Increases

**Current State**: 10 pods, average load increasing

### Step 1: Metrics Collection

**AI Runtime** in each pod continuously exports metrics:

```python
# python/aibrix/aibrix/metrics/collector.py
def collect_metrics():
    vllm_metrics = fetch_from_vllm("/metrics")

    return {
        "avg_prompt_throughput_toks_per_s": 45.2,  # Current throughput
        "running_requests": 8,                       # Active requests
        "gpu_kv_cache_usage_percent": 75.0,         # KV cache utilization
        "waiting_requests": 12,                      # Queued requests
        "gpu_utilization_percent": 82.0,            # GPU usage
    }
```

### Step 2: PodAutoscaler Definition

User has created a PodAutoscaler:

```yaml
apiVersion: autoscaling.aibrix.ai/v1alpha1
kind: PodAutoscaler
metadata:
  name: qwen3-omni-autoscaler
  namespace: default
spec:
  scaleTargetRef:
    apiVersion: orchestration.aibrix.ai/v1alpha1
    kind: StormService
    name: qwen3-omni-service
  minReplicas: 5
  maxReplicas: 20
  targetMetric: "avg_prompt_throughput_toks_per_s"
  targetValue: "50"  # Target: 50 tokens/sec per pod
  scalingStrategy: "KPA"  # Knative Pod Autoscaler algorithm
```

### Step 3: PodAutoscaler Controller Reconciliation

**Location**: `pkg/controller/podautoscaler/`

**Triggered**: Periodic reconciliation (every 10-30 seconds)

**Process**:

```go
// pkg/controller/podautoscaler/controller.go
func (r *PodAutoscalerReconciler) Reconcile(req Request) (Result, error) {
    // 1. Fetch PodAutoscaler
    pa := &autoscalingv1alpha1.PodAutoscaler{}
    r.Get(ctx, req.NamespacedName, pa)

    // 2. Get target StormService
    ss := &orchestrationv1alpha1.StormService{}
    r.Get(ctx, pa.Spec.ScaleTargetRef, ss)

    // 3. Collect metrics from all pods
    pods := r.listPodsForStormService(ss)
    metrics := r.collectMetrics(pods)

    // Current metrics across 10 pods:
    avgThroughput := metrics.AvgPromptThroughput  // 45.2 toks/s
    targetThroughput := pa.Spec.TargetValue       // 50 toks/s

    // 4. Calculate desired replicas using KPA algorithm
    desiredReplicas := r.calculateKPADesiredReplicas(
        currentReplicas: 10,
        avgMetric: 45.2,
        targetMetric: 50.0,
        stableWindow: 60s,
        panicWindow: 6s,
    )

    // KPA detects throughput dropping below target
    // Calculates: desiredReplicas = ceil(10 * (45.2 / 50.0)) = 10 (no change yet)

    // If load increases further:
    // avgThroughput drops to 35 toks/s
    // desiredReplicas = ceil(10 * (50.0 / 35.0)) = 15

    // 5. Apply scaling constraints
    desiredReplicas = max(pa.Spec.MinReplicas, min(desiredReplicas, pa.Spec.MaxReplicas))
    desiredReplicas = applyScaleUpRate(desiredReplicas, maxScaleUpRate=2)  // Max +2 at a time

    // 6. Update StormService
    if desiredReplicas != ss.Spec.Replicas {
        ss.Spec.Replicas = desiredReplicas  // 12 (scaled from 10)
        r.Update(ctx, ss)
    }

    // 7. Update PodAutoscaler status
    pa.Status.CurrentReplicas = 10
    pa.Status.DesiredReplicas = 12
    pa.Status.LastScaleTime = time.Now()
    r.Status().Update(ctx, pa)
}
```

### Step 4: Scale-Up Cascade

**StormService Controller** detects replica change:

```go
// pkg/controller/stormservice/sync.go
func (r *StormServiceReconciler) Reconcile(req Request) (Result, error) {
    ss := &orchestrationv1alpha1.StormService{}
    r.Get(ctx, req.NamespacedName, ss)

    // Detected: ss.Spec.Replicas changed from 10 to 12

    // Update RoleSet
    roleSet := &orchestrationv1alpha1.RoleSet{}
    r.Get(ctx, roleSetName, roleSet)
    roleSet.Spec.Replicas = 12
    r.Update(ctx, roleSet)
}
```

**RoleSet Controller** → **PodSet Controller** → Creates 2 new pods:
- `qwen3-omni-inference-10`
- `qwen3-omni-inference-11`

### Step 5: New Pods Initialize

Same initialization sequence as before:
1. AI Runtime downloads model (cached, fast)
2. vLLM loads model
3. Pods become Ready
4. Gateway Plugins discovers new pods
5. Routing table updated with 12 total pods

### Step 6: Scale-Down (Later)

When traffic decreases:

```go
// After stable period with low load
avgThroughput := 65.0  // toks/s (higher than target 50)
desiredReplicas = ceil(12 * (50.0 / 65.0)) = 10

// But applies scale-down delay (60s default)
// And max scale-down rate (max -2 at a time)
// Gradually reduces from 12 → 10 → 8 → 5 (min)
```

---

## Complete Request Lifecycle

### Summary Timeline

**T=0ms**: User sends request
```
POST /v1/chat/completions
Body: {"model": "qwen3-omni", "messages": [...]}
```

**T=2ms**: Envoy Gateway receives, forwards to Gateway Plugins
```
ExternalProcessor.ProcessRequest(body, headers)
```

**T=5ms**: Gateway Plugins processing
```
1. Parse request (0.5ms)
2. Tokenize prompt (0.5ms)
3. Calculate prefix hashes (1ms)
4. Query prefix cache (1ms)
5. Select pod using routing algorithm (1ms)
6. Return routing decision (1ms)
```

**T=7ms**: Envoy forwards to selected pod `10.1.2.3:8000`
```
POST http://10.1.2.3:8000/v1/chat/completions
```

**T=10ms**: vLLM receives request, adds to queue

**T=15ms**: vLLM starts processing (prefill phase)
```
- Check KV cache (2ms)
- Compute attention for input tokens (150ms)
- Generate first token (5ms)
```

**T=170ms**: Prefill complete, start decode phase
```
- Auto-regressive generation
- Generate 7 tokens sequentially
- ~10ms per token = 70ms
```

**T=250ms**: Generation complete, vLLM sends response

**T=252ms**: Envoy receives response

**T=253ms**: Gateway Plugins post-processes response
```
- Update user token tracking
- Update pod load metrics
- Record latency
```

**T=255ms**: User receives response
```json
{
  "choices": [{
    "message": {
      "content": "The capital of France is Paris."
    }
  }],
  "usage": {"total_tokens": 14}
}
```

**T=256ms**: AI Runtime records metrics asynchronously
```python
vllm_request_duration_seconds = 0.25
vllm_tokens_per_second = 56.0
vllm_cache_hit_ratio = 0.6
```

**T=10s-30s**: PodAutoscaler evaluates metrics
```
If needed, triggers scaling StormService replicas
```

---

## Advanced Scenarios

### Scenario 1: Prefill-Decode Disaggregation

For very large models, you can separate prefill and decode phases:

**StormService Config**:
```yaml
spec:
  roles:
    - name: prefill
      replicas: 4
      template:
        metadata:
          labels:
            role-name: prefill
            model.aibrix.ai/name: qwen3-omni
    - name: decode
      replicas: 6
      template:
        metadata:
          labels:
            role-name: decode
            model.aibrix.ai/name: qwen3-omni
```

**Gateway Routing** (`pkg/plugins/gateway/algorithms/pd_disaggregation.go`):
```go
func Route(request *Request, pods []*Pod) *Pod {
    // 1. Filter pods by role
    prefillPods := filterByLabel(pods, "role-name=prefill")
    decodePods := filterByLabel(pods, "role-name=decode")

    // 2. Select prefill pod and send prefill request
    prefillPod := selectPrefillPod(prefillPods)
    sendPrefillRequest(prefillPod, request.Tokens)

    // 3. Return decode pod for main request
    return selectDecodePod(decodePods)
}
```

<!-- TODO:detail -->
### Scenario 2: LoRA Adapters

**ModelAdapter Definition**:
```yaml
apiVersion: model.aibrix.ai/v1alpha1
kind: ModelAdapter
metadata:
  name: qwen3-omni-math-adapter
spec:
  baseModel: qwen3-omni
  adapterSource: "s3://my-bucket/qwen3-math-lora"
  targetPods:
    matchLabels:
      model.aibrix.ai/name: qwen3-omni
```

**ModelAdapter Controller** (`pkg/controller/modeladapter/`):
- Downloads LoRA weights
- Injects into vLLM via API
- Updates routing metadata

<!-- TODO: detail -->
### Scenario 3: Distributed KV Cache

**KVCache Definition**:
```yaml
apiVersion: orchestration.aibrix.ai/v1alpha1
kind: KVCache
metadata:
  name: qwen3-omni-kvcache
spec:
  mode: centralized
  cache:
    image: aibrix/vineyardd:latest
    resources:
      memory: "32Gi"
```

**Effect**:
- All 10 vLLM pods connect to centralized KV cache
- Prefix cache shared across all pods
- Higher cache hit rates
- Reduced memory per pod

---

## Component Communication Diagram

```
┌─────────────┐
│   User      │
└──────┬──────┘
       │ 1. HTTP Request
       ▼
┌─────────────────────────────────────────────┐
│         Envoy Gateway                       │
│  - TLS termination                          │
│  - Rate limiting                            │
└──────┬──────────────────────────────────────┘
       │ 2. ExternalProcessor call
       ▼
┌─────────────────────────────────────────────┐
│      Gateway Plugins (Go)                   │
│  ┌───────────────────────────────────────┐  │
│  │ Request Parser                        │  │
│  │  - Extract model, tokens, user        │  │
│  └────────────┬──────────────────────────┘  │
│               ▼                              │
│  ┌───────────────────────────────────────┐  │
│  │ Routing Algorithm                     │  │
│  │  - Prefix cache aware                 │  │
│  │  - Load balancing                     │  │
│  │  - Fairness (VTC)                     │  │
│  └────────────┬──────────────────────────┘  │
│               │                              │
│               │ 3. Query cache & metrics     │
│               ▼                              │
│  ┌───────────────────────────────────────┐  │
│  │ Cache Layer (pkg/cache/)              │  │
│  │  - Prefix cache                       │  │
│  │  - Pod metrics                        │  │
│  │  - Load tracking                      │  │
│  └───────────────────────────────────────┘  │
└──────┬──────────────────────────────────────┘
       │ 4. Return selected pod
       ▼
┌─────────────────────────────────────────────┐
│         Envoy Gateway                       │
│  - Routes to selected pod IP:port          │
└──────┬──────────────────────────────────────┘
       │ 5. Forward request
       ▼
┌─────────────────────────────────────────────┐
│  Inference Pod (qwen3-omni-inference-X)     │
│  ┌───────────────────────────────────────┐  │
│  │ vLLM Engine                           │  │
│  │  - Model inference                    │  │
│  │  - KV cache management                │  │
│  │  - Token generation                   │  │
│  └────────────┬──────────────────────────┘  │
│               │ Metrics                      │
│               ▼                              │
│  ┌───────────────────────────────────────┐  │
│  │ AI Runtime Sidecar (Python)           │  │
│  │  - Metric collection                  │  │
│  │  - Standardization                    │  │
│  │  - Prometheus export                  │  │
│  └────────────┬──────────────────────────┘  │
└───────────────┼──────────────────────────────┘
                │ 6. Metrics
                ▼
┌─────────────────────────────────────────────┐
│    Controller Manager (Go)                  │
│  ┌───────────────────────────────────────┐  │
│  │ PodAutoscaler Controller              │  │
│  │  - Scrapes metrics                    │  │
│  │  - Calculates desired replicas        │  │
│  │  - Updates StormService               │  │
│  └────────────┬──────────────────────────┘  │
│               │ 7. Scale command             │
│               ▼                              │
│  ┌───────────────────────────────────────┐  │
│  │ StormService Controller               │  │
│  │  - Updates RoleSet replicas           │  │
│  └────────────┬──────────────────────────┘  │
│               │                              │
│               ▼                              │
│  ┌───────────────────────────────────────┐  │
│  │ RoleSet → PodSet → Pod Creation       │  │
│  └───────────────────────────────────────┘  │
└─────────────────────────────────────────────┘
```

---

## Key Takeaways

1. **Layered Architecture**:
   - Control Plane (Controllers) manages resources
   - Data Plane (Gateway + vLLM) serves requests
   - Clear separation of concerns

2. **Resource Hierarchy**:
   ```
   StormService → RoleSet → PodSet → Pods
   ```

3. **Intelligent Routing**:
   - Prefix cache awareness reduces latency
   - Load balancing prevents hotspots
   - Fairness ensures QoS across users

4. **Dynamic Scaling**:
   - Metrics-driven autoscaling
   - LLM-specific metrics (tokens/sec, KV cache)
   - Gradual scale-up/down with safety limits

5. **Extensibility**:
   - Multiple routing algorithms
   - LoRA adapter support
   - Different inference engines (vLLM, SGLang)
   - Distributed KV cache options

This end-to-end flow demonstrates how AIBrix orchestrates complex LLM inference infrastructure with Kubernetes-native primitives and intelligent data plane routing.

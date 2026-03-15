# AIBrix Component Interactions & State Machines

This document provides detailed interaction diagrams and state machines for understanding how AIBrix components work together.

## Table of Contents

1. [Controller Reconciliation State Machine](#controller-reconciliation-state-machine)
2. [Request Routing State Machine](#request-routing-state-machine)
3. [Autoscaling State Machine](#autoscaling-state-machine)
4. [Pod Lifecycle States](#pod-lifecycle-states)
5. [Sequence Diagrams](#sequence-diagrams)

---

## Controller Reconciliation State Machine

### StormService Controller States

```
┌─────────────────────────────────────────────────────────────────┐
│                    StormService State Machine                    │
└─────────────────────────────────────────────────────────────────┘

[Initial] ──create──▶ [Pending]
                         │
                         │ validate spec
                         ▼
                      [Creating]
                         │
                         │ create RoleSet
                         ▼
                      [Updating]
                         │
                         │ reconcile RoleSets
                         ▼
                      [Ready] ◀──────┐
                         │           │
                         │           │ periodic reconciliation
                         └───────────┘
                         │
                         │ spec change
                         ▼
                   [Reconciling]
                         │
                         ├──▶ [InPlaceUpdate]
                         │        │
                         │        └──▶ update pods in place
                         │
                         └──▶ [RollingUpdate]
                                  │
                                  └──▶ rolling update pods

```

**State Transitions**:

| From State | Event | To State | Action |
|------------|-------|----------|--------|
| Initial | StormService created | Pending | Validate spec |
| Pending | Spec valid | Creating | Create RoleSet resources |
| Creating | RoleSets created | Updating | Watch RoleSet status |
| Updating | All RoleSets ready | Ready | Update StormService status |
| Ready | Spec changed | Reconciling | Determine update strategy |
| Reconciling | updateStrategy=InPlace | InPlaceUpdate | Update pods without recreation |
| Reconciling | updateStrategy=RollingUpdate | RollingUpdate | Rolling update pods |

---

## Request Routing State Machine

### Gateway Plugin Request Processing

```
┌─────────────────────────────────────────────────────────────────┐
│               Request Processing State Machine                   │
└─────────────────────────────────────────────────────────────────┘

[Request Received]
        │
        ▼
[Parse Headers] ────error───▶ [Reject: 400]
        │
        │ success
        ▼
[Parse Body] ────error───▶ [Reject: 400]
        │
        │ extract model name
        ▼
[Lookup Model Pods] ────not found───▶ [Reject: 404]
        │
        │ found N pods
        ▼
[Check Pod Availability]
        │
        ├─▶ no ready pods ──▶ [Reject: 503]
        │
        │ M ready pods (M > 0)
        ▼
[Execute Routing Algorithm]
        │
        ├─▶ [Prefix Cache Routing]
        │        │
        │        ├─▶ [Tokenize Request]
        │        │        │
        │        │        ▼
        │        │   [Calculate Hashes]
        │        │        │
        │        │        ▼
        │        │   [Query Cache]
        │        │        │
        │        │        ├─▶ cache hit ──▶ [Score Pods]
        │        │        │
        │        │        └─▶ no hit ──▶ [Fallback: Least Load]
        │        │
        │        └─▶ [Select Best Pod]
        │
        ├─▶ [VTC Routing]
        │        │
        │        └─▶ [Calculate Fairness Score] ──▶ [Select Pod]
        │
        ├─▶ [PD Disaggregation]
        │        │
        │        ├─▶ [Send Prefill Request]
        │        │
        │        └─▶ [Select Decode Pod]
        │
        └─▶ [Other Algorithms]

        │ pod selected
        ▼
[Update Metrics]
        │
        ▼
[Return Routing Decision to Envoy]
        │
        ▼
[Wait for Response]
        │
        ▼
[Process Response]
        │
        ├─▶ [Update User Token Tracking]
        │
        ├─▶ [Update Pod Load]
        │
        └─▶ [Update Cache Statistics]

        │
        ▼
[Complete]
```

### Routing Decision Tree

```
Decision: Which pod should handle this request?

START
  │
  ▼
Is there load imbalance? (max - min > threshold)
  │
  ├─YES─▶ SELECT pod with minimum running requests ─▶ END
  │
  └─NO
      │
      ▼
  Calculate prefix hashes for request tokens
      │
      ▼
  Query prefix cache for each pod
      │
      ▼
  Any pods with prefix match?
      │
      ├─NO─▶ SELECT pod with minimum running requests ─▶ END
      │
      └─YES
          │
          ▼
      Sort pods by prefix match % (descending)
          │
          ▼
      For each pod (highest match first):
          │
          ▼
      Is pod.runningRequests < mean + k*stddev?
          │
          ├─YES─▶ SELECT this pod ─▶ END
          │
          └─NO─▶ Try next pod
              │
              ▼
          All pods overloaded?
              │
              └─YES─▶ SELECT pod with min requests ─▶ END
```

---

## Autoscaling State Machine

### PodAutoscaler States

```
┌─────────────────────────────────────────────────────────────────┐
│               PodAutoscaler State Machine                        │
└─────────────────────────────────────────────────────────────────┘

[Created]
    │
    ▼
[Initializing]
    │
    │ validate spec
    ▼
[Active] ◀──────────┐
    │               │
    │               │ metrics stable
    │               │
    │ every reconcile interval (10-30s)
    ▼               │
[Collecting Metrics]
    │
    ▼
[Calculating Desired Replicas]
    │
    ├─▶ current == desired ──▶ [Active]
    │
    ├─▶ scale up needed
    │       │
    │       ▼
    │   [Checking Scale-Up Rate]
    │       │
    │       ├─▶ within rate limit
    │       │       │
    │       │       ▼
    │       │   [Scaling Up] ──▶ update target ──▶ [Active]
    │       │
    │       └─▶ exceeds rate limit
    │               │
    │               └─▶ [Rate Limited] ──wait──▶ [Active]
    │
    └─▶ scale down needed
            │
            ▼
        [Checking Scale-Down Delay]
            │
            ├─▶ delay satisfied
            │       │
            │       ▼
            │   [Checking Scale-Down Rate]
            │       │
            │       └─▶ [Scaling Down] ──▶ update target ──▶ [Active]
            │
            └─▶ delay not satisfied
                    │
                    └─▶ [Delayed] ──wait──▶ [Active]
```

### Scaling Decision Algorithm

```python
def calculate_desired_replicas(
    current_replicas: int,
    current_metric: float,
    target_metric: float,
    min_replicas: int,
    max_replicas: int,
    scale_up_rate: int,
    scale_down_rate: int,
    scale_down_delay: timedelta
) -> int:
    """
    KPA (Knative Pod Autoscaler) Algorithm
    """

    # Step 1: Calculate raw desired replicas
    if current_metric == 0:
        return min_replicas

    raw_desired = ceil(current_replicas * (target_metric / current_metric))

    # Step 2: Apply min/max bounds
    desired = max(min_replicas, min(raw_desired, max_replicas))

    # Step 3: Apply rate limits
    if desired > current_replicas:
        # Scale up: limit increase rate
        max_increase = current_replicas + scale_up_rate
        desired = min(desired, max_increase)
        return desired

    elif desired < current_replicas:
        # Scale down: check delay and limit decrease rate
        if time_since_last_scale < scale_down_delay:
            return current_replicas  # Wait for delay

        max_decrease = current_replicas - scale_down_rate
        desired = max(desired, max_decrease)
        return desired

    else:
        # No change
        return current_replicas
```

---

## Pod Lifecycle States

### Inference Pod Initialization

```
┌─────────────────────────────────────────────────────────────────┐
│                  Pod Lifecycle States                            │
└─────────────────────────────────────────────────────────────────┘

[PodSet Creates Pod]
        │
        ▼
[Pod Scheduled]
        │
        │ kubelet starts containers
        ▼
┌────────────────────────────┐
│ Init Phase (if configured) │
│  - Download model          │
│  - Prepare volumes         │
└─────────┬──────────────────┘
          │
          ▼
┌────────────────────────────┐
│ AI Runtime Starts          │
│  [Runtime: Initializing]   │
│     │                      │
│     ├─▶ Download model     │
│     │   (if not cached)    │
│     │                      │
│     ├─▶ Setup metrics      │
│     │   collection         │
│     │                      │
│     └─▶ Register metadata  │
│                            │
│  [Runtime: Ready]          │
└─────────┬──────────────────┘
          │
          │ (parallel)
          ▼
┌────────────────────────────┐
│ vLLM Engine Starts         │
│  [vLLM: Loading Model]     │
│     │                      │
│     ├─▶ Load weights       │
│     │   to GPU             │
│     │                      │
│     ├─▶ Initialize         │
│     │   KV cache           │
│     │                      │
│     ├─▶ Start HTTP server  │
│     │   :8000              │
│     │                      │
│     └─▶ Export metrics     │
│         :8000/metrics      │
│                            │
│  [vLLM: Ready]             │
└─────────┬──────────────────┘
          │
          ▼
[Pod Ready]
          │
          ├─▶ Readiness probe passes
          │
          ├─▶ Pod IP added to Service endpoints
          │
          └─▶ Gateway Plugins discovers pod

          │
          ▼
[Serving Requests] ◀──────┐
          │                │
          │                │ continuous
          └────────────────┘

          │
          │ (termination signal)
          ▼
[Graceful Shutdown]
          │
          ├─▶ Stop accepting new requests
          │
          ├─▶ Finish in-flight requests
          │
          └─▶ Save state (if needed)

          │
          ▼
[Terminated]
```

### Pod Health States

```
Pod Health State Machine

[Unknown]
    │
    │ readiness probe
    ▼
[Starting]
    │
    ├─▶ probe fails ──▶ [Not Ready] ──┐
    │                                  │
    │                                  │ retry
    │ probe succeeds                   │
    ▼                                  │
[Ready] ◀──────────────────────────────┘
    │
    │ serving requests
    │
    ├─▶ probe fails ──▶ [Degraded]
    │                       │
    │                       ├─▶ recover ──▶ [Ready]
    │                       │
    │                       └─▶ too many failures ──▶ [Failed]
    │                                                      │
    │                                                      │
    │                                                      ▼
    │                                                  [Restarting]
    │
    │ termination signal
    ▼
[Terminating]
    │
    ▼
[Terminated]
```

---

## Sequence Diagrams

### 1. Deployment Sequence

```
User    Controller    StormService    RoleSet    PodSet    K8s API    Pods
 │           │             │             │          │          │        │
 │ create    │             │             │          │          │        │
 │ StormSvc  │             │             │          │          │        │
 ├──────────►│             │             │          │          │        │
 │           │             │             │          │          │        │
 │           │ watch event │             │          │          │        │
 │           ├────────────►│             │          │          │        │
 │           │             │             │          │          │        │
 │           │             │ create      │          │          │        │
 │           │             │ RoleSet     │          │          │        │
 │           │             ├────────────►│          │          │        │
 │           │             │             │          │          │        │
 │           │             │             │ create   │          │        │
 │           │             │             │ PodSet   │          │        │
 │           │             │             ├─────────►│          │        │
 │           │             │             │          │          │        │
 │           │             │             │          │ create   │        │
 │           │             │             │          │ Pods     │        │
 │           │             │             │          ├─────────►│        │
 │           │             │             │          │          │        │
 │           │             │             │          │          │ schedule
 │           │             │             │          │          ├───────►│
 │           │             │             │          │          │        │
 │           │             │             │          │          │ init   │
 │           │             │             │          │          │ (AI Rt)│
 │           │             │             │          │          │◄───────┤
 │           │             │             │          │          │        │
 │           │             │             │          │          │ start  │
 │           │             │             │          │          │ vLLM   │
 │           │             │             │          │          │◄───────┤
 │           │             │             │          │          │        │
 │           │             │             │          │          │ ready  │
 │           │             │             │          │◄─────────┤◄───────┤
 │           │             │             │◄─────────┤          │        │
 │           │             │◄────────────┤          │          │        │
 │           │◄────────────┤             │          │          │        │
 │◄──────────┤             │             │          │          │        │
 │ deployed  │             │             │          │          │        │
```

### 2. Request Processing Sequence

```
User  Envoy  Gateway   Cache   Pods    vLLM
      Gateway Plugins
 │      │       │        │       │       │
 │ POST │       │        │       │       │
 │ req  │       │       │       │       │
 ├─────►│       │        │       │       │
 │      │       │        │       │       │
 │      │ ext   │        │       │       │
 │      │ proc  │        │       │       │
 │      ├──────►│        │       │       │
 │      │       │        │       │       │
 │      │       │ parse  │       │       │
 │      │       │ tokenize       │       │
 │      │       │────────┤       │       │
 │      │       │        │       │       │
 │      │       │ query  │       │       │
 │      │       │ cache  │       │       │
 │      │       ├───────►│       │       │
 │      │       │◄───────┤       │       │
 │      │       │ cache  │       │       │
 │      │       │ data   │       │       │
 │      │       │        │       │       │
 │      │       │ select │       │       │
 │      │       │ pod    │       │       │
 │      │       ├────────┘       │       │
 │      │       │                │       │
 │      │◄──────┤                │       │
 │      │ route │                │       │
 │      │ to    │                │       │
 │      │ pod-3 │                │       │
 │      │       │                │       │
 │      │ forward                │       │
 │      ├────────────────────────►       │
 │      │                        │       │
 │      │                        │ infer │
 │      │                        ├──────►│
 │      │                        │       │
 │      │                        │       │ prefill
 │      │                        │       │ decode
 │      │                        │       │ generate
 │      │                        │       ├────────┐
 │      │                        │       │        │
 │      │                        │       │◄───────┘
 │      │                        │◄──────┤
 │      │                        │ resp  │
 │      │◄───────────────────────┤       │
 │      │                        │       │
 │      │ response               │       │
 │      ├──────►│                │       │
 │      │       │ update         │       │
 │      │       │ metrics        │       │
 │      │       ├───────►        │       │
 │      │       │                │       │
 │◄─────┤       │                │       │
 │ resp │       │                │       │
```

### 3. Autoscaling Sequence

```
Pods   AI Runtime  PodAutoscaler  StormService  RoleSet  PodSet  New Pods
 │          │            │              │          │        │        │
 │ serve    │            │              │          │        │        │
 │ requests │            │              │          │        │        │
 ├──────────┤            │              │          │        │        │
 │          │            │              │          │        │        │
 │          │ collect    │              │          │        │        │
 │          │ metrics    │              │          │        │        │
 │          ├────────────┐              │          │        │        │
 │          │            │              │          │        │        │
 │          │ export     │              │          │        │        │
 │          │ prometheus │              │          │        │        │
 │          ├────────────┘              │          │        │        │
 │          │            │              │          │        │        │
 │          │            │ periodic     │          │        │        │
 │          │            │ reconcile    │          │        │        │
 │          │            ├──────────────┐          │        │        │
 │          │            │              │          │        │        │
 │          │◄───────────┤ scrape       │          │        │        │
 │          │            │ metrics      │          │        │        │
 │          ├────────────►              │          │        │        │
 │          │ metrics    │              │          │        │        │
 │          │            │              │          │        │        │
 │          │            │ calculate    │          │        │        │
 │          │            │ desired      │          │        │        │
 │          │            │ replicas     │          │        │        │
 │          │            ├──────────────┐          │        │        │
 │          │            │◄─────────────┘          │        │        │
 │          │            │              │          │        │        │
 │          │            │ update       │          │        │        │
 │          │            │ replicas     │          │        │        │
 │          │            ├─────────────►│          │        │        │
 │          │            │              │          │        │        │
 │          │            │              │ reconcile│        │        │
 │          │            │              ├─────────►│        │        │
 │          │            │              │          │        │        │
 │          │            │              │          │ update │        │
 │          │            │              │          ├───────►│        │
 │          │            │              │          │        │        │
 │          │            │              │          │        │ create │
 │          │            │              │          │        │ new    │
 │          │            │              │          │        ├───────►│
 │          │            │              │          │        │        │
 │          │            │              │          │        │        │ init
 │          │            │              │          │        │        │ start
 │          │            │              │          │        │◄───────┤
 │          │            │              │          │◄───────┤        │
 │          │            │              │◄─────────┤        │        │
 │          │            │◄─────────────┤          │        │        │
 │          │            │ scaled       │          │        │        │
```

---

## Component Interaction Patterns

### 1. Watch-React Pattern

**Used by**: All Controllers

```
┌──────────────┐
│ K8s API      │
│ Server       │
└──────┬───────┘
       │
       │ Watch stream
       ▼
┌──────────────┐         ┌──────────────┐
│ Controller   │─────────►│ Work Queue   │
│ Informer     │  enqueue │              │
└──────────────┘         └──────┬───────┘
                                │
                                │ dequeue
                                ▼
                         ┌──────────────┐
                         │ Reconcile    │
                         │ Function     │
                         └──────┬───────┘
                                │
                                │ update
                                ▼
                         ┌──────────────┐
                         │ K8s API      │
                         │ Server       │
                         └──────────────┘
```

### 2. External Processor Pattern

**Used by**: Gateway Plugins

```
┌──────────────┐
│ Envoy        │
│ Gateway      │
└──────┬───────┘
       │
       │ gRPC stream
       ▼
┌──────────────────────┐
│ Gateway Plugins      │
│ External Processor   │
│                      │
│ ProcessRequest()     │
│  ├─ parse           │
│  ├─ route           │
│  └─ respond         │
└──────┬───────────────┘
       │
       │ routing decision
       ▼
┌──────────────┐
│ Envoy        │
│ forwards     │
│ to pod       │
└──────────────┘
```

### 3. Sidecar Pattern

**Used by**: AI Runtime

```
┌────────────────────────────┐
│ Pod                        │
│                            │
│  ┌──────────────────┐      │
│  │ vLLM Engine      │      │
│  │ (main container) │      │
│  │                  │      │
│  │ :8000 (API)      │      │
│  │ :8000/metrics    │      │
│  └────────┬─────────┘      │
│           │                │
│           │ metrics        │
│           ▼                │
│  ┌──────────────────┐      │
│  │ AI Runtime       │      │
│  │ (sidecar)        │      │
│  │                  │      │
│  │ - collect        │      │
│  │ - standardize    │      │
│  │ - export         │      │
│  └──────────────────┘      │
└────────────────────────────┘
```

---

## Key Insights

1. **Event-Driven Architecture**:
   - Controllers use watch-react pattern
   - Asynchronous reconciliation
   - Eventual consistency

2. **Hierarchical Resource Management**:
   - StormService → RoleSet → PodSet → Pods
   - Each level adds abstraction
   - Clear ownership chains

3. **Stateless Data Plane**:
   - Gateway Plugins are stateless
   - State stored in cache layer
   - Horizontal scalability

4. **Metrics-Driven Operations**:
   - AI Runtime collects and standardizes metrics
   - PodAutoscaler uses metrics for decisions
   - Gateway uses metrics for routing

5. **Separation of Concerns**:
   - Control plane manages resources
   - Data plane serves traffic
   - Clear interfaces between components

This component interaction model enables AIBrix to provide sophisticated LLM serving capabilities while maintaining Kubernetes-native operational patterns.

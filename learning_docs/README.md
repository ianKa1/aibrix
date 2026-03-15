# AIBrix Learning Documentation

This directory contains comprehensive learning materials to help you understand how AIBrix works internally.

## Documents Overview

### 1. [End-to-End Flow Example](./end-to-end-flow-example.md)
**Best for**: Understanding the complete system in action

A detailed walkthrough of deploying and serving 10 Qwen3-omni model instances, tracing data flow from user request to response.

**Topics covered**:
- Complete deployment sequence (StormService → RoleSet → PodSet → Pods)
- Request processing pipeline (Envoy → Gateway → vLLM)
- Autoscaling workflow
- Component activation timeline
- Advanced scenarios (prefill-decode disaggregation, LoRA adapters, distributed KV cache)

**When to read**: Start here if you want to see the entire system working together with a concrete example.

---

### 2. [Component Interactions](./component-interactions.md)
**Best for**: Understanding how components communicate

State machines, sequence diagrams, and interaction patterns for all AIBrix components.

**Topics covered**:
- Controller reconciliation state machines (StormService, RoleSet, PodSet)
- Request routing state machine and decision trees
- Autoscaling state machine and scaling algorithms
- Pod lifecycle states
- Sequence diagrams for deployment, request processing, and autoscaling
- Component interaction patterns (watch-react, external processor, sidecar)

**When to read**: Read this after the end-to-end flow to understand the internal state transitions and communication patterns.

---

### 3. [Quick Reference Guide](./quick-reference.md)
**Best for**: Day-to-day operations and troubleshooting

Practical commands, debugging techniques, and configuration reference.

**Topics covered**:
- Common kubectl commands for AIBrix resources
- Debugging guide (pod not starting, routing issues, autoscaling, latency, OOM)
- Architecture quick reference (component locations, responsibilities, hierarchy)
- Metrics reference (vLLM, AI Runtime, Gateway, PodAutoscaler)
- Configuration parameters (environment variables, annotations, vLLM args)
- Troubleshooting checklist
- Quick deployment example

**When to read**: Keep this handy for debugging and operational tasks.

---

## Learning Path

### For New Users

1. **Start with basics** (30 mins)
   - Read the main [README.md](../README.md) in the project root
   - Review [CLAUDE.md](../CLAUDE.md) for development commands and architecture overview

2. **Understand the flow** (1-2 hours)
   - Read [End-to-End Flow Example](./end-to-end-flow-example.md) completely
   - Focus on sections:
     - Component Architecture
     - Deployment Flow
     - Request Processing Flow

3. **Deep dive into interactions** (1 hour)
   - Read [Component Interactions](./component-interactions.md)
   - Pay attention to:
     - State machines for controllers
     - Sequence diagrams

4. **Hands-on practice** (2-3 hours)
   - Follow the quick deployment example in [Quick Reference](./quick-reference.md)
   - Deploy a test model
   - Send test requests
   - Watch autoscaling in action

5. **Explore advanced topics** (ongoing)
   - Read design documents in `docs/source/designs/`
   - Review specific feature docs in `docs/source/features/`
   - Explore source code in `pkg/` and `python/`

### For Developers

If you're contributing to AIBrix:

1. **Understand the architecture** (1 hour)
   - Read [End-to-End Flow](./end-to-end-flow-example.md) - Component Architecture section
   - Read [Component Interactions](./component-interactions.md) - State machines and patterns

2. **Review the codebase structure** (30 mins)
   - [CLAUDE.md](../CLAUDE.md) - Key Files and Entry Points section
   - [Component Interactions](./component-interactions.md) - Component Locations table

3. **Learn the development workflow** (30 mins)
   - [CLAUDE.md](../CLAUDE.md) - Development Commands section
   - [development/README.md](../development/README.md)

4. **Understand testing** (30 mins)
   - [test/README.md](../test/README.md)
   - [CLAUDE.md](../CLAUDE.md) - Testing section

5. **Follow contribution guidelines** (15 mins)
   - [CONTRIBUTING.md](../CONTRIBUTING.md)

### For Operators

If you're deploying and managing AIBrix in production:

1. **Deployment basics** (1 hour)
   - [End-to-End Flow](./end-to-end-flow-example.md) - Initial Setup and Deployment Flow
   - [Quick Reference](./quick-reference.md) - Quick Deployment Example

2. **Operational knowledge** (2 hours)
   - [Quick Reference](./quick-reference.md) - Complete guide
   - [Metrics Reference](./quick-reference.md#metrics-reference) section
   - [Configuration Parameters](./quick-reference.md#configuration-parameters) section

3. **Troubleshooting skills** (1 hour)
   - [Quick Reference](./quick-reference.md) - Debugging Guide
   - [Quick Reference](./quick-reference.md) - Troubleshooting Checklist

4. **Advanced features** (ongoing)
   - `docs/source/features/` - Feature-specific documentation
   - `samples/` - Example configurations

---

## Key Concepts to Understand

### Resource Hierarchy

```
StormService (high-level service definition)
  └─ RoleSet (group of pods with same role)
      └─ PodSet (manages pod lifecycle)
          └─ Pods (actual inference workload)
              ├─ vLLM container (inference engine)
              └─ AI Runtime sidecar (metrics, management)
```

### Control Plane vs Data Plane

**Control Plane** (manages resources):
- Controller Manager (Go)
  - StormService Controller
  - RoleSet Controller
  - PodSet Controller
  - PodAutoscaler Controller
  - ModelAdapter Controller
  - KVCache Controller

**Data Plane** (serves requests):
- Envoy Gateway (ingress)
- Gateway Plugins (routing, load balancing)
- vLLM pods (inference)
- AI Runtime (metrics collection)

### Request Flow

```
User → Envoy Gateway → Gateway Plugins → Selected vLLM Pod → AI Runtime (metrics) → PodAutoscaler (scaling)
```

### Autoscaling Flow

```
AI Runtime (collect metrics) → PodAutoscaler (calculate desired replicas) →
StormService (update replicas) → RoleSet → PodSet → New Pods
```

---

## Common Questions

### Q: How does routing work?

**A**: Gateway Plugins implements multiple routing algorithms:
- **prefix-aware** (default): Routes based on KV cache prefix matching to maximize cache hits
- **least-request**: Simple load balancing by request count
- **vtc-basic**: Fairness-based routing considering user token consumption
- **pd-disaggregation**: Splits prefill and decode phases to different pods

See [Request Routing State Machine](./component-interactions.md#request-routing-state-machine) for details.

### Q: How does autoscaling work?

**A**: PodAutoscaler watches metrics from vLLM pods (via AI Runtime), calculates desired replicas using KPA algorithm, and updates the StormService spec. The controller chain then creates or removes pods.

See [Autoscaling Flow](./end-to-end-flow-example.md#autoscaling-flow) for detailed walkthrough.

### Q: What happens when a pod starts?

**A**:
1. Kubernetes schedules pod to node with GPU
2. AI Runtime sidecar starts, downloads model (if needed)
3. vLLM container starts, loads model into GPU
4. Both become ready, pod marked Ready
5. Gateway Plugins discovers pod via labels
6. Pod added to routing pool

See [Pod Lifecycle States](./component-interactions.md#pod-lifecycle-states) for state machine.

### Q: How do I debug routing issues?

**A**: Check these in order:
1. Are pods Ready? `kubectl get pods -l model.aibrix.ai/name=<model>`
2. Do pods have correct labels? `kubectl get pod <name> --show-labels`
3. Did Gateway discover them? Check Gateway Plugins logs
4. Can you access pod directly? `kubectl port-forward` and test
5. Is Envoy routing configured? Check HTTPRoute resources

See [Debugging Guide](./quick-reference.md#debugging-guide) for complete checklist.

### Q: What metrics should I monitor?

**A**: Key metrics:
- **vLLM**: `vllm_running_requests`, `vllm_gpu_kv_cache_usage_percent`, `avg_prompt_throughput_toks_per_s`
- **Gateway**: `aibrix_prefix_cache_hits_total`, `aibrix_routing_duration_seconds`
- **PodAutoscaler**: `aibrix_autoscaler_desired_replicas`, `aibrix_autoscaler_current_replicas`

See [Metrics Reference](./quick-reference.md#metrics-reference) for complete list.

---

## Additional Resources

### Official Documentation
- [AIBrix Documentation](https://aibrix.readthedocs.io/)
- [GitHub Repository](https://github.com/vllm-project/aibrix)
- [White Paper](https://arxiv.org/abs/2504.03648)

### Design Documents
Located in `docs/source/designs/`:
- `architecture.rst` - Overall architecture
- `aibrix-router.rst` - Router design
- `aibrix-autoscaler.rst` - Autoscaler design
- `aibrix-stormservice.rst` - StormService design
- `aibrix-kvcache-offloading-framework.rst` - KV cache design

### Feature Documentation
Located in `docs/source/features/`:
- `gateway-plugins.rst` - Gateway and routing
- `runtime.rst` - AI Runtime
- `kvcache-offloading.rst` - Distributed KV cache
- `lora-dynamic-loading.rst` - LoRA adapters
- `multi-node-inference.rst` - Distributed inference

### Sample Configurations
Located in `samples/`:
- `disaggregation/` - Prefill-decode disaggregation examples
- `heterogeneous/` - Mixed GPU serving
- `multimodality/` - Multimodal models

---

## Feedback and Contributions

If you find errors or have suggestions for these learning documents:

1. Open an issue: https://github.com/vllm-project/aibrix/issues
2. Submit a PR with improvements
3. Ask in Slack: [#aibrix](https://vllm-dev.slack.com/archives/C08EQ883CSV)

These documents are maintained alongside the codebase and updated with each release.

---

## Document Maintenance

| Document | Last Updated | Covers Version |
|----------|-------------|----------------|
| end-to-end-flow-example.md | 2026-03-15 | v0.6.0+ |
| component-interactions.md | 2026-03-15 | v0.6.0+ |
| quick-reference.md | 2026-03-15 | v0.6.0+ |

**Note**: These documents reflect the current state of the `main` branch. For older versions, checkout the corresponding git tag.

# AIBrix Quick Reference Guide

This document provides a quick reference for common operations, debugging, and understanding AIBrix internals.

## Table of Contents

1. [Common kubectl Commands](#common-kubectl-commands)
2. [Debugging Guide](#debugging-guide)
3. [Architecture Quick Reference](#architecture-quick-reference)
4. [Metrics Reference](#metrics-reference)
5. [Configuration Parameters](#configuration-parameters)
6. [Troubleshooting Checklist](#troubleshooting-checklist)

---

## Common kubectl Commands

### Viewing Resources

```bash
# List all AIBrix custom resources
kubectl api-resources | grep aibrix

# Get all StormServices
kubectl get stormservices -A
kubectl get ss -A  # short form

# Get all PodAutoscalers
kubectl get podautoscalers -A
kubectl get pa -A  # short form

# Get all ModelAdapters
kubectl get modeladapters -A

# Get all KVCache resources
kubectl get kvcaches -A

# Get RoleSets for a StormService
kubectl get rolesets -n default -l stormservice=qwen3-omni-service

# Get PodSets for a RoleSet
kubectl get podsets -n default -l roleset=qwen3-omni-inference

# Get all inference pods
kubectl get pods -n default -l model.aibrix.ai/name=qwen3-omni
```

### Inspecting Resource Details

```bash
# Describe StormService
kubectl describe stormservice qwen3-omni-service -n default

# Get StormService YAML
kubectl get stormservice qwen3-omni-service -n default -o yaml

# Check PodAutoscaler status
kubectl get pa qwen3-omni-autoscaler -n default -o jsonpath='{.status}'

# View current and desired replicas
kubectl get pa qwen3-omni-autoscaler -n default -o jsonpath='{.status.currentReplicas}/{.status.desiredReplicas}'

# Check pod labels
kubectl get pods -n default --show-labels

# Get pods by model name
kubectl get pods -l model.aibrix.ai/name=qwen3-omni -n default
```

### Checking Logs

```bash
# Controller Manager logs
kubectl logs -n aibrix-system deployment/aibrix-controller-manager -f

# Gateway Plugins logs
kubectl logs -n aibrix-system deployment/aibrix-gateway-plugins -f

# vLLM logs in a specific pod
kubectl logs qwen3-omni-inference-0 -n default -c vllm

# AI Runtime logs in a specific pod
kubectl logs qwen3-omni-inference-0 -n default -c runtime

# Follow logs from all inference pods
kubectl logs -n default -l model.aibrix.ai/name=qwen3-omni --all-containers=true -f

# Get logs from previous pod instance (after crash)
kubectl logs qwen3-omni-inference-0 -n default -c vllm --previous
```

### Checking Events

```bash
# All events in namespace
kubectl get events -n default --sort-by='.lastTimestamp'

# Events for specific resource
kubectl get events -n default --field-selector involvedObject.name=qwen3-omni-service

# Warning events only
kubectl get events -n default --field-selector type=Warning
```

### Checking Metrics

```bash
# Port-forward to vLLM metrics endpoint
kubectl port-forward qwen3-omni-inference-0 8000:8000 -n default
# Then: curl http://localhost:8000/metrics

# Port-forward to Prometheus (if installed)
kubectl port-forward -n aibrix-system svc/prometheus 9090:9090

# Check Gateway Plugins metrics
kubectl port-forward -n aibrix-system deployment/aibrix-gateway-plugins 9091:9091
# Then: curl http://localhost:9091/metrics
```

### Editing Resources

```bash
# Edit StormService
kubectl edit stormservice qwen3-omni-service -n default

# Scale manually (temporary, autoscaler will override)
kubectl patch stormservice qwen3-omni-service -n default --type merge -p '{"spec":{"replicas":15}}'

# Update PodAutoscaler target
kubectl patch pa qwen3-omni-autoscaler -n default --type merge -p '{"spec":{"targetValue":"60"}}'

# Add annotation to disable autoscaling
kubectl annotate pa qwen3-omni-autoscaler -n default autoscaling.aibrix.ai/disabled="true"

# Remove annotation to enable autoscaling
kubectl annotate pa qwen3-omni-autoscaler -n default autoscaling.aibrix.ai/disabled-
```

---

## Debugging Guide

### Pod Not Starting

**Symptoms**: Pod stuck in Pending or ContainerCreating

**Debug Steps**:

1. Check pod status:
```bash
kubectl describe pod qwen3-omni-inference-0 -n default
```

2. Common issues:
   - **Insufficient GPU resources**: Check node GPU availability
     ```bash
     kubectl describe nodes | grep -A 5 "nvidia.com/gpu"
     ```

   - **Image pull errors**: Verify image name and registry access
     ```bash
     kubectl get pod qwen3-omni-inference-0 -n default -o jsonpath='{.status.containerStatuses[*].state}'
     ```

   - **Volume mount issues**: Check volume availability
     ```bash
     kubectl get pvc -n default
     ```

3. Check events:
```bash
kubectl get events -n default --field-selector involvedObject.name=qwen3-omni-inference-0
```

### Model Download Failing

**Symptoms**: AI Runtime container crashing, logs show download errors

**Debug Steps**:

1. Check runtime logs:
```bash
kubectl logs qwen3-omni-inference-0 -n default -c runtime
```

2. Common issues:
   - **Network issues**: Check egress to HuggingFace/S3
   - **Authentication**: Verify HF token or S3 credentials
   - **Disk space**: Check volume capacity
     ```bash
     kubectl exec qwen3-omni-inference-0 -n default -c runtime -- df -h
     ```

3. Manual test:
```bash
kubectl exec -it qwen3-omni-inference-0 -n default -c runtime -- bash
# Inside container:
python -c "from aibrix.downloader import download_model; download_model('huggingface://Qwen/Qwen3-Omni', '/models/test')"
```

### Requests Not Being Routed

**Symptoms**: 404 or 503 errors from gateway

**Debug Steps**:

1. Check if pods are ready:
```bash
kubectl get pods -n default -l model.aibrix.ai/name=qwen3-omni
```

2. Verify pod labels:
```bash
kubectl get pod qwen3-omni-inference-0 -n default --show-labels | grep "model.aibrix.ai"
```

3. Check Gateway Plugins discovery:
```bash
kubectl logs -n aibrix-system deployment/aibrix-gateway-plugins | grep "discovered pods"
```

4. Test direct pod access:
```bash
kubectl port-forward qwen3-omni-inference-0 8000:8000 -n default
curl -X POST http://localhost:8000/v1/completions \
  -H "Content-Type: application/json" \
  -d '{"model":"qwen3-omni","prompt":"test","max_tokens":5}'
```

5. Check Envoy Gateway configuration:
```bash
kubectl get httproute -n default
kubectl describe httproute -n default
```

### Autoscaling Not Working

**Symptoms**: Replicas not changing despite load

**Debug Steps**:

1. Check PodAutoscaler status:
```bash
kubectl get pa qwen3-omni-autoscaler -n default -o yaml
```

2. Verify metrics are available:
```bash
# Check if metrics are being collected
kubectl logs -n default qwen3-omni-inference-0 -c runtime | grep "metric"
```

3. Check PodAutoscaler controller logs:
```bash
kubectl logs -n aibrix-system deployment/aibrix-controller-manager | grep "podautoscaler"
```

4. Verify target metric exists:
```bash
# Port-forward and check Prometheus
kubectl port-forward qwen3-omni-inference-0 8000:8000 -n default
curl http://localhost:8000/metrics | grep "avg_prompt_throughput"
```

5. Check if disabled:
```bash
kubectl get pa qwen3-omni-autoscaler -n default -o jsonpath='{.metadata.annotations}'
```

### High Latency Issues

**Symptoms**: Slow response times

**Debug Steps**:

1. **Check pod distribution**:
```bash
# See which nodes pods are on
kubectl get pods -n default -l model.aibrix.ai/name=qwen3-omni -o wide
```

2. **Check GPU utilization**:
```bash
# Exec into pod and check nvidia-smi
kubectl exec -it qwen3-omni-inference-0 -n default -c vllm -- nvidia-smi
```

3. **Check vLLM metrics**:
```bash
kubectl port-forward qwen3-omni-inference-0 8000:8000 -n default
curl http://localhost:8000/metrics | grep -E "vllm_queue|vllm_running|vllm_gpu"
```

4. **Check Gateway routing decisions**:
```bash
# Enable debug logging in Gateway Plugins
kubectl set env -n aibrix-system deployment/aibrix-gateway-plugins LOG_LEVEL=debug

# Check logs for routing decisions
kubectl logs -n aibrix-system deployment/aibrix-gateway-plugins | grep "routing"
```

5. **Check prefix cache effectiveness**:
```bash
kubectl logs -n aibrix-system deployment/aibrix-gateway-plugins | grep "cache_hit"
```

### Memory/GPU OOM Issues

**Symptoms**: Pods being OOMKilled or GPU out of memory

**Debug Steps**:

1. Check resource limits:
```bash
kubectl get pod qwen3-omni-inference-0 -n default -o jsonpath='{.spec.containers[*].resources}'
```

2. Check actual usage:
```bash
# CPU and memory
kubectl top pod qwen3-omni-inference-0 -n default

# GPU memory
kubectl exec -it qwen3-omni-inference-0 -n default -c vllm -- nvidia-smi
```

3. Check vLLM KV cache settings:
```bash
kubectl logs qwen3-omni-inference-0 -n default -c vllm | grep "kv_cache"
```

4. Reduce memory usage:
   - Decrease KV cache size
   - Reduce max batch size
   - Use quantization (if supported)

---

## Architecture Quick Reference

### Component Locations

| Component | Code Location | Pod/Deployment |
|-----------|---------------|----------------|
| Controller Manager | `cmd/controllers/main.go` | `aibrix-system/aibrix-controller-manager` |
| Gateway Plugins | `cmd/plugins/main.go` | `aibrix-system/aibrix-gateway-plugins` |
| AI Runtime | `python/aibrix/aibrix/app.py` | Sidecar in inference pods |
| Metadata Service | `python/aibrix/aibrix/metadata/app.py` | `aibrix-system/aibrix-metadata-service` |
| KV Cache Watcher | `cmd/kvcache-watcher/main.go` | `aibrix-system/aibrix-kvcache-watcher` |

### Controller Responsibilities

| Controller | Watches | Creates | Updates |
|------------|---------|---------|---------|
| StormService | StormService | RoleSet | StormService.status, RoleSet.spec |
| RoleSet | RoleSet | PodSet | RoleSet.status, PodSet.spec |
| PodSet | PodSet | Pods | PodSet.status, Pod.spec |
| PodAutoscaler | PodAutoscaler, Pods | - | StormService.spec.replicas |
| ModelAdapter | ModelAdapter, Pods | - | Pod annotations |
| KVCache | KVCache | Deployment, Service | KVCache.status |

### Resource Hierarchy

```
StormService
  └─ RoleSet(s)
       └─ PodSet(s)
            └─ Pod(s)
                ├─ vLLM container
                └─ AI Runtime sidecar
```

### Data Flow

```
User Request
  → Envoy Gateway
    → Gateway Plugins (routing decision)
      → Envoy Gateway (forwards to selected pod)
        → vLLM pod
          → AI Runtime (metrics collection)
            → PodAutoscaler (scaling decision)
```

---

## Metrics Reference

### vLLM Metrics

Key metrics exposed by vLLM on `:8000/metrics`:

| Metric | Description | Type |
|--------|-------------|------|
| `vllm_running_requests` | Current number of running requests | Gauge |
| `vllm_waiting_requests` | Requests waiting in queue | Gauge |
| `vllm_gpu_kv_cache_usage_percent` | GPU KV cache utilization % | Gauge |
| `vllm_gpu_utilization_percent` | GPU utilization % | Gauge |
| `vllm_prompt_tokens_total` | Total prompt tokens processed | Counter |
| `vllm_completion_tokens_total` | Total completion tokens generated | Counter |
| `vllm_request_duration_seconds` | Request latency histogram | Histogram |
| `avg_prompt_throughput_toks_per_s` | Average prompt token throughput | Gauge |
| `avg_generation_throughput_toks_per_s` | Average generation throughput | Gauge |

### AI Runtime Metrics

Standardized metrics from AI Runtime:

| Metric | Description | Used By |
|--------|-------------|---------|
| `aibrix_model_loaded` | Model load status (0/1) | Health checks |
| `aibrix_request_total` | Total requests processed | Monitoring |
| `aibrix_request_duration_seconds` | Request latency | PodAutoscaler |
| `aibrix_cache_hit_ratio` | Prefix cache hit rate | Gateway routing |
| `aibrix_user_tokens_total` | Per-user token consumption | Billing/fairness |

### Gateway Metrics

Gateway Plugins exposes:

| Metric | Description |
|--------|-------------|
| `aibrix_routing_decisions_total` | Total routing decisions by algorithm |
| `aibrix_prefix_cache_hits_total` | Prefix cache hit count |
| `aibrix_prefix_cache_misses_total` | Prefix cache miss count |
| `aibrix_routing_duration_seconds` | Time to make routing decision |
| `aibrix_pod_load_gauge` | Current load per pod |

### PodAutoscaler Metrics

| Metric | Description |
|--------|-------------|
| `aibrix_autoscaler_desired_replicas` | Desired replica count |
| `aibrix_autoscaler_current_replicas` | Current replica count |
| `aibrix_autoscaler_metric_value` | Current target metric value |
| `aibrix_autoscaler_scale_events_total` | Total scaling events |

---

## Configuration Parameters

### Environment Variables

#### Gateway Plugins

| Variable | Default | Description |
|----------|---------|-------------|
| `AIBRIX_ROUTING_ALGORITHM` | `prefix-aware` | Routing algorithm (prefix-aware, least-request, vtc-basic, etc.) |
| `AIBRIX_PREFIX_CACHE_TOKENIZER_TYPE` | `character` | Tokenizer type (character, tiktoken) |
| `AIBRIX_PREFIX_CACHE_BLOCK_SIZE` | `128` | Tokens per cache block |
| `AIBRIX_PREFIX_CACHE_BLOCK_NUMBER` | `200000` | Max prefix cache blocks |
| `AIBRIX_PREFIX_CACHE_POD_RUNNING_REQUEST_IMBALANCE_ABS_COUNT` | `16` | Load imbalance threshold |
| `AIBRIX_PREFIX_CACHE_STANDARD_DEVIATION_FACTOR` | `2` | Std dev factor for load balancing |
| `AIBRIX_PREFILL_REQUEST_TIMEOUT` | `60s` | Prefill request timeout (PD mode) |
| `LOG_LEVEL` | `info` | Log level (debug, info, warn, error) |

#### AI Runtime

| Variable | Default | Description |
|----------|---------|-------------|
| `AIBRIX_MODEL_PATH` | - | Local model path |
| `AIBRIX_MODEL_SOURCE` | - | Model source (huggingface://, s3://, tos://) |
| `AIBRIX_METRICS_PORT` | `9090` | Metrics export port |
| `AIBRIX_DOWNLOAD_TIMEOUT` | `3600` | Model download timeout (seconds) |

### PodAutoscaler Annotations

| Annotation | Default | Description |
|------------|---------|-------------|
| `autoscaling.aibrix.ai/max-scale-up-rate` | `unlimited` | Max replicas to add at once |
| `autoscaling.aibrix.ai/max-scale-down-rate` | `unlimited` | Max replicas to remove at once |
| `kpa.autoscaling.aibrix.ai/stable-window` | `60s` | Stable window for KPA |
| `kpa.autoscaling.aibrix.ai/scale-down-delay` | `60s` | Delay before scaling down |
| `autoscaling.aibrix.ai/disabled` | - | Set to "true" to disable |

### vLLM Arguments

Common vLLM arguments in pod spec:

```bash
vllm serve \
  --model /models/Qwen3-Omni \
  --served-model-name qwen3-omni \
  --port 8000 \
  --max-model-len 4096 \           # Max sequence length
  --gpu-memory-utilization 0.9 \    # GPU memory % for model
  --max-num-batched-tokens 8192 \   # Max batch size in tokens
  --max-num-seqs 256 \              # Max concurrent sequences
  --enable-prefix-caching \          # Enable prefix caching
  --trust-remote-code                # Allow custom model code
```

---

## Troubleshooting Checklist

### Before Deploying

- [ ] Model exists and is accessible (HuggingFace, S3, local)
- [ ] Sufficient GPU resources available in cluster
- [ ] Image registry is accessible
- [ ] Storage volumes configured correctly
- [ ] Network policies allow pod-to-pod communication
- [ ] Envoy Gateway installed and ready

### After Deployment

- [ ] All pods in Running state
  ```bash
  kubectl get pods -n default -l model.aibrix.ai/name=qwen3-omni
  ```

- [ ] vLLM health check passes
  ```bash
  kubectl exec qwen3-omni-inference-0 -n default -- curl -f http://localhost:8000/health
  ```

- [ ] Metrics endpoint accessible
  ```bash
  kubectl exec qwen3-omni-inference-0 -n default -- curl http://localhost:8000/metrics
  ```

- [ ] Gateway Plugins discovers pods
  ```bash
  kubectl logs -n aibrix-system deployment/aibrix-gateway-plugins | grep "qwen3-omni"
  ```

- [ ] Can send test request
  ```bash
  kubectl port-forward qwen3-omni-inference-0 8000:8000
  curl -X POST http://localhost:8000/v1/completions \
    -H "Content-Type: application/json" \
    -d '{"model":"qwen3-omni","prompt":"test","max_tokens":5}'
  ```

### Autoscaling Health

- [ ] PodAutoscaler exists and active
  ```bash
  kubectl get pa -n default
  ```

- [ ] Target metric is being collected
  ```bash
  kubectl get pa qwen3-omni-autoscaler -o jsonpath='{.status.currentMetricValue}'
  ```

- [ ] Replicas within min/max bounds
  ```bash
  kubectl get pa qwen3-omni-autoscaler -o jsonpath='{.spec.minReplicas}-{.spec.maxReplicas}'
  ```

### Performance Health

- [ ] GPU utilization healthy (60-90%)
  ```bash
  kubectl exec qwen3-omni-inference-0 -c vllm -- nvidia-smi --query-gpu=utilization.gpu --format=csv,noheader
  ```

- [ ] No queued requests backing up
  ```bash
  kubectl exec qwen3-omni-inference-0 -- curl -s http://localhost:8000/metrics | grep vllm_waiting_requests
  ```

- [ ] Prefix cache hit rate acceptable (>40% for similar queries)
  ```bash
  kubectl logs -n aibrix-system deployment/aibrix-gateway-plugins | grep "cache_hit_ratio"
  ```

- [ ] Response latency acceptable
  ```bash
  # Check p95 latency from vLLM metrics
  kubectl exec qwen3-omni-inference-0 -- curl -s http://localhost:8000/metrics | grep vllm_request_duration_seconds
  ```

---

## Useful Aliases

Add to your `.bashrc` or `.zshrc`:

```bash
# AIBrix aliases
alias k='kubectl'
alias kgss='kubectl get stormservices -A'
alias kgpa='kubectl get podautoscalers -A'
alias kgma='kubectl get modeladapters -A'
alias klogs-controller='kubectl logs -n aibrix-system deployment/aibrix-controller-manager -f'
alias klogs-gateway='kubectl logs -n aibrix-system deployment/aibrix-gateway-plugins -f'
alias kgpods-model='kubectl get pods -l model.aibrix.ai/name'

# Quick functions
kexec-vllm() {
    kubectl exec -it "$1" -c vllm -- bash
}

kexec-runtime() {
    kubectl exec -it "$1" -c runtime -- bash
}

kmetrics() {
    kubectl port-forward "$1" 8000:8000 &
    sleep 2
    curl http://localhost:8000/metrics
    pkill -f "port-forward $1"
}
```

---

## Quick Deployment Example

```bash
# 1. Install AIBrix
kubectl apply -k config/dependency --server-side
kubectl apply -k config/default

# 2. Wait for components to be ready
kubectl wait --for=condition=Available --timeout=300s \
  deployment/aibrix-controller-manager -n aibrix-system

# 3. Deploy model service
cat <<EOF | kubectl apply -f -
apiVersion: orchestration.aibrix.ai/v1alpha1
kind: StormService
metadata:
  name: qwen3-omni
spec:
  replicas: 3
  template:
    spec:
      roles:
        - name: inference
          replicas: 3
          template:
            metadata:
              labels:
                model.aibrix.ai/name: qwen3-omni
                model.aibrix.ai/port: "8000"
                model.aibrix.ai/engine: vllm
            spec:
              containers:
                - name: vllm
                  image: vllm/vllm-openai:latest
                  args: ["--model", "Qwen/Qwen3-Omni"]
                  resources:
                    limits:
                      nvidia.com/gpu: 1
EOF

# 4. Create autoscaler
cat <<EOF | kubectl apply -f -
apiVersion: autoscaling.aibrix.ai/v1alpha1
kind: PodAutoscaler
metadata:
  name: qwen3-omni-autoscaler
spec:
  scaleTargetRef:
    apiVersion: orchestration.aibrix.ai/v1alpha1
    kind: StormService
    name: qwen3-omni
  minReplicas: 2
  maxReplicas: 10
  targetMetric: "avg_prompt_throughput_toks_per_s"
  targetValue: "50"
EOF

# 5. Wait for pods to be ready
kubectl wait --for=condition=Ready pod -l model.aibrix.ai/name=qwen3-omni --timeout=600s

# 6. Test request
kubectl port-forward -n default svc/qwen3-omni 8000:8000 &
curl -X POST http://localhost:8000/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{
    "model": "qwen3-omni",
    "messages": [{"role": "user", "content": "Hello!"}]
  }'
```

This quick reference should help you navigate and debug AIBrix deployments efficiently!

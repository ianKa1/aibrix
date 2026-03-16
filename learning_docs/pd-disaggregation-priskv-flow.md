# PD Disaggregation: How Decode Pod Gets Data from Prefill Pod via PrisKVConnector

## Two Orthogonal Systems Working Together

Before diving in, it is important to understand that **two separate systems** are involved, configured independently:

| System | Env Var | Controls |
|--------|---------|---------|
| P/D Disaggregation (gateway) | `AIBRIX_KV_CONNECTOR_TYPE=shfs` | How gateway coordinates prefill→decode routing |
| L2 KV Offloading (per-pod) | `AIBRIX_KV_CACHE_OL_L2_CACHE_BACKEND=PRISKV` | Where each vLLM instance stores overflow KV blocks |

PrisKV is a **shared external store** — both prefill and decode pods connect to the same PrisKV server. The gateway tells the decode pod which token sequence to look up; PrisKV is where the actual tensor data lives.

---

## Big Picture

```
                        CONTROL PLANE (Go)
                        ─────────────────
                        StormService → RoleSet → PodSet
                        creates and manages pods

                        DATA PLANE (per-request)
                        ────────────────────────

Client
  │
  │  POST /v1/completions { "prompt": "...", "max_tokens": 200 }
  ▼
┌─────────────────────────────────────────┐
│  Envoy Gateway + pd_disaggregation.go   │  ← Go, pkg/plugins/gateway/algorithms/
│  - selects prefill pod + decode pod     │
│  - orchestrates the two-phase request   │
└────────────────┬───────────────┬────────┘
                 │               │
         Phase 1 │               │ Phase 3
                 ▼               ▼
┌──────────────────┐    ┌──────────────────┐
│  Prefill Pod     │    │  Decode Pod      │
│  ─────────────── │    │  ─────────────── │
│  vLLM (patched)  │    │  vLLM (patched)  │
│  + AIBrix sidecar│    │  + AIBrix sidecar│
│                  │    │                  │
│  processes prompt│    │  generates tokens│
│  builds KV blocks│    │  using KV blocks │
│  evicts to PrisKV│    │  loaded fr PrisKV│
└────────┬─────────┘    └────────▲─────────┘
         │                       │
         │  Phase 2: evict       │  Phase 4: retrieve
         │  KV blocks to L2      │  KV blocks from L2
         ▼                       │
┌─────────────────────────────────────────┐
│              PrisKV Server              │
│  (shared, accessible by all pods)       │
│                                         │
│  key=hash(tokens) → KV tensor bytes     │
│  Transport: RDMA (SGL scatter-gather)   │
└─────────────────────────────────────────┘
```

---

## Phase 1 — Gateway Selects Pods and Sends Prefill Request

**File**: `pkg/plugins/gateway/algorithms/pd_disaggregation.go`

### 1.1 Pod selection

`Route()` line 160 calls `filterPrefillDecodePods()` which reads pod labels from the cache store:

```go
// Route() — line 160
prefillPod, decodePod, err := r.filterPrefillDecodePods(ctx, readyPodList.All())
```

Pods are identified by label `role-name=prefill` / `role-name=decode` set by PodSet controller
at creation time.

### 1.2 Prefill request preparation

`preparePrefillPayload()` line 635 modifies the original request:

```go
// forces prefill-only — no token generation
completionRequest["max_tokens"] = 1            // line 680
completionRequest["max_completion_tokens"] = 1 // line 684
completionRequest["stream"] = false            // line 686

// tells vLLM: "store KV remotely, don't decode here" (SHFS mode)
completionRequest["kv_transfer_params"] = map[string]any{
    "do_remote_decode":  true,   // line 661
    "do_remote_prefill": false,
    "remote_engine_id":  nil,
    "remote_block_ids":  nil,
    "remote_host":       nil,
    "remote_port":       nil,
}
```

### 1.3 HTTP send to prefill pod

`doPrefillRequest()` line 526:

```go
apiURL := fmt.Sprintf("http://%s:%d%s",
    prefillPod.Status.PodIP,                          // line 534 — pod IP
    utils.GetModelPortForPod(routingCtx.RequestID, prefillPod),
    routingCtx.ReqPath)

// synchronous for vLLM — must wait for kv_transfer_params in response
return r.handleSyncPrefill(routingCtx, prefillPod, llmEngine, apiURL, payload,
    fields, r.updateRoutingContextWithKVTransferParams, "KV transfer params")
```

---

## Phase 2 — Prefill Pod Processes Prompt and Evicts KV to PrisKV

This happens inside the patched vLLM on the prefill pod.

**File**: `python/aibrix_kvcache/integration/vllm/patches/vllm_v0.9.1-aibrix-kvcache.patch`
→ adds: `vllm/distributed/kv_transfer/kv_connector/aibrix_offloading_connector.py`

### 2.1 Connector initialization (at pod startup)

The patch injects `AIBrixOffloadingConnector` into vLLM's KV transfer framework. At startup:

```python
# injected into vLLM's cache worker — patch line 5432
from aibrix_kvcache import BaseKVCacheManager, GroupAwareKVCacheManager

if parallel_config.tensor_parallel_size == 1:
    self.cache = BaseKVCacheManager(config=config)   # single-GPU
else:
    self.cache = GroupAwareKVCacheManager(            # multi-GPU tensor parallel
        config=config, process_group=pg)
```

`KVCacheManager` is initialized from env vars:
- `AIBRIX_KV_CACHE_OL_L2_CACHE_BACKEND=PRISKV` → selects PrisKV
- `AIBRIX_KV_CACHE_OL_PRISKV_REMOTE_ADDR=10.0.0.100` → PrisKV server address
- `AIBRIX_KV_CACHE_OL_PRISKV_REMOTE_PORT=6379` → PrisKV port

`L2Cache.__init__()` (`l2/l2_cache.py` line 97) creates the connector:

```python
backend_config = ConnectorConfig(
    backend_name="PRISKV",
    namespace="aibrix",
    partition_id=f"h{head_ids}_l{layer_ids}",   # partitioned by model head/layer
    executor=executor,
    block_spec_signature=...,
    key_builder_signature=...,
)
self._backend = Connector.create(backend_config)  # → PrisKVConnector
```

`Connector.create()` (`connector.py` line 103):

```python
elif backend_name in ["PRISKV", "PRIS"]:
    from .priskv import PrisKVConnector
    return PrisKVConnector.from_envs(conn_id, executor)
```

`PrisKVConnector.from_envs()` (`priskv/priskv.py` line 74):

```python
@classmethod
def from_envs(cls, conn_id, executor, **kwargs):
    config = PrisKVConfig(
        remote_addr=envs.AIBRIX_KV_CACHE_OL_PRISKV_REMOTE_ADDR,  # "10.0.0.100"
        remote_port=envs.AIBRIX_KV_CACHE_OL_PRISKV_REMOTE_PORT,  # 6379
        password=envs.AIBRIX_KV_CACHE_OL_PRISKV_PASSWORD,
    )
    return cls(config, conn_id, executor)
```

`PrisKVConnector.open()` line 112 establishes the RDMA connection:

```python
def open(self) -> Status:
    self.conn = PriskvClient(
        raddr=self.config.remote_addr,  # PrisKV server IP
        rport=self.config.remote_port,
        password=self.config.password,
    )
    return Status.ok()
```

### 2.2 RDMA memory registration (before inference)

Before inference begins, GPU memory slabs are registered with PrisKV for zero-copy RDMA
transfer. `register_slabs()` (`priskv.py` line 135):

```python
def register_slabs(self, slabs: List[torch.Tensor]) -> Status:
    for slab in slabs:
        addr = slab.data_ptr()                        # GPU memory address
        length = slab.numel() * slab.itemsize
        reg_buf = self.conn.reg_memory(addr, length)  # register with RDMA NIC
        desc = PrisKVRegisterDescriptor(reg_buf)
        self._register_cache[addr] = desc             # cache the registration handle
    return Status.ok()
```

This registration allows PrisKV to DMA directly into/out of GPU memory without CPU involvement.

### 2.3 vLLM runs attention, generates KV blocks

vLLM processes the prompt token by token, filling GPU KV cache blocks. The AIBrix patch hooks
into the post-attention step via `reshape_and_offload_multi_layer` (a custom CUDA op).

### 2.4 KV eviction: `put()` to PrisKV

When GPU memory is full OR after prefill completes, the patch calls `cache.put()` — patch
line 5741:

```python
# called inside vLLM's scheduler/cache worker
# put KV caches to offloading service
status = self.cache.put(
    chunk_prefix,          # TokenListView: prior context tokens e.g. [1,2,3]
    chunk_tokens[:length], # TokenListView: new tokens e.g. [4,5,6,7]
    handle                 # KVCacheHandle: GPU memory handle
)
```

`KVCacheManager.put()` → `L2Cache.put()` (`l2_cache.py` line 237):

```python
async def put(self, prefix, query, kv_tensors) -> Status[int]:
    keys = tuple(self._cache_block_keys(prefix, query))  # derive content keys
    # PrisKV supports mput_mget (batch ops)
    if self._backend.feature.mput_mget:
        block_batches = self._backend.get_batches(keys, blocks, self.op_batch)
        return await self._mput_impl(block_batches)
    else:
        return await self._put_impl(block_batches)
```

### 2.5 Key derivation — the critical mechanism

`_cache_block_keys()` (`l2_cache.py` line 632):

```python
def _cache_block_keys(self, prefix, query) -> Iterator[Tuple[key, bytes]]:
    # delegates to KeyBuilder (default: ROLLING_HASH)
    yield from self.key_builder.build(prefix, query)
```

The key is derived **purely from token content** — no pod name, no IP, no timestamp. For token
sequence `[1,2,3,4,5,6,7,8]` with block size 4:
- Block 0: `key = rolling_hash([1,2,3,4])` → `b'\xf3\x2a...'`
- Block 1: `key = rolling_hash([1,2,3,4,5,6,7,8])` → `b'\x8c\x11...'`

This content-addressing is what allows any pod to retrieve data using only the token sequence.

### 2.6 Actual RDMA write to PrisKV

`_mput_impl()` → `PrisKVConnector._mput()` (`priskv.py` line 246):

```python
def _mput(self, keys: Sequence[bytes], mrs: Sequence[MemoryRegion]):
    sgls = []
    cache_keys = []
    for i, mr in enumerate(mrs):
        desc = self._get_register_descriptor(mr)  # get RDMA registration
        sgl = priskv.SGL(
            mr.data_ptr(),   # GPU memory pointer
            mr.length,       # block size in bytes
            desc.reg_buf     # RDMA registration handle
        )
        sgls.append(sgl)
        cache_keys.append(self._key(keys[i]))     # hex(key) + key_suffix

    # single RDMA batch write — GPU → PrisKV server
    status, details = self.conn.mset(cache_keys, sgls)
```

`priskv.SGL` is a Scatter-Gather List — tells the RDMA NIC: "read `length` bytes starting at
GPU address `data_ptr()`, transfer to PrisKV server under key `cache_key`". This is zero-copy:
data moves GPU → network → PrisKV without touching CPU RAM.

### 2.7 Prefill pod returns `kv_transfer_params`

vLLM finishes the 1-token generation, returns HTTP response with block metadata:

```json
{
  "choices": [{"text": " "}],
  "kv_transfer_params": {
    "block_ids": [42, 43, 44, 45],
    "do_remote_decode": true
  }
}
```

---

## Phase 3 — Gateway Patches Request and Routes to Decode Pod

**File**: `pkg/plugins/gateway/algorithms/pd_disaggregation.go`

### 3.1 Extract and patch

`updateRoutingContextWithKVTransferParams()` line 744:

```go
// extract kv_transfer_params from prefill response
kvTransferParams, exists := responseData["kv_transfer_params"]  // line 774

// inject into original request
originalRequest["kv_transfer_params"] = kvTransferParams         // line 781

// add prefill pod IP so decode pod knows the source
kvTransferParamsMap["remote_host"] = prefillPod.Status.PodIP     // line 788

// update routing context — this becomes the body sent to decode pod
routingCtx.ReqBody = updatedReqBody                              // line 797
```

### 3.2 Route to decode pod

Back in `Route()`:

```go
ctx.SetTargetPod(decodePod)    // line 194
return ctx.TargetAddress(), nil // line 195
```

Envoy forwards the patched request body to the decode pod:

```json
POST http://10.0.0.5:8000/v1/completions
{
  "prompt": "...",
  "max_tokens": 200,
  "kv_transfer_params": {
    "block_ids": [42, 43, 44, 45],
    "remote_host": "10.0.0.1",
    "do_remote_decode": true
  }
}
```

---

## Phase 4 — Decode Pod Retrieves KV Blocks from PrisKV

### 4.1 vLLM receives request, triggers `acquire()`

The patch intercepts vLLM's scheduling path before attention runs — patch line 5913:

```python
# for each token chunk
for (chunk_prefix, chunk_tokens, next_tokens, _) \
        in self.cache.cache_chunk_keys(prefix, tokens):

    # prefetch hint — asynchronously warm up PrisKV's read cache
    if next_tokens:
        self.cache.prefetch(chunk_prefix + chunk_tokens, next_tokens)

    # attempt to retrieve KV blocks from L2
    status = self.cache.acquire(chunk_prefix, chunk_tokens)

    if not status.is_ok():
        if not status.is_not_found():
            logger.error("Failed to get from offloading service: %s", status)
        break  # cache miss — vLLM will recompute from this point
```

### 4.2 `KVCacheManager.acquire()` — L1 then L2 lookup

```python
# cache_manager.py — acquire() checks L1 first
def acquire(self, prefix, query) -> Status[Tuple[int, KVCacheHandle]]:
    # 1. Check L1 (GPU memory, per-pod, fast)
    status = self.l1_cache.acquire(prefix, query)
    if status.is_ok():
        return status    # L1 hit — done

    # 2. L1 miss → check L2 (PrisKV, shared, RDMA)
    status = self.l2_cache.get(prefix, query, mrs)
    return status
```

### 4.3 `L2Cache.get()` derives same keys

`l2_cache.py` line 414:

```python
async def get(self, prefix, query, mrs) -> Status[int]:
    # derive keys using same algorithm as prefill pod
    keys = tuple(self._cache_block_keys(prefix, query))
    # keys are identical because token content is identical

    if self._backend.feature.mput_mget:
        block_batches = self._backend.get_batches(keys, mrs, self.op_batch)
        return await self._mget_impl(block_batches)
    else:
        return await self._get_impl(block_batches)
```

### 4.4 RDMA read from PrisKV

`PrisKVConnector._mget()` (`priskv.py` line 213):

```python
def _mget(self, keys: Sequence[bytes], mrs: Sequence[MemoryRegion]):
    sgls = []
    cache_keys = []
    value_lens = []
    for i, mr in enumerate(mrs):
        desc = self._get_register_descriptor(mr)  # get RDMA registration
        sgl = priskv.SGL(
            mr.data_ptr(),   # destination: decode pod's GPU memory
            mr.length,
            desc.reg_buf     # RDMA handle for this GPU memory region
        )
        sgls.append(sgl)
        cache_keys.append(self._key(keys[i]))     # same key as prefill used
        value_lens.append(mr.length)

    # single RDMA batch read — PrisKV server → decode pod GPU
    status, details = self.conn.mget(cache_keys, sgls, value_lens)
```

Data path: PrisKV server → RDMA NIC → decode pod GPU memory. Zero copies, no CPU involvement.

### 4.5 Token validation

After fetch, `_backend_get_impl()` (`l2_cache.py` line 551) verifies the block is correct:

```python
# bypass if using compact layout (AIBRIX_KV_CACHE_OL_TOKEN_VALIDATION_ENABLED=false)
if isinstance(mr, ManagedMemoryRegion) and not MemoryRegion.use_compact_layout():
    prefix_in_mr, query_in_mr = mr.unpack_tokens()
    if self._tokens_match(real_key, prefix_in_mr, query_in_mr):
        return Status.ok()
    else:
        return Status(StatusCodes.NOT_FOUND, "tokens mismatch")
```

### 4.6 vLLM runs decode with restored KV blocks

Once `acquire()` returns `Status.ok()`, vLLM has the KV blocks in GPU memory. It skips
recomputation for those tokens and directly runs the decode loop — generating output tokens
one by one.

---

## Complete Call Chain

```
GATEWAY (Go)                    PREFILL POD (Python/vLLM)        PRISKV SERVER
─────────────────────────────   ──────────────────────────────   ─────────────
Route()
  filterPrefillDecodePods()     [pod startup]
  preparePrefillPayload()         PrisKVConnector.open()
    max_tokens=1                    PriskvClient(addr, port)
    kv_transfer_params={            conn.reg_memory(gpu_slab)
      do_remote_decode:true
    }
  doPrefillRequest()
  executeHTTPRequest()
    POST prefill:8000 ──────►  vLLM processes prompt
                               AIBrixOffloadingConnector
                               cache.put(prefix, tokens, handle)
                                 L2Cache.put()
                                   _cache_block_keys()
                                     key = rolling_hash(tokens)
                                   _mput_impl()
                                     PrisKVConnector._mput()
                                       sgl = SGL(gpu_ptr, len, rdma)
                                       conn.mset(keys, sgls) ────────►  stores KV
                               returns kv_transfer_params={
                                 block_ids:[42,43,44,45]
                               }
  ◄─────────────────────────── HTTP 200 response
  updateRoutingContextWith
    KVTransferParams()
    kvParams["remote_host"] =
      prefillPod.IP
    routingCtx.ReqBody =
      original + kvParams

  ctx.SetTargetPod(decodePod)
  return decode address

[Envoy routes to decode pod]

                                DECODE POD (Python/vLLM)
                                ─────────────────────────
                POST decode:8000 ──────►
                                vLLM receives request
                                AIBrixOffloadingConnector
                                cache.acquire(prefix, tokens)
                                  L1Cache miss
                                  L2Cache.get()
                                    _cache_block_keys()
                                      key = rolling_hash(same tokens)
                                      → identical key to prefill
                                    _mget_impl()
                                      PrisKVConnector._mget()
                                        sgl = SGL(gpu_ptr, len, rdma)
                                        conn.mget(keys, sgls) ──────►  fetches KV
                                                               ◄──────  RDMA transfer
                                  _backend_get_impl()
                                    token validation → ok
                                  KV blocks now in GPU memory
                                vLLM decodes → generates tokens
                ◄─────────────── streams response to client
```

---

## Key Design Decisions

| Decision | Why |
|----------|-----|
| Content-addressed keys (token hashes) | Decode pod derives same key independently — no coordination needed between pods |
| RDMA (SGL scatter-gather) | Zero-copy GPU→network→GPU transfer — avoids CPU bottleneck for large KV blocks |
| `register_slabs()` at startup | Pre-registers GPU memory with RDMA NIC — avoids per-request registration overhead |
| Patch-based vLLM integration | vLLM is an external project — patching is the only way to hook into its internal KV eviction and scheduling paths |
| L1 (GPU) + L2 (PrisKV) hierarchy | L1 serves hot/recent blocks at GPU speed; L2 serves cold/evicted blocks across pods |
| `mget`/`mput` batch ops | Amortizes RDMA connection overhead — one round trip for a whole batch of blocks |
| Async wrapper (`@AsyncBase.async_wrap`) | PrisKV C client is blocking — wrapping in thread executor keeps async event loop unblocked |

---

## Environment Variables Reference

| Variable | Default | Purpose |
|----------|---------|---------|
| `AIBRIX_KV_CONNECTOR_TYPE` | `shfs` | Gateway P/D transfer mode (`shfs` or `nixl`) |
| `AIBRIX_KV_CACHE_OL_L2_CACHE_BACKEND` | `""` | L2 backend selection (`PRISKV`, `SHFS`, `ROCKSDB`, etc.) |
| `AIBRIX_KV_CACHE_OL_PRISKV_REMOTE_ADDR` | `127.0.0.1` | PrisKV server IP |
| `AIBRIX_KV_CACHE_OL_PRISKV_REMOTE_PORT` | `6379` | PrisKV server port |
| `AIBRIX_KV_CACHE_OL_PRISKV_USE_MPUT_MGET` | `false` | Enable batch get/put ops |
| `AIBRIX_KV_CACHE_OL_L1_CACHE_ENABLED` | `true` | Enable GPU-side L1 cache |
| `AIBRIX_KV_CACHE_OL_L1_CACHE_CAPACITY_GB` | `10` | L1 cache size in GB |
| `AIBRIX_KV_CACHE_OL_L2_CACHE_KEY_BUILDER` | `ROLLING_HASH` | Key derivation algorithm |
| `AIBRIX_KV_CACHE_OL_TOKEN_VALIDATION_ENABLED` | `false` | Validate token content after fetch |
| `AIBRIX_KV_CACHE_OL_L2_CACHE_INGESTION_TYPE` | `HOT` | When to write to L2 (`HOT` or `EVICTED`) |

---

## File Reference

| File | Role |
|------|------|
| `pkg/plugins/gateway/algorithms/pd_disaggregation.go` | Gateway P/D routing — selects pods, sends prefill, patches decode request |
| `python/aibrix_kvcache/integration/vllm/patches/vllm_v0.9.1-aibrix-kvcache.patch` | Injects `AIBrixOffloadingConnector` into vLLM — hooks `put()` and `acquire()` |
| `python/aibrix_kvcache/aibrix_kvcache/cache_manager.py` | `KVCacheManager` — top-level API, manages L1+L2 |
| `python/aibrix_kvcache/aibrix_kvcache/l2/l2_cache.py` | `L2Cache` — key derivation, batch ops, token validation |
| `python/aibrix_kvcache/aibrix_kvcache/l2/connectors/connector.py` | `Connector` base class + factory (`Connector.create()`) |
| `python/aibrix_kvcache/aibrix_kvcache/l2/connectors/priskv/priskv.py` | `PrisKVConnector` — RDMA `_get`/`_put`/`_mget`/`_mput` via `PriskvClient` |
| `python/aibrix_kvcache/aibrix_kvcache/envs.py` | All `AIBRIX_KV_CACHE_OL_*` environment variable definitions |

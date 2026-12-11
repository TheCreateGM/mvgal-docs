---
tags: [mvgal, api, reference]
aliases: [API Reference, API]
mvgal_version: "0.7.53"
mvgal_verified: 2026-12-12
mvgal_role: reference
mvgal_order: 8
---

# MVGAL Public API Reference

> **Implementation status:** Source metadata is 0.7.53. The source changelog documents through 0.7.53. Treat design/API descriptions as available only where the relevant code path and runtime capability are verified; unsupported kernel submission and VRAM allocation return `-EOPNOTSUPP`.

**Source version:** 0.7.53 | **Header:** `#include <mvgal/mvgal.h>`

---

## Public C Headers

MVGAL currently contains 34 public C headers under `include/mvgal/`. The main header `mvgal.h` includes the core subsystem headers; specialized headers such as `mvgal_media.h`, `mvgal_scan.h`, `mvgal_stencil.h` and `mvgal_mock.h` are included on demand.

| Header | Description |
|--------|-------------|
| `mvgal.h` | Main API — init, shutdown, device query |
| `mvgal_types.h` | Core type definitions, enums, error codes |
| `mvgal_version.h` | Version macros (generated from `.h.in`) |
| `mvgal_uapi.h` | Kernel/userspace UAPI — IOCTL structs + commands |
| `mvgal_gpu.h` | GPU enumeration, properties, topology |
| `mvgal_memory.h` | Memory allocation, flags, placement |
| `mvgal_unified_heap.h` | Unified heap handle, placement and access-pattern hints |
| `mvgal_scheduler.h` | Scheduler strategy, policy control |
| `mvgal_execution.h` | Frame sessions, migration plans |
| `mvgal_power.h` | Power management, DVFS, thermal |
| `mvgal_nvml.h` | NVML queries — NVIDIA temperature, utilization and power by PCI bus id (temperature/utilization filled by `mvgal-info` since v0.7.27) |
| `mvgal_config.h` | Configuration file parsing |
| `mvgal_binary.h` | Binary protocol helpers |
| `mvgal_ccl.h` | Collective communication primitives |
| `mvgal_dispatch.h` | Dispatch and interception helpers |
| `mvgal_shader_compiler.h` | Shader compilation utilities |
| `mvgal_log.h` | Logging subsystem |
| `mvgal_ipc.h` | IPC client/server — Unix domain socket protocol |
| `mvgal_intercept.h` | API intercept layer interface |
| `mvgal_p2p_dma.h` | P2P DMA transfer API |
| `mvgal_pool.h` | Memory pool management |
| `mvgal_fork.h` | GPU fork/clone support |
| `mvgal_ai.h` | AI/ML scheduling hint API |
| `mvgal_coherency.h` | Cache coherency management |
| `mvgal_barrier_translate.h` | Barrier translation (Vulkan ↔ CUDA ↔ OpenCL) |
| `mvgal_cmd_dag.h` | Command DAG analysis |
| `mvgal_shader_backend.h` | Shader backend interface (SPIR-V routing) |
| `mvgal_sycl.h` | SYCL backend support |
| `mvgal_network.h` | Network pooling / RDMA |
| `mvgal_wow64.h` | WoW64 filesystem redirection types |
| `mvgal_mock.h` | Synthetic GPU topology backend for deterministic tests (v0.7.18) |
| `mvgal_scan.h` | Cross-GPU prefix-scan aggregation primitive — three-phase distributed scan (v0.7.50) |
| `mvgal_stencil.h` | Cross-GPU stencil aggregation primitive with halo exchange (v0.7.50) |
| `mvgal_media.h` | Media-engine inventory and VA-API/NVENC placement planning (v0.7.51) |

---

## Core API (`mvgal.h`)

### Initialization

```c
// Initialize MVGAL with default configuration
mvgal_error_t mvgal_init(uint32_t flags);

// Initialize with a custom config file path
mvgal_error_t mvgal_init_with_config(const char *config_path, uint32_t flags);

// Shut down and free all resources
void mvgal_shutdown(void);

// Check initialization state
bool mvgal_is_initialized(void);

// Version information
const char *mvgal_get_version(void);
void        mvgal_get_version_numbers(uint32_t *major, uint32_t *minor, uint32_t *patch);
```

### Context Management

```c
mvgal_error_t mvgal_context_create(mvgal_context_t *context);
void          mvgal_context_destroy(mvgal_context_t context);
mvgal_error_t mvgal_context_set_current(mvgal_context_t context);
```

### Execution Control

```c
mvgal_error_t mvgal_flush(mvgal_context_t context);
mvgal_error_t mvgal_finish(mvgal_context_t context);
mvgal_error_t mvgal_wait_idle(mvgal_context_t context);
mvgal_error_t mvgal_set_enabled(mvgal_context_t context, bool enabled);
bool          mvgal_is_enabled(mvgal_context_t context);
```

### Strategy Control

```c
mvgal_error_t                mvgal_set_strategy(mvgal_context_t ctx, mvgal_distribution_strategy_t strategy);
mvgal_distribution_strategy_t mvgal_get_strategy(mvgal_context_t ctx);
```

### Statistics

```c
mvgal_error_t mvgal_get_stats(mvgal_context_t context, mvgal_stats_t *stats);
mvgal_error_t mvgal_reset_stats(mvgal_context_t context);
```

### Custom Splitters

```c
mvgal_error_t mvgal_register_custom_splitter(mvgal_context_t ctx,
                                              const mvgal_workload_splitter_t *splitter);
mvgal_error_t mvgal_unregister_custom_splitter(mvgal_context_t ctx,
                                                const mvgal_workload_splitter_t *splitter);
```

Both take the same descriptor. Removal matches on `analyze`, `split`, `merge` and
`user_data` together, so a descriptor is the same one that was registered only if
all four agree; two splitters sharing the three callbacks but holding different
`user_data` are distinct and can be removed independently.

All three callbacks are required. A descriptor with any of them `NULL` is
rejected with `MVGAL_ERROR_INVALID_ARGUMENT` rather than stored, so a later
strategy dispatch cannot call through a null pointer. Registration does **not**
check for an existing entry: registering one descriptor twice stores it twice and
both calls return `MVGAL_SUCCESS`, while each release consumes one entry, so
releasing an unbalanced number of times ends in `MVGAL_ERROR_NOT_FOUND`.

> [!warning] Registering works; applying does not yet
> Both calls succeed and the scheduler validates and retains the descriptor, but
> selecting the `custom` strategy still returns `MVGAL_ERROR_NOT_SUPPORTED`
> from `mvgal_scheduler_apply_strategy()`. No code path reads the registry to
> apply a splitter to a workload, and `merge()` is never called. A task tree
> contract — how `split()` obtains sub-workload handles, who owns them, when
> `merge()` fires, and how a failed child is reported — has not been defined. See
> [[docs/STRATEGIES|Scheduling Strategies]] § Custom Splitters.

### Synchronization Primitives

```c
// Fences
mvgal_error_t mvgal_fence_create(mvgal_context_t ctx, mvgal_fence_t *fence);
void          mvgal_fence_destroy(mvgal_fence_t fence);
mvgal_error_t mvgal_fence_wait(mvgal_fence_t fence, uint64_t timeout_ns);
bool          mvgal_fence_check(mvgal_fence_t fence);
mvgal_error_t mvgal_fence_reset(mvgal_fence_t fence);

// Timeline semaphores
mvgal_error_t mvgal_semaphore_create(mvgal_context_t ctx, mvgal_semaphore_t *sem);
void          mvgal_semaphore_destroy(mvgal_semaphore_t sem);
mvgal_error_t mvgal_semaphore_signal(mvgal_semaphore_t sem, uint64_t value);
mvgal_error_t mvgal_semaphore_wait(mvgal_semaphore_t sem, uint64_t value, uint64_t timeout_ns);
uint64_t      mvgal_semaphore_get_value(mvgal_semaphore_t sem);
```

---

## GPU Management API (`mvgal_gpu.h`)

### Enumeration

```c
int32_t       mvgal_gpu_get_count(void);
mvgal_error_t mvgal_gpu_enumerate(mvgal_gpu_descriptor_t *descriptors, uint32_t *count);
mvgal_error_t mvgal_gpu_get_descriptor(int32_t index, mvgal_gpu_descriptor_t *desc);
```

### Discovery

```c
mvgal_gpu_t mvgal_gpu_find_by_pci(uint16_t vendor_id, uint16_t device_id);
mvgal_gpu_t mvgal_gpu_find_by_node(const char *drm_node);
mvgal_gpu_t mvgal_gpu_find_by_vendor(mvgal_vendor_t vendor);
mvgal_gpu_t mvgal_gpu_select_best(const mvgal_gpu_selection_criteria_t *criteria);
mvgal_gpu_t mvgal_gpu_get_primary(void);
```

### Control

```c
mvgal_error_t mvgal_gpu_enable(int32_t index, bool enabled);
bool          mvgal_gpu_is_enabled(int32_t index);
mvgal_error_t mvgal_gpu_enable_all(void);
mvgal_error_t mvgal_gpu_disable_all(void);
```

### Capabilities

```c
bool          mvgal_gpu_has_feature(mvgal_gpu_t gpu, mvgal_feature_flags_t feature);
bool          mvgal_gpu_has_api(mvgal_gpu_t gpu, mvgal_api_type_t api);
mvgal_error_t mvgal_gpu_get_memory_stats(mvgal_gpu_t gpu, uint64_t *total, uint64_t *free);
float         mvgal_gpu_get_utilization(mvgal_gpu_t gpu);
float         mvgal_gpu_get_temperature(mvgal_gpu_t gpu);
```

### Health Monitoring

```c
mvgal_error_t          mvgal_gpu_get_health_status(mvgal_gpu_t gpu, mvgal_gpu_health_status_t *status);
mvgal_gpu_health_level_t mvgal_gpu_get_health_level(mvgal_gpu_t gpu);
bool                   mvgal_gpu_all_healthy(void);
mvgal_error_t          mvgal_gpu_get_health_thresholds(mvgal_gpu_health_thresholds_t *thresholds);
mvgal_error_t          mvgal_gpu_set_health_thresholds(const mvgal_gpu_health_thresholds_t *thresholds);
mvgal_error_t          mvgal_gpu_register_health_callback(mvgal_gpu_health_callback_t cb, void *user_data);
void                   mvgal_gpu_unregister_health_callback(mvgal_gpu_health_callback_t cb);
mvgal_error_t          mvgal_gpu_enable_health_monitoring(bool enable);
```

**Default health thresholds:**

| Metric | Warning | Critical |
|--------|---------|----------|
| Temperature | 80 °C | 95 °C |
| Utilization | 80 % | 95 % |
| Memory usage | 85 % | 95 % |

### Logical Device

```c
mvgal_error_t mvgal_device_create(const mvgal_gpu_t *gpus, uint32_t count,
                                   mvgal_logical_device_t *device);
void          mvgal_device_destroy(mvgal_logical_device_t device);
mvgal_error_t mvgal_device_get_descriptor(mvgal_logical_device_t device,
                                           mvgal_logical_device_descriptor_t *desc);
```

---

## Memory Management API (`mvgal_memory.h`)

### Allocation

```c
mvgal_error_t mvgal_memory_allocate(mvgal_context_t ctx,
                                     const mvgal_memory_alloc_info_t *info,
                                     mvgal_buffer_t *buffer);
mvgal_error_t mvgal_memory_allocate_simple(mvgal_context_t ctx, size_t size,
                                            mvgal_memory_flags_t flags,
                                            mvgal_buffer_t *buffer);
void          mvgal_memory_free(mvgal_buffer_t buffer);
mvgal_error_t mvgal_memory_get_descriptor(mvgal_buffer_t buffer,
                                           mvgal_memory_descriptor_t *desc);
```

### CPU Access

```c
mvgal_error_t mvgal_memory_map(mvgal_buffer_t buffer, void **ptr);
void          mvgal_memory_unmap(mvgal_buffer_t buffer);
bool          mvgal_memory_is_mapped(mvgal_buffer_t buffer);
void         *mvgal_memory_get_pointer(mvgal_buffer_t buffer);
mvgal_error_t mvgal_memory_write(mvgal_buffer_t buffer, uint64_t offset,
                                  const void *data, size_t size);
mvgal_error_t mvgal_memory_read(mvgal_buffer_t buffer, uint64_t offset,
                                 void *data, size_t size);
```

### GPU Transfers

```c
mvgal_error_t mvgal_memory_copy(mvgal_context_t ctx,
                                 const mvgal_memory_copy_region_t *region);
mvgal_error_t mvgal_memory_copy_gpu(mvgal_context_t ctx,
                                     mvgal_buffer_t src, uint32_t src_gpu,
                                     mvgal_buffer_t dst, uint32_t dst_gpu,
                                     size_t size);
```

### DMA-BUF

```c
mvgal_error_t mvgal_memory_export_dmabuf(mvgal_buffer_t buffer, int *fd);
mvgal_error_t mvgal_memory_import_dmabuf(mvgal_context_t ctx, int fd,
                                          size_t size, mvgal_buffer_t *buffer);
```

### Synchronization

```c
mvgal_error_t mvgal_memory_flush(mvgal_buffer_t buffer);
mvgal_error_t mvgal_memory_invalidate(mvgal_buffer_t buffer);
mvgal_error_t mvgal_memory_sync(mvgal_buffer_t buffer, uint32_t gpu_mask);
```

### Advanced

```c
mvgal_error_t mvgal_memory_replicate(mvgal_buffer_t buffer, uint32_t gpu_mask);
uint64_t      mvgal_memory_get_gpu_address(mvgal_buffer_t buffer, uint32_t gpu_index);
bool          mvgal_memory_is_accessible(mvgal_buffer_t buffer, uint32_t gpu_index);
mvgal_error_t mvgal_memory_create_shared(mvgal_context_t ctx, size_t size,
                                          uint32_t gpu_mask, mvgal_buffer_t *buffer);
mvgal_error_t mvgal_memory_get_stats(mvgal_context_t ctx, mvgal_memory_stats_t *stats);
```

---

## Power Management API (`mvgal_power.h`)

The header declares the full surface; as of v0.7.49 the previously stubbed
entries are implemented. The power-monitor and curve/PSU functions live in
`src/userspace/power/power_manager.c` (the duplicate `power_curve.c` was
removed in v0.7.49):

```c
mvgal_error_t mvgal_power_get_state(mvgal_gpu_index_t gpu, mvgal_power_state_t *state);
mvgal_error_t mvgal_power_get_temperature(mvgal_gpu_index_t gpu, int32_t *temperature_c);
mvgal_error_t mvgal_power_get_metrics(mvgal_gpu_index_t gpu, mvgal_power_metrics_t *metrics);

/* Power monitor (mvgal_pm_*) */
mvgal_error_t mvgal_pm_set_gpu_state(uint32_t gpu_index, mvgal_power_state_t state);
mvgal_error_t mvgal_pm_get_gpu_state(uint32_t gpu_index, mvgal_power_state_t *state);
const char   *mvgal_pm_state_to_string(mvgal_power_state_t state);

/* Power curves and PSU (implemented since v0.7.49) */
mvgal_error_t mvgal_power_curve_update(uint32_t gpu_index, ...);
mvgal_error_t mvgal_power_curve_get_info(uint32_t gpu_index,
                                          mvgal_power_curve_state_t *info_out);
float         mvgal_power_curve_optimize_psu(float total_psu_watts, ...);
mvgal_error_t mvgal_power_curve_apply_psu_optimization(uint32_t gpu_count, ...);
mvgal_error_t mvgal_power_curve_set_gaming_profile(uint32_t gpu_index, ...);
mvgal_error_t mvgal_power_curve_set_rendering_profile(uint32_t gpu_index, ...);
mvgal_error_t mvgal_psu_get_status(mvgal_psu_status_t *status);
mvgal_error_t mvgal_power_curve_set_profile(uint32_t gpu_index,
                                             mvgal_power_profile_t profile);
```

`mvgal_power_curve_set_profile()` and `mvgal_psu_get_status()` were declared
but unimplemented until v0.7.49 (`test_power_api`, 42 assertions covers the
curve/PSU surface). PSU capacity and margin bounds are validated.

---

## P2P DMA API (`mvgal_p2p_dma.h`)

```c
mvgal_error_t mvgal_p2p_transfer(mvgal_p2p_context_t ctx, const mvgal_p2p_transfer_info_t *info);
mvgal_error_t mvgal_p2p_get_caps(mvgal_gpu_index_t src, mvgal_gpu_index_t dst, mvgal_p2p_caps_t *caps);
```

---

## Media Placement API (`mvgal_media.h`)

Added in v0.7.51. This is a discovery/planning surface, not a media driver:
it probes VA-API profiles/entrypoints per DRM render node and sysfs display
topology, then chooses which GPU should run a decode/encode job. It does not
create a unified VA-API device, move VA surfaces between vendors, route NVENC
through VA-API, or split one stream across GPUs.

```c
mvgal_media_source_t  /* NONE, HARDWARE, OPERATOR, COMPUTED */
mvgal_media_codec_t   /* H264, HEVC, AV1, VP9, MPEG2 */
mvgal_media_job_t     /* DECODE, ENCODE */
mvgal_media_mode_t    /* BEST, LOWEST_POWER, SPLIT */

const char *mvgal_media_codec_name(mvgal_media_codec_t codec);
bool        mvgal_media_codec_parse(const char *name, mvgal_media_codec_t *out);
bool        mvgal_media_codec_from_va_profile(int va_profile, mvgal_media_codec_t *out);
bool        mvgal_media_codec_from_v4l2_name(const char *name,
                                             mvgal_media_job_t *kind,
                                             mvgal_media_codec_t *codec);

bool mvgal_media_plan(const mvgal_media_inventory_t *inv,
                      const mvgal_media_request_t *req,
                      mvgal_media_plan_t *plan);
bool mvgal_media_plan_split(const mvgal_media_inventory_t *inv,
                            const mvgal_media_request_t *req,
                            mvgal_media_plan_t *plan);

int  mvgal_media_apply_operator_caps(mvgal_media_inventory_t *inv, const char *spec);
int  mvgal_media_load_operator_caps(mvgal_media_inventory_t *inv);
int  mvgal_media_apply_split_weights(mvgal_media_inventory_t *inv, const char *spec);
int  mvgal_media_load_split_weights(mvgal_media_inventory_t *inv);
bool mvgal_media_probe_inventory(mvgal_media_inventory_t *inv);
bool mvgal_media_parse_cap_string(const char *s, mvgal_media_codec_t *codec,
                                  mvgal_media_job_t *kind,
                                  uint32_t *width, uint32_t *height);
```

`mvgal_media_plan()` selects by capability first, then applies the caller's
`exclude_mask`, `max_score` ceiling and deterministic lowest-score/index tie
break. `mvgal_media_plan_split()` is only for independent jobs with no
cross-job dependency; `plan->share[]` gives the job counts per selected GPU.
Since v0.7.53 the split honours operator weights (`mvgal_media_gpu_t.split_weight`,
applied by `mvgal_media_apply_split_weights()`/`mvgal_media_load_split_weights()`
from `MVGAL_MEDIA_SPLIT_WEIGHTS`): one job is reserved per selected GPU and the
rest are divided by largest remainder in deterministic score order. Weights are
a relative preference the operator configured, never a throughput prediction —
the split is still not throughput-weighted. `plan->requires_relaunch` tells the
caller that changing GPU needs a new VA-API display. Operator overrides are
grant-only (`gpu<index>=codec:dec|enc[:WxH]` or `*=...`), flip provenance to
`MVGAL_MEDIA_SRC_OPERATOR`, and return `-1` on syntax errors or unknown
selectors. `MVGAL_MEDIA_OPERATOR_CAPS` is the environment loader for the same
spec. `mvgal_media_probe_inventory()` returns false only when the inventory
itself cannot be read; absent VA-API leaves devices without codec capability
and the planner refuses placement.

Since v0.7.53 the same planner is reachable through the daemon without
linking the GPL planner into the MIT daemon: `mvgal media-plan --codec C
--job dec|enc [--mode best|lowest-power|split] [--jobs N] [--exclude LIST]
[--max-score S] [--width W --height H] [--weights SPEC] [--json]` and the
JSON control method `plan_media` (with a `weights` string param) ask
`mvgald`, which executes the installed `mvgal-media` helper as a subprocess
(`runtime/daemon/media_plan.{hpp,cpp}`; helper found via
`MVGAL_MEDIA_HELPER`, beside the daemon binary, dev-build siblings, then
`$PATH`). The native `'MVGL'` protocol carries the query as `MEDIA_PLAN`
(message 80, fixed `IpcMediaPlanRequest` → `IpcMediaPlanResponse`, optional
`IpcMediaPlanWeights` trailer). A helper "no capable GPU" answer is a valid
impossible plan, not a transport error; missing helper is NOT_FOUND, a 10 s
overrun TIMEOUT, malformed output a hard error. See `docs/IPC_PROTOCOL.md`
in the source tree.

---

## Synthetic Topology Backend (`mvgal_mock.h`)

> [!warning] This is a test and verification surface, not a runtime one
> Added in v0.7.18. Every function here shapes what GPU *discovery reports*, so
> that the heterogeneous code paths can be exercised and asserted on one
> machine. It creates no devices, allocates no VRAM and moves no data. With the
> backend inactive, `mvgal_mock_is_active()` returns false and the hardware scan
> is used unmodified.

The backend substitutes itself for the hardware scan inside
`mvgal_gpu_rescan()`, so the scheduler, the memory manager and the P2P cost
model observe synthetic devices **through the normal discovery path** rather
than a parallel test-only one.

```c
/* Configuration */
void          mvgal_mock_config_defaults(mvgal_mock_config_t *config);
mvgal_error_t mvgal_mock_init(const mvgal_mock_config_t *config);
mvgal_error_t mvgal_mock_shutdown(void);
bool          mvgal_mock_is_active(void);
bool          mvgal_mock_appends_to_hardware(void);

/* Index <-> slot mapping. A slot is the synthetic device's own identity and is
 * stable; a GPU index is its position in the discovery list and shifts when
 * devices are appended or removed. Most per-device calls take a slot. */
bool          mvgal_mock_slot_for_index(uint32_t gpu_index, uint32_t *slot_out);
bool          mvgal_mock_index_for_slot(uint32_t slot, uint32_t *gpu_index_out);
uint32_t      mvgal_mock_device_count(void);

/* Per-device control */
mvgal_error_t mvgal_mock_set_load(uint32_t slot, uint32_t percent);
mvgal_error_t mvgal_mock_allocate_vram(uint32_t slot, uint64_t bytes); /* 0 releases */
mvgal_error_t mvgal_mock_kill_device(uint32_t slot);
mvgal_error_t mvgal_mock_resurrect_device(uint32_t slot);
bool          mvgal_mock_device_failed(uint32_t slot);

/* Topology and time */
mvgal_error_t mvgal_mock_set_link_bandwidth(uint32_t slot_a, uint32_t slot_b, uint32_t mbps);
uint32_t      mvgal_mock_link_bandwidth_mbps(uint32_t gpu_index_a, uint32_t gpu_index_b);
bool          mvgal_mock_same_root_complex(uint32_t gpu_index_a, uint32_t gpu_index_b);
mvgal_error_t mvgal_mock_advance(uint32_t milliseconds);

/* Telemetry readout */
uint64_t  mvgal_mock_vram_used(uint32_t slot);
float     mvgal_mock_temperature(uint32_t slot);
float     mvgal_mock_power_watts(uint32_t slot);
```

### Topology presets

```c
typedef enum {
    MVGAL_MOCK_TOPOLOGY_NONE            = 0, /* no synthetic devices; hardware discovery unchanged */
    MVGAL_MOCK_TOPOLOGY_SINGLE          = 1, /* one discrete NVIDIA: the "optimise one GPU" case */
    MVGAL_MOCK_TOPOLOGY_HETERO_DUAL     = 2, /* AMD + NVIDIA, one root complex: dual-vendor P2P */
    MVGAL_MOCK_TOPOLOGY_HETERO_TRI      = 3, /* + Intel iGPU, two root complexes: P2P and host staging */
    MVGAL_MOCK_TOPOLOGY_HETERO_QUAD     = 4, /* + Moore Threads, three root complexes */
    MVGAL_MOCK_TOPOLOGY_AMD_DUAL        = 5, /* two identical AMD cards, native P2P (CrossFire-style) */
    MVGAL_MOCK_TOPOLOGY_INTEGRATED_ONLY = 6, /* one integrated Intel GPU: no VRAM, shared memory */
} mvgal_mock_topology_t;
```

### Configuration

```c
typedef struct {
    mvgal_mock_topology_t preset;              /* defaults to SINGLE */
    bool                  append_to_hardware; /* default false: replace the hardware scan */
    uint32_t              initial_load_percent; /* default 0 (idle) */
    bool                  start_hot;           /* start at TDP, not ambient */
} mvgal_mock_config_t;
```

`append_to_hardware` is off by default on purpose: a test asking for a
synthetic topology wants a deterministic device population regardless of the
machine it runs on.

### Constants

| Macro | Value | Meaning |
|-------|-------|---------|
| `MVGAL_MOCK_MAX_DEVICES` | `8` | Synthetic device ceiling |
| `MVGAL_MOCK_AMBIENT_C` | `35.0f` | Idle temperature floor, degrees C |
| `MVGAL_MOCK_TDP_C` | `85.0f` | Thermal design power, degrees C; throttling begins above this |
| `MVGAL_MOCK_SYSTEM_RAM_BYTES` | 32 GiB | Reported VRAM for synthetic **integrated** devices |

### Modelled physics, not canned values

The backend models behaviour rather than returning fixed answers, so tests can
assert on *transitions*:

- **Thermal inertia.** Temperature approaches an asymptote between
  `MVGAL_MOCK_AMBIENT_C` and a TDP-scaled peak, with a time constant of roughly
  15 s. `mvgal_mock_advance()` integrates elapsed time, then refreshes telemetry.
- **Throttling.** Above `MVGAL_MOCK_TDP_C` minus 5 C, reported utilisation
  falls as temperature climbs, capped at a 60 % reduction.
- **VRAM occupancy.** Devices report a 256 MiB baseline before any test
  allocation, so `mvgal_mock_vram_used()` returns baseline + allocation, not the
  allocation alone.
- **Peer bandwidth.** Derived from the pair's negotiated PCIe generation and
  lane count. Two Gen4 x16 peers model about 15.7 GB/s; a pair with no P2P path,
  or on different root complexes, reports 0.

> [!note] Synthetic integrated GPUs report a fixed RAM figure
> Real integrated GPUs have their zero `vram_total` filled in from `sysinfo()`
> by `finalize_gpu_descriptor()`. Synthetic ones use
> `MVGAL_MOCK_SYSTEM_RAM_BYTES` instead, so a simulated topology does not
> silently report the build host's memory and therefore differ between machines.
> The real-hardware path is deliberately unchanged.

---

## Scheduler API (`mvgal_scheduler.h`)

### Workload Submission

```c
mvgal_error_t mvgal_workload_submit(mvgal_context_t ctx,
                                     const mvgal_workload_submit_info_t *info,
                                     mvgal_workload_t *workload);
mvgal_error_t mvgal_workload_submit_with_callback(mvgal_context_t ctx,
                                                   const mvgal_workload_submit_info_t *info,
                                                   mvgal_workload_callback_t callback,
                                                   void *user_data,
                                                   mvgal_workload_t *workload);
```

### Workload Control

```c
mvgal_error_t mvgal_workload_wait(mvgal_workload_t workload, uint64_t timeout_ns);
bool          mvgal_workload_is_completed(mvgal_workload_t workload);
mvgal_error_t mvgal_workload_get_result(mvgal_workload_t workload);
mvgal_error_t mvgal_workload_get_descriptor(mvgal_workload_t workload,
                                             mvgal_workload_descriptor_t *desc);
mvgal_error_t mvgal_workload_cancel(mvgal_workload_t workload);
void          mvgal_workload_destroy(mvgal_workload_t workload);
mvgal_error_t mvgal_workload_set_priority(mvgal_workload_t workload, uint32_t priority);
mvgal_error_t mvgal_workload_assign_gpus(mvgal_workload_t workload, uint32_t gpu_mask);
```

### Scheduler Configuration

```c
mvgal_error_t mvgal_scheduler_configure(const mvgal_scheduler_config_t *config);
mvgal_error_t mvgal_scheduler_get_config(mvgal_scheduler_config_t *config);
mvgal_error_t mvgal_scheduler_get_stats(mvgal_scheduler_stats_t *stats);
mvgal_error_t mvgal_scheduler_reset_stats(void);
mvgal_error_t mvgal_scheduler_set_strategy(mvgal_distribution_strategy_t strategy);
mvgal_distribution_strategy_t mvgal_scheduler_get_strategy(void);
mvgal_error_t mvgal_scheduler_set_gpu_priority(uint32_t gpu_index, int32_t priority);
int32_t       mvgal_scheduler_get_gpu_priority(uint32_t gpu_index);
mvgal_error_t mvgal_scheduler_pause(void);
mvgal_error_t mvgal_scheduler_resume(void);
bool          mvgal_scheduler_is_paused(void);
```

### Distribution Functions

```c
mvgal_error_t mvgal_distribute_afr(mvgal_workload_t workload, uint32_t frame_number,
                                    uint32_t *gpu_index);
mvgal_error_t mvgal_distribute_sfr(mvgal_workload_t workload, float split_ratio,
                                    bool horizontal, uint32_t *gpu_indices);
mvgal_error_t mvgal_distribute_task(mvgal_workload_t workload, uint32_t *gpu_index);
```

---

## Execution Engine API (`mvgal_execution.h`)

```c
// Begin a new frame session
mvgal_error_t mvgal_execution_begin_frame(const mvgal_execution_frame_begin_info_t *info,
                                           uint64_t *frame_id);

// Plan and submit a workload within a frame
mvgal_error_t mvgal_execution_submit(const mvgal_execution_submit_info_t *info,
                                      mvgal_execution_plan_t *plan);

// Present a completed frame
mvgal_error_t mvgal_execution_present(uint64_t frame_id);

// Get frame statistics
mvgal_error_t mvgal_execution_get_frame_stats(uint64_t frame_id,
                                               mvgal_execution_frame_stats_t *stats);

// Plan a cross-GPU memory migration
mvgal_error_t mvgal_execution_migrate_memory(const mvgal_execution_migration_info_t *info,
                                              mvgal_execution_migration_result_t *result);

// Generate a Steam/Proton scheduling profile
mvgal_error_t mvgal_execution_get_steam_profile(const mvgal_steam_profile_request_t *request,
                                                  mvgal_steam_profile_t *profile);
```

---

## Aggregation Primitives (`mvgal_scan.h`, `mvgal_stencil.h`)

Added in v0.7.50. Both modules are self-contained (C standard library only),
so they unit-test on machines with no GPU and are reused by the daemon, the
execution layer and device backends. `mvgal_scan_local_ref` /
`mvgal_stencil_step_ref` are the CPU oracles; device backends supply their own
local-step callbacks.

### Prefix scan (`mvgal_scan.h`)

The third data-parallel primitive after map and reduce: every output element
depends on all inputs before it. The distributed algorithm is three phases —
per-chunk local scan, a host-side exclusive prefix of the chunk totals, then an
offset added to each chunk's local scan.

```c
typedef struct {
    uint64_t offset; /* global index of the chunk's first element */
    uint64_t count;  /* elements in the chunk (may be 0) */
    uint32_t gpu;    /* assigned GPU index (informational) */
} mvgal_scan_chunk_t;

typedef void (*mvgal_scan_local_fn)(const float *in, float *out,
                                    uint64_t count, bool inclusive,
                                    double *total, void *ctx);

mvgal_scan_status_t mvgal_scan_local_ref(...);          /* reference/oracle */
mvgal_scan_status_t mvgal_scan_chunk_offsets(const double *totals,
                                             size_t nchunks, double *base);
mvgal_scan_status_t mvgal_scan_execute(const mvgal_scan_chunk_t *chunks,
                                       size_t nchunks, const float *in,
                                       float *out, uint64_t n, bool inclusive,
                                       mvgal_scan_local_fn local_fn, void *ctx);
mvgal_scan_status_t mvgal_scan_execute_partitioned(uint32_t nchunks,
                                                   const float *in, float *out,
                                                   uint64_t n, bool inclusive,
                                                   mvgal_scan_local_fn local_fn,
                                                   void *ctx,
                                                   mvgal_scan_chunk_t **chunks_out);
```

Chunks must tile `[0, n)` contiguously and in order; a partition that does not
is rejected with `MVGAL_SCAN_ERR_RANGE`. `local_fn == NULL` selects the
reference CPU scan.

### Stencil (`mvgal_stencil.h`)

The fourth primitive, and the first with a neighbourhood dependency: each
output element reads a window of inputs around it, so a chunk cut needs halo
(r) values from each neighbour per iteration. Radius up to
`MVGAL_STENCIL_MAX_RADIUS` (8); boundary modes `MVGAL_STENCIL_BOUNDARY_ZERO`,
`_CLAMP`, `_WRAP`.

```c
typedef struct {
    uint64_t offset;
    uint64_t count;
    uint32_t gpu;
} mvgal_stencil_chunk_t;

typedef void (*mvgal_stencil_step_fn)(const float *in, float *out,
                                      uint64_t count,
                                      const float *left_halo,
                                      const float *right_halo,
                                      const float *coeffs, uint32_t radius,
                                      void *ctx);

typedef struct {
    uint64_t iterations;
    uint64_t chunks;
    uint64_t halo_values_exchanged; /* real cross-chunk traffic */
    uint64_t halo_values_resolved;  /* exchange + boundary rule */
    uint64_t elements_computed;
} mvgal_stencil_stats_t;

void mvgal_stencil_step_ref(const float *in, float *out, uint64_t count,
                            const float *left_halo, const float *right_halo,
                            const float *coeffs, uint32_t radius, void *ctx);
mvgal_stencil_status_t mvgal_stencil_halos(uint32_t radius,
                                           mvgal_stencil_boundary_t boundary,
                                           const float *own_first,
                                           const float *own_last,
                                           const float *prev_last,
                                           const float *next_first,
                                           float *left_halo,
                                           float *right_halo);
mvgal_stencil_status_t mvgal_stencil_execute(
    const mvgal_stencil_chunk_t *chunks, size_t nchunks, const float *in,
    float *out, uint64_t n, const float *coeffs, uint32_t radius,
    uint32_t iterations, mvgal_stencil_boundary_t boundary,
    mvgal_stencil_step_fn step_fn, void *ctx,
    mvgal_stencil_stats_t *stats);
mvgal_stencil_status_t mvgal_stencil_execute_partitioned(...);
mvgal_stencil_status_t mvgal_stencil_validate(const mvgal_stencil_chunk_t *chunks,
                                               size_t nchunks, uint64_t n);
float mvgal_stencil_reference_element(const float *in, uint64_t n,
                                      uint64_t index, const float *coeffs,
                                      uint32_t radius,
                                      mvgal_stencil_boundary_t boundary);
mvgal_stencil_status_t mvgal_stencil_reference_run(const float *in, float *out,
                                                   uint64_t n, const float *coeffs,
                                                   uint32_t radius,
                                                   uint32_t iterations,
                                                   mvgal_stencil_boundary_t boundary);
```

`mvgal_stencil_halos()` is the single place that encodes the boundary policy —
the CPU orchestrator and the daemon's GPU path share it, so both apply
identical rules. `stats->halo_values_exchanged` measures the real cross-GPU
traffic of a run instead of assuming it. On the daemon side the same contract
is reachable as `WorkloadOp::AUTO_STENCIL_1D` (mapped per API to
`OPENCL_STENCIL_KERNEL`, `VULKAN_STENCIL_COMPUTE` or `CUDA_STENCIL_KERNEL`)
via `mvgal-exec --op stencil`.

---

## IPC API (`mvgal_ipc.h`)

```c
// Server
mvgal_error_t mvgal_ipc_server_init(const char *socket_path);
void          mvgal_ipc_server_cleanup(void);
mvgal_error_t mvgal_ipc_server_start(void);
void          mvgal_ipc_server_stop(void);

// Client
mvgal_error_t mvgal_ipc_client_connect(const char *socket_path, int *fd_out);
void          mvgal_ipc_client_disconnect(int fd);
mvgal_error_t mvgal_ipc_send(int fd, mvgal_ipc_message_type_t type,
                             const void *payload, size_t payload_size,
                             uint64_t request_id);
mvgal_error_t mvgal_ipc_receive(int fd, mvgal_ipc_message_type_t *type_out,
                                void *payload_buf, size_t payload_buf_size,
                                size_t *payload_size_out,
                                uint64_t *request_id_out);
```

Every client call takes the connected file descriptor as its first argument, and `send`/`receive` both carry a `request_id` so a caller can match responses to requests.

**Wire protocols (v0.7.48).** The runtime daemon (`runtime/daemon/ipc_server.hpp`) accepts two protocols on the same Unix socket; the client picks one with the magic in its first frame and the choice is fixed for the connection:

- **Native binary (`'MVGL'` = `0x4D56474C`)**: a 28-byte header of seven `uint32` fields in network byte order — magic, version, message_type, request_id, payload_size, flags, reserved — followed by a packed C-struct payload. `IPC_VERSION` is **2** (the per-GPU fan-status record grew a field in 0.7.48); an unknown version is refused. Native payloads are byte-exact structs, so clients must match the layout.
- **JSON (`'MVGJ'` = `0x4D56474A`)**: the same frame header with a UTF-8 JSON document as the payload — the supported path for language bindings, with 18 methods (`ping`, `query_devices`, `query_capabilities`, `get_statistics`, `get_power_status`, `get_fan_status`, `get_voltage_offset_status`, `get_parking_status`, `get_scheduling_mode`, `set_scheduling_mode`, `set_gpu_enabled`, `set_gpu_priority`, `submit_workload`, `wait_workload`, `workload_report`, `alloc_memory`, `free_memory`, `plan_media` — added in v0.7.53 for daemon media placement). Implementation: `runtime/daemon/json_api.cpp` over the same daemon objects as the native handlers, plus `json_lite.cpp`, a strict RFC 8259 subset parser written in-tree. Specification: `docs/IPC_PROTOCOL.md` in the source tree.

The `mvgal_ipc.h` client functions in `src/userspace/daemon/ipc.c` speak the native `MVGL` wire protocol so they interoperate with the shipped daemon (an earlier revision spoke a third, unimplemented format — "daemon accepts but never responds"). A legacy `MVGA` (`0x4D564741`) header exists in the same file for the userspace daemon's own server loop, now at version 2.

**Public-header message types** (`mvgal_ipc.h`, used by the userspace client wrappers):

| Type | Value | Description |
|------|-------|-------------|
| `MVGAL_IPC_MSG_PING` | 0 | Keepalive ping |
| `MVGAL_IPC_MSG_PONG` | 1 | Keepalive response |
| `MVGAL_IPC_MSG_GPU_ENUMERATE` | 2 | Request GPU list |
| `MVGAL_IPC_MSG_GPU_LIST` | 3 | GPU list response |
| `MVGAL_IPC_MSG_WORKLOAD_SUBMIT` | 4 | Submit workload |
| `MVGAL_IPC_MSG_WORKLOAD_RESULT` | 5 | Workload result |
| `MVGAL_IPC_MSG_MEMORY_ALLOCATE` | 6 | Allocate memory |
| `MVGAL_IPC_MSG_MEMORY_FREE` | 7 | Free memory |
| `MVGAL_IPC_MSG_CONFIG_GET` | 8 | Get configuration |
| `MVGAL_IPC_MSG_CONFIG_SET` | 9 | Set configuration |
| `MVGAL_IPC_MSG_ERROR` | 10 | Error response |

**Daemon wire message types** (`IpcMessageType` in `ipc_server.hpp`, native protocol) include `HELLO` = 0, `SUBMIT_KERNEL` = 32, `WORKLOAD_REPORT` = 33, `GET_POWER_STATUS` = 53, `GET_FAN_STATUS` = 54, `SET_FAN_CONTROL` = 55, `SET_FAN_SPEED` = 56, `SET_FAN_CURVE` = 57, `GET_VOLTAGE_OFFSET_STATUS` = 58, `SET_VOLTAGE_OFFSET` = 59, `GET_PARKING_STATUS` = 64, `SET_PCI_RUNTIME_PM` = 65, `RESTORE_POWER_LIMITS` = 66 (v0.7.50), `MEDIA_PLAN` = 80 (v0.7.53); see `docs/IPC_PROTOCOL.md` in the source tree for the complete table.

## Collective Communication API (`mvgal_ccl.h`)

As of v0.7.47 the CCL surface is backed by a real transport: the SHM
transport attaches every rank to one POSIX shared-memory segment with
per-pair channels, sequence/ack flow control, timeouts and multi-frame
payloads. Collectives return a transport error rather than simulating
memcpy when no transport exists; DMA-BUF and NVLink transport identifiers
return `MVGAL_CCL_ERR_NOT_SUPPORTED` instead of aliasing SHM.

```c
mvgal_ccl_init(void);
mvgal_ccl_finalize(void);
mvgal_ccl_comm_create(const struct mvgal_ccl_config *config, mvgal_ccl_comm_t *out);
mvgal_ccl_comm_destroy(mvgal_ccl_comm_t comm);
mvgal_ccl_comm_size(mvgal_ccl_comm_t comm, int *size);
mvgal_ccl_comm_rank(mvgal_ccl_comm_t comm, int *rank);

/* Topology helpers (defined in mvgal_ccl_core.c since v0.7.47) */
mvgal_ccl_ring_init(struct mvgal_ccl_ring *ring, int rank, int nranks);
mvgal_ccl_tree_init(struct mvgal_ccl_tree *tree, int rank, int nranks);

/* Blocking collectives — enum mvgal_ccl_datatype /
   mvgal_ccl_reduction_op / mvgal_ccl_algorithm / mvgal_ccl_topology */
mvgal_ccl_allreduce(comm, sendbuf, recvbuf, count, datatype, op);
mvgal_ccl_allgather(comm, sendbuf, recvbuf, sendcount, datatype);
mvgal_ccl_broadcast(comm, buf, count, datatype, root);
mvgal_ccl_reduce_scatter(comm, sendbuf, recvbuf, recvcounts, datatype, op);
mvgal_ccl_barrier(comm);

/* Explicit point-to-point — public as of v0.7.47 */
mvgal_ccl_send(comm, buf, count, datatype, peer_rank, tag);
mvgal_ccl_recv(comm, buf, count, datatype, peer_rank, tag);

/* Non-blocking variants */
mvgal_ccl_allreduce_async(comm, sendbuf, recvbuf, count, datatype, op, &req);
mvgal_ccl_allgather_async(comm, sendbuf, recvbuf, sendcount, datatype, &req);
mvgal_ccl_broadcast_async(comm, buf, count, datatype, root, &req);
mvgal_ccl_barrier_async(comm, &req);
mvgal_ccl_wait(req);
mvgal_ccl_test(req, bool *done);

/* Utilities (implemented since v0.7.47) */
const char *mvgal_ccl_error_string(int err);
size_t      mvgal_ccl_datatype_size(enum mvgal_ccl_datatype dt);
```

> [!note] Messages larger than one transport frame are split transparently
> The SHM backend frames payloads at `MVGAL_CCL_SHM_SLOT_BYTES` (256 KiB
> default) with ordered frames; `mvgal_ccl_send()` returns once every frame
> is published. `mvgal_ccl_send()`/`mvgal_ccl_recv()` were previously
> undeclared; they are public as of v0.7.47. Behaviour is covered by the
> `test_ccl` ctest, including a forked multi-process rank set — but the
> transport is SHM-only, so this is same-host collectives, not cluster
> communication.

---

## IOCTL Interface (`mvgal_uapi.h`)

MVGAL exposes a character device at `/dev/mvgal0`. Magic number: `'M'` (0x4D).

**13 ioctls are declared; 9 are implemented.** The four DMA-BUF and cross-vendor entries are reserved for future work — they are defined in the header but have no `case` in the `kernel/mvgal_core.c` dispatcher, so they fall through to `default: return -EINVAL`.

| IOCTL | Code | Direction | Implemented | Description |
|-------|:----:|:---------:|:-----------:|-------------|
| `MVGAL_IOC_QUERY_VERSION` | `0x00` | Read | ✅ | Query UAPI version |
| `MVGAL_IOC_GET_GPU_COUNT` | `0x01` | Read | ✅ | Get number of GPUs |
| `MVGAL_IOC_GET_GPU_INFO` | `0x02` | Write-Read | ✅ | Get GPU info by index |
| `MVGAL_IOC_ENABLE` | `0x03` | None | ✅ | Enable MVGAL |
| `MVGAL_IOC_DISABLE` | `0x04` | None | ✅ | Disable MVGAL |
| `MVGAL_IOC_GET_STATS` | `0x05` | Read | ✅ | Get driver statistics |
| `MVGAL_IOC_GET_CAPS` | `0x06` | Read | ✅ | Get capabilities |
| `MVGAL_IOC_RESCAN` | `0x07` | None | ✅ | Trigger GPU rescan |
| `MVGAL_IOC_NTSYNC_QUERY` | `0x20` | Read | ✅ | Query NTSYNC support |
| `MVGAL_IOC_EXPORT_DMABUF` | `0x10` | Write-Read | ❌ | Export DMA-BUF (reserved) |
| `MVGAL_IOC_IMPORT_DMABUF` | `0x11` | Write-Read | ❌ | Import DMA-BUF (reserved) |
| `MVGAL_IOC_ALLOC_CROSS_VENDOR` | `0x12` | Write-Read | ❌ | Cross-vendor allocation (reserved) |
| `MVGAL_IOC_FREE_CROSS_VENDOR` | `0x13` | Write | ❌ | Free cross-vendor alloc (reserved) |

`MVGAL_IOC_QUERY_VERSION` reports its feature set through `feature_flags`, which includes `MVGAL_UAPI_FEATURE_FUTURE_DMABUF` and `MVGAL_UAPI_FEATURE_FUTURE_SUBMISSION` — the flags that mark the unimplemented entries above.

### DRM render ioctls

Separately, `kernel/mvgal_core.c` registers a DRM driver with its own table of **10** render ioctls, all `DRM_RENDER_ALLOW`:

`MVGAL_QUERY_DEVICES` · `MVGAL_QUERY_CAPABILITIES` · `MVGAL_SUBMIT_WORKLOAD` · `MVGAL_ALLOC_MEMORY` · `MVGAL_FREE_MEMORY` · `MVGAL_IMPORT_DMABUF` · `MVGAL_EXPORT_DMABUF` · `MVGAL_WAIT_FENCE` · `MVGAL_SIGNAL_FENCE` · `MVGAL_SET_GPU_AFFINITY`

The device registers with `driver_features = DRIVER_RENDER | DRIVER_HAVE_IRQ | DRIVER_GEM` at major/minor `0.2`. Registration is minimal and logical-only — GPU discovery runs in userspace.

---

## D-Bus API

| Property | Value |
|----------|-------|
| Bus name | `org.mvgal.MVGAL` |
| Object path | `/org/mvgal/daemon` |
| Interface | `org.mvgal.MVGAL` |

**Methods (6):**

| Method | In | Out | Description |
|--------|----|-----|-------------|
| `SetSchedulingMode` | `s` | `` | Set the scheduling strategy |
| `GetSchedulingMode` | `` | `s` | Get the scheduling strategy |
| `SetGPUEnabled` | `ub` | `b` | Enable or disable a GPU by index |
| `GetGPUEnabled` | `u` | `b` | Query whether a GPU is enabled |
| `TriggerRescan` | `` | `` | Re-enumerate GPUs |
| `GetStatistics` | `` | `a{sv}` | Get driver statistics |

**Signals (3):** `GPUHotplug` (gpu_index, added) · `TemperatureWarning` (gpu_index, temperature) · `PowerLimitReached` (gpu_index)

There are **no `SD_BUS_PROPERTY` entries** — the vtable contains only the six methods above, so clients should call the getter methods rather than reading properties. `GetStatistics` returns a dictionary (`a{sv}`), not a fixed struct.

> **Security (introduced in v0.7.8):** the D-Bus policy at `/etc/dbus-1/system.d/org.mvgal.MVGAL.conf` restricts `org.mvgal.MVGAL` to root and the `mvgal` group — all other users are denied. An older `data/mvgal-dbus.conf` declaring `com.mvgal.Daemon` was stale and is explicitly removed by the package scriptlet.

---

## Vulkan

MVGAL ships **no Vulkan extensions.** The interception layer and the ICD implement the standard Vulkan API and are selected by the loader, not by a `VK_MVGAL_*` extension.

The layer is a standard global layer: `VK_LAYER_MVGAL`, `api_version 1.4.0`, installed to `/usr/share/vulkan/implicit_layer.d/VK_LAYER_MVGAL.json`, enabled with `MVGAL_VULKAN_ENABLE=1` and disabled with `MVGAL_VULKAN_DISABLE=1`. It intercepts 39 standard entry points including `vkQueueSubmit` and — since v0.7.50 — `vkQueuePresentKHR`, which the layer holds on a refresh-aligned slot when `MVGAL_FRAME_PACING=1` (see [STEAM_INTEGRATION](STEAM_INTEGRATION.md) §4). `vkAcquireNextImageKHR` and `vkWaitForFences` remain unintercepted.

> Earlier revisions of this document listed six `VK_MVGAL_*` extensions. No such symbol exists anywhere in the source tree — it was a documentation error, and the table has been removed rather than corrected.

---

## Logging API (`mvgal_log.h`)

```c
void mvgal_log_init(mvgal_log_level_t level, mvgal_log_callback_t callback, void *user_data);
void mvgal_log_shutdown(void);
void mvgal_log_set_level(mvgal_log_level_t level);
mvgal_log_level_t mvgal_log_get_level(void);
void mvgal_log_register_callback(mvgal_log_callback_t callback, void *user_data);
void mvgal_log_unregister_callback(mvgal_log_callback_t callback);
void mvgal_log_error(const char *fmt, ...);
void mvgal_log_warn(const char *fmt, ...);
void mvgal_log_info(const char *fmt, ...);
void mvgal_log_debug(const char *fmt, ...);
void mvgal_log_trace(const char *fmt, ...);
bool mvgal_log_enabled(mvgal_log_level_t level);
void mvgal_log_enable_file(const char *path);
void mvgal_log_disable_file(void);
void mvgal_log_enable_syslog(const char *ident);
void mvgal_log_disable_syslog(void);
void mvgal_log_enable_colors(bool enable);
void mvgal_log_flush(void);
```

**Log levels:** `MVGAL_LOG_LEVEL_ERROR=0`, `WARN=1`, `INFO=2`, `DEBUG=3`, `TRACE=4`

**Convenience macros:** `MVGAL_LOG_ERROR(fmt, ...)`, `MVGAL_LOG_WARN`, `MVGAL_LOG_INFO`, `MVGAL_LOG_DEBUG`, `MVGAL_LOG_TRACE`

---

## Configuration API (`mvgal_config.h`)

```c
mvgal_error_t mvgal_config_init(void);
void          mvgal_config_shutdown(void);
mvgal_error_t mvgal_config_load(const char *path);
mvgal_error_t mvgal_config_load_string(const char *config_string);
mvgal_error_t mvgal_config_save(const char *path);
mvgal_error_t mvgal_config_get(mvgal_config_t *config);
mvgal_error_t mvgal_config_set(const mvgal_config_t *config);
mvgal_error_t mvgal_config_get_by_name(const char *name, mvgal_config_value_t *value);
mvgal_error_t mvgal_config_set_by_name(const char *name, const mvgal_config_value_t *value);
mvgal_error_t mvgal_config_reset(void);
mvgal_error_t mvgal_config_validate(const mvgal_config_t *config);
const char   *mvgal_config_get_default_path(void);
void          mvgal_config_print(void);
```

---

## Error Codes

| Code | Value | Description |
|------|-------|-------------|
| `MVGAL_SUCCESS` | 0 | Operation succeeded |
| `MVGAL_ERROR_INVALID_ARGUMENT` | 1 | Invalid argument passed |
| `MVGAL_ERROR_OUT_OF_MEMORY` | 2 | Memory allocation failed |
| `MVGAL_ERROR_NOT_FOUND` | 3 | Resource not found |
| `MVGAL_ERROR_TIMEOUT` | 4 | Operation timed out |
| `MVGAL_ERROR_UNSUPPORTED` | 5 | Operation not supported |
| `MVGAL_ERROR_BUSY` | 6 | Resource is busy |
| `MVGAL_ERROR_DEVICE_LOST` | 7 | GPU device lost |
| `MVGAL_ERROR_CONTEXT_LOST` | 8 | Context lost |
| `MVGAL_ERROR_NOT_INITIALIZED` | 9 | MVGAL not initialized |
| `MVGAL_ERROR_ALREADY_INITIALIZED` | 10 | Already initialized |
| `MVGAL_ERROR_INCOMPATIBLE` | 11 | Incompatible GPUs |
| `MVGAL_ERROR_GPU_NOT_FOUND` | 12 | No GPU found |
| `MVGAL_ERROR_NOT_SUPPORTED` | 13 | Feature not supported |
| `MVGAL_ERROR_DRIVER` | 14 | Driver error |
| `MVGAL_ERROR_MEMORY` | 15 | Memory subsystem error |
| `MVGAL_ERROR_INITIALIZATION` | 16 | Initialization failed |
| `MVGAL_ERROR_IPC` | 17 | IPC error |
| `MVGAL_ERROR_NO_GPUS` | 18 | No GPUs available |
| `MVGAL_ERROR_UNKNOWN` | 19 | Unknown error |
| `MVGAL_ERROR_INTERRUPTED` | 20 | Operation interrupted |
| `MVGAL_ERROR_SCHEDULER` | 21 | Scheduler error |
| `MVGAL_ERROR_CANCELLED` | 22 | Operation cancelled |
| `MVGAL_ERROR_QUEUE_FULL` | 23 | Queue or buffer at capacity |

> **Note on 5 vs 13.** `MVGAL_ERROR_UNSUPPORTED` (5) and `MVGAL_ERROR_NOT_SUPPORTED` (13) are distinct codes with near-identical meanings, and both are defined at `include/mvgal/mvgal_types.h:94-117`. This is a genuine quirk of the source, not a transcription error in this table — code that compares against one will not match the other. It is left as-is rather than silently renumbered, because renumbering would break ABI compatibility.

---

## Type Reference

### `mvgal_vendor_t`

```c
MVGAL_VENDOR_UNKNOWN       = 0
MVGAL_VENDOR_AMD           = 0x1002
MVGAL_VENDOR_NVIDIA        = 0x10DE
MVGAL_VENDOR_INTEL         = 0x8086
MVGAL_VENDOR_MOORE_THREADS = 0x1ED5
MVGAL_VENDOR_QUALCOMM      = 0x5143
MVGAL_VENDOR_ARM           = 0x13B5
MVGAL_VENDOR_BROADCOM      = 0x14E4
```

### `mvgal_distribution_strategy_t`

```c
MVGAL_STRATEGY_ROUND_ROBIN     = 0
MVGAL_STRATEGY_AFR             = 1
MVGAL_STRATEGY_SFR             = 2
MVGAL_STRATEGY_AUTO            = 3
MVGAL_STRATEGY_COMPUTE_OFFLOAD = 4
MVGAL_STRATEGY_HYBRID          = 5
MVGAL_STRATEGY_SINGLE_GPU      = 6
MVGAL_STRATEGY_TASK            = 7
MVGAL_STRATEGY_AI_DRIVEN       = 8
MVGAL_STRATEGY_RLD             = 9
MVGAL_STRATEGY_REP             = 10
MVGAL_STRATEGY_PPL             = 11
MVGAL_STRATEGY_CUSTOM          = 100
```

### `mvgal_api_type_t` (API flags)

```c
MVGAL_API_VULKAN   MVGAL_API_OPENGL   MVGAL_API_OPENCL
MVGAL_API_CUDA     MVGAL_API_D3D11    MVGAL_API_D3D12
MVGAL_API_METAL    MVGAL_API_WEBGPU   MVGAL_API_VA_API
MVGAL_API_SYCL     (1ULL << 9)
```

For daemon workload dispatch there is a separate `WorkloadApi` enum
(`runtime/daemon/execution_backend.hpp`) with values `NONE`, `OPENCL`,
`VULKAN`, `CUDA`, `SYCL`, and — since v0.7.48 — `AUTO` (6). `AUTO` is not an
API: the scheduler resolves it per GPU before any submit, picking the
backend with the best measured throughput that can consume the workload's
program form (OpenCL C or OpenCL-environment SPIR-V, Vulkan SPIR-V, or CUDA
PTX), so one element-range workload's chunks can run on different vendor
APIs. The resolution is recorded per chunk and reported in `WORKLOAD_REPORT`;
a workload that resolves to one GPU falls back to plain single dispatch. See
`docs/USER_KERNELS.md` ("Cross-API dispatch") and `mvgal-exec --api auto`
/ `mvgal-run --auto` in the source tree.

### `mvgal_feature_flags_t`

```c
MVGAL_FEATURE_DMA_BUF         MVGAL_FEATURE_CROSS_VENDOR
MVGAL_FEATURE_UNIFIED_MEMORY  MVGAL_FEATURE_P2P_TRANSFER
MVGAL_FEATURE_GRAPHICS        MVGAL_FEATURE_COMPUTE
MVGAL_FEATURE_VIDEO_DECODE    MVGAL_FEATURE_VIDEO_ENCODE
MVGAL_FEATURE_AI_ACCEL        MVGAL_FEATURE_RAY_TRACING
```

---

## Rust FFI Reference

Three Rust crates export C-ABI functions for the C++ daemon. **The directory names and the Cargo package names differ:** `safe/fence_manager/` is the `mvgal_fence` package, `safe/memory_safety/` is `mvgal_memory_safety`, and `safe/capability_model/` is `mvgal_capability`. `runtime/safe/lib.rs` re-exports them under their directory names as modules, which is why the two naming schemes appear to collide.

Every entry point is `#[no_mangle] extern "C"` and catches panics at the boundary, so no unwind can cross into C.

### `mvgal_fence` — `safe/fence_manager/`

Handle is `MvgalFenceHandle` = `u64`.

```rust
pub type MvgalFenceHandle = u64;

pub extern "C" fn mvgal_fence_create(gpu_index: u32) -> MvgalFenceHandle;
pub extern "C" fn mvgal_fence_submit(handle: MvgalFenceHandle) -> i32;
pub extern "C" fn mvgal_fence_signal(handle: MvgalFenceHandle) -> i32;
pub extern "C" fn mvgal_fence_state(handle: MvgalFenceHandle) -> i32;
pub extern "C" fn mvgal_fence_reset(handle: MvgalFenceHandle) -> i32;
pub extern "C" fn mvgal_fence_destroy(handle: MvgalFenceHandle) -> i32;
pub extern "C" fn mvgal_fence_get_last_error() -> i32;
```

`mvgal_fence_create` is the only function that returns a handle; everything else takes one and returns an `i32` status. The handle must be freed with `mvgal_fence_destroy`.

### `mvgal_memory_safety` — `safe/memory_safety/`

Handle is `MvgalAllocHandle` = `u64`.

```rust
pub type MvgalAllocHandle = u64;

pub extern "C" fn mvgal_mem_track(size_bytes: u64, placement: u32, gpu_index: u32) -> MvgalAllocHandle;
pub extern "C" fn mvgal_mem_retain(handle: MvgalAllocHandle) -> i32;
pub extern "C" fn mvgal_mem_release(handle: MvgalAllocHandle) -> i32;
pub extern "C" fn mvgal_mem_set_dmabuf(handle: MvgalAllocHandle, fd: i32) -> i32;
pub extern "C" fn mvgal_mem_size(handle: MvgalAllocHandle) -> u64;
pub extern "C" fn mvgal_mem_placement(handle: MvgalAllocHandle) -> i32;
pub extern "C" fn mvgal_mem_total_system_bytes() -> u64;
pub extern "C" fn mvgal_mem_total_gpu_bytes() -> u64;
pub extern "C" fn mvgal_mem_get_last_error() -> i32;
```

`mvgal_mem_track` takes both a `placement` and a `gpu_index`.

### `mvgal_capability` — `safe/capability_model/`

Handle is `MvgalCapHandle` = `*mut AggregateCapability` — a **pointer**, not an integer. `pub struct GpuCapability` is defined at `safe/capability_model/src/lib.rs:37`.

```rust
pub type MvgalCapHandle = *mut AggregateCapability;

pub unsafe extern "C" fn mvgal_cap_compute(gpus: *const GpuCapability, count: u32) -> MvgalCapHandle;
pub unsafe extern "C" fn mvgal_cap_free(handle: MvgalCapHandle);
pub unsafe extern "C" fn mvgal_cap_total_vram(handle: MvgalCapHandle) -> u64;
pub unsafe extern "C" fn mvgal_cap_tier(handle: MvgalCapHandle) -> i32;
pub unsafe extern "C" fn mvgal_cap_to_json(handle: MvgalCapHandle, buf: *mut c_char, buf_len: usize) -> i32;
pub extern "C" fn mvgal_cap_get_last_error() -> i32;
```

Notes on the contract: `mvgal_cap_compute` returns a valid **empty** aggregate when `gpus` is null or `count` is 0 — it must still be freed. `mvgal_cap_to_json` writes into a caller-supplied buffer and truncates rather than allocating, returning `-1` for a null handle, null buffer, or zero length. The `capability_model` functions are `unsafe extern` because the caller guarantees the pointer validity; the other two crates are safe.

### `mvgal_ffi_tests` — `safe/ffi_tests/`

A fourth crate exercising the FFI boundary. It imports the packages under their directory-name aliases:

```rust
use mvgal_capability as capability_model;
use mvgal_fence as fence_manager;
use mvgal_memory_safety as memory_safety;
```

---

## Documentation Corrections in This Revision

The following claims appeared in earlier revisions of this document and have no counterpart in the source. They are recorded here so the removal is traceable rather than silent:

| Removed claim | Reality |
|---------------|---------|
| Nine-method D-Bus table (`GetGPUCount`, `GetPowerState`, `Ping`, …) | Six methods, listed above; the signals were correct |
| `VK_MVGAL_*` Vulkan extensions | No such symbol exists; the layer implements standard Vulkan |
| IPC client calls without `fd` or `request_id` | Both are required parameters |
| "12 ioctls" | 13 declared, 9 implemented, plus 10 separate DRM ioctls |
| "26 headers" (in [MOC](MOC.md)) | 31 headers as of v0.7.28 — the count of 32 overstated by one, and the table itself had been missing `mvgal_nvml.h` |
| Header count of 31 (through v0.7.49) | **33** as of v0.7.50 — `mvgal_scan.h` and `mvgal_stencil.h` were added |
| Header count of 33 (through v0.7.50) | **34** as of v0.7.51 — `mvgal_media.h` was added |
| Header count omitted `mvgal_mock.h` (v0.7.18) | It is a public header; see § Synthetic Topology Backend |
| Rust functions returning `void` from mutating calls | They return `i32` status; `mvgal_mem_track` also takes a `gpu_index` |
| `GpuCapability`-based `mvgal_cap_to_json` returning `const char *` | Takes a caller-supplied buffer and returns `i32` |

---

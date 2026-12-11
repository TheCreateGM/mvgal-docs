---
tags: [mvgal, strategies, reference]
aliases: [Scheduling Strategies, Strategies]
mvgal_version: "0.7.53"
mvgal_verified: 2026-12-12
mvgal_role: reference
mvgal_order: 10
---

# MVGAL Scheduling Strategy Identifiers

> Source metadata is **0.7.53**; the source changelog documents releases through **0.7.53**. These are API/configuration identifiers. A declared strategy does not establish that a supported backend can submit work across GPUs.

## Public C identifiers

The enum in `include/mvgal/mvgal_types.h` declares:

| Identifier | Enum value | Header description |
|------------|:----------:|--------------------|
| `MVGAL_STRATEGY_ROUND_ROBIN` | 0 | Round-robin distribution |
| `MVGAL_STRATEGY_AFR` | 1 | Alternate Frame Rendering |
| `MVGAL_STRATEGY_SFR` | 2 | Split Frame Rendering |
| `MVGAL_STRATEGY_AUTO` | 3 | Auto-detect best strategy |
| `MVGAL_STRATEGY_COMPUTE_OFFLOAD` | 4 | Compute offloading |
| `MVGAL_STRATEGY_HYBRID` | 5 | Hybrid adaptive strategy |
| `MVGAL_STRATEGY_SINGLE_GPU` | 6 | Use single fastest GPU |
| `MVGAL_STRATEGY_TASK` | 7 | Task-based distribution |
| `MVGAL_STRATEGY_AI_DRIVEN` | 8 | AI/ML-driven scheduling strategy |
| `MVGAL_STRATEGY_RLD` | 9 | Radeon LD wrapper strategy |
| `MVGAL_STRATEGY_REP` | 10 | Reproducible build strategy |
| `MVGAL_STRATEGY_PPL` | 11 | AMD Performance Primitives strategy |
| `MVGAL_STRATEGY_CUSTOM` | 100 | Custom strategy (user-defined) |

The enum labels RLD, REP, and PPL do not mean “render layer distribution,” “replication mode,” or “pipeline parallelism” in the current public header. Older versions of this guide expanded those abbreviations incorrectly.

## CLI configuration

The main CLI documents these strategy arguments in `tools/mvgal.c`: `round_robin`, `afr`, `sfr`, `single`/`single_gpu`, `hybrid`, `task`, `compute_offload`, `auto`, and `custom`. Check `mvgal --help` and `mvgal-config --help` on the installed version for accepted forms.

## Custom splitters

`MVGAL_STRATEGY_CUSTOM` is a public identifier with a registration API behind it,
but the two halves are not yet connected. A splitter descriptor
(`mvgal_workload_splitter_t`) carries three callbacks — `analyze`, `split` and
`merge` — plus an opaque `user_data`:

```c
bool (*analyze)(mvgal_workload_t workload, const mvgal_workload_submit_info_t *info,
                uint32_t gpu_count, const uint32_t *gpu_indices,
                void *split_info, void *user_data);
bool (*split)(mvgal_workload_t workload, void *split_info, uint32_t part_count,
              mvgal_workload_t *parts, void *user_data);
bool (*merge)(mvgal_workload_t workload, uint32_t part_count,
              mvgal_workload_t *parts, void *user_data);
```

`mvgal_register_custom_splitter()` and `mvgal_unregister_custom_splitter()` both
work as of v0.7.21. The scheduler validates the descriptor, rejects any of the
three callbacks being `NULL`, and retains a copy. Removal matches on all four
fields together, so splitters that share callbacks but differ in `user_data` can
be released independently.

> [!note] Registration does not deduplicate
> Registering the same descriptor twice stores it twice and reports
> `MVGAL_SUCCESS` both times; there is no lookup on the register path. Release
> removes one entry per call, so `N` registrations of one descriptor need `N`
> releases, and a mismatch on a later call surfaces as
> `MVGAL_ERROR_NOT_FOUND`. If you register in a reinitialisation path, release
> on the way out rather than relying on the registry to reconcile it. The
> descriptor is a POD, so compare the four fields yourself if you need
> idempotence.

> [!warning] The `custom` strategy still cannot be selected
> `mvgal_scheduler_apply_strategy()` returns `MVGAL_ERROR_NOT_SUPPORTED` for
> `MVGAL_STRATEGY_CUSTOM`, and no code path reads the registry to apply a
> registered splitter to a dequeued workload. `merge()` is never invoked. Until
> the task tree contract below is settled, registering a splitter has no effect
> on scheduling.

The missing contract is not a bug with a known shape. A splitter's `split()`
callback returns an array of `mvgal_workload_t` sub-workload handles, and there
is currently no public API for a callback to mint one without re-entering
`mvgal_workload_submit()`; there is no defined owner of the returned parts, no
trigger for `merge()`, and no defined propagation of a failed child to the
parent. These are design decisions, so none were invented. One structural fact
does reduce the risk: `mvgal_scheduler_apply_strategy()` runs on the scheduler
thread *after* the workload has been dequeued, so a splitter calling
`mvgal_workload_submit()` enqueues children rather than recursing synchronously.

See [[docs/API|API Reference]] § Custom Splitters for the registration calls.

## Operational limits

The v0.7.12 source changelog records that vendor `submit_cs` functions previously returned success without dispatching work. Those functions now return `-EOPNOTSUPP`, and the scheduler no longer marks such work complete. Kernel submission is not advertised as a supported runtime capability. Treat strategies as configuration/API surface until a real workload and device capability test confirms the selected path.

## Daemon partition planning (v0.7.44–v0.7.52)

Separate from the public strategy enum, the daemon's scheduler partitions workloads across heterogeneous GPUs (`runtime/daemon/partition_plan.hpp`). Since v0.7.47 the split is weighted by **measured** per-GPU throughput — EWMA-blended samples in elements/ms, fed by real dispatch timings — rather than static heuristic scores, and `projectPartitionMs()`/`projectBestSingleMs()` compare the projected wall-clock time of the partitioned dispatch (slowest chunk plus measured dispatch/IPC/validation overhead) against the best single GPU, falling back to single-device dispatch when pooling projects slower. This was added because the first measured pooled-vs-single benchmark showed the Vulkan path 1.5x–2.8x *slower* pooled when one GPU dominates the backend. The planner is exercised by `test_partition_plan` and the `bench_pooled_vs_single.sh` benchmark; planning correctness is unit-tested, physical execution is bench-validated on the three-vendor host only.

v0.7.48 added **cross-API dispatch** on top of the planner: a workload submitted with `WorkloadApi::AUTO` has each chunk resolved per GPU by the pure, unit-tested `chooseAutoBackend()` to the best-measured-throughput backend that can consume the program form — OpenCL C or OpenCL-environment SPIR-V (`clCreateProgramWithIL`), Vulkan SPIR-V, or CUDA PTX. The resolution is recorded per chunk (`Workload::ChunkInfo.api`, reported in `WORKLOAD_REPORT`); a workload resolving to one GPU falls back to plain single dispatch, and the projected-time auto-fallback applies to AUTO with per-target measured samples. Backends never see `AUTO` — a request reaching one unresolved is rejected. Clients: `mvgal-exec --api auto --partition` and `mvgal-run --auto` with combinable `--kernel`/`--spirv`/`--ptx` forms. Measured on the three-vendor bench (`docs/hardware_logs/2026-11-22/auto_dispatch.log`): chunks resolved to OpenCL (NVIDIA), Vulkan (Intel) and OpenCL (AMD), pooled result matching the single-GPU reference exactly.

v0.7.49 added the **device-side reduction** contract on top of dispatch: a workload submitted as `AUTO_REDUCE_SUM` runs a two-phase tree reduction natively on OpenCL (`opencl_reduce_kernel`), Vulkan (`vulkan_reduce_compute`, GLSL compiled to SPIR-V with 12-byte push constants — its earlier all-zero result traced to a missing inter-dispatch barrier) and CUDA (`cuda_reduce_kernel`, hand-written PTX). Each backend validates the CPU-side total per chunk (`reduce_dispatch` ctest, `docs/hardware_logs/2026-11-28/reduce.log`). The same release's `mvgal-microbench` tool and `microbench_matrix` ctest measure/gate the cross-GPU transfer paths the planner's results depend on.

v0.7.50 added the **stencil contract**: `WorkloadOp::AUTO_STENCIL_1D` is a semantic contract for `api=AUTO`, mapped per GPU to `OPENCL_STENCIL_KERNEL`, `VULKAN_STENCIL_COMPUTE` or `CUDA_STENCIL_KERNEL` by `concreteOpForApi()` in `execution_backend.hpp`. Unlike the element-wise and reduce contracts, a stencil chunk needs halo values from its neighbours each step, so the scheduler's `StencilRunExecution` (`runtime/daemon/scheduler.cpp`) drives a multi-step loop — resolve ghosts from the neighbour chunk (or the boundary rule), run the step, repeat — rather than a single submission, and verifies the result against `mvgal_stencil_reference_run`. The underlying orchestration is the public `include/mvgal/mvgal_stencil.h` primitive (radius ≤ 8, ZERO/CLAMP/WRAP), which counts halo traffic in `mvgal_stencil_stats_t`; the companion `mvgal_scan.h` prefix-scan primitive is a userspace library API (`test_prefix_scan`) rather than a daemon workload op. Client: `mvgal-exec --op stencil --iterations N --coeff A,B,C --boundary zero|clamp|wrap` (`test_stencil_dispatch` ctest; measured max absolute error 0 on the three-GPU bench).

v0.7.51 measured the stencil contract honestly: `benchmarks/bench_stencil.sh` showed the 3-GPU split 1.25–1.80x *slower* than best-single because the slowest chunk bounds the run — pooling is not automatically faster for this workload. v0.7.52 then made the planner's projections **size-aware**: elapsed time is fitted against element count per GPU/API instead of blending samples from different workload sizes, stencil projections use whole K-step totals, and a coverage guard refuses to extrapolate a sample more than one power-of-two away from the target. Re-measured on the three-GPU host: projected split 322–325 ms vs 403 ms measured, projected single 234–240 ms vs 296 ms measured.

---
tags: [mvgal, codebase, reference]
aliases: [Codebase Map, Source Map]
mvgal_version: "0.7.52"
mvgal_verified: 2026-12-06
mvgal_role: reference
mvgal_order: 7
---

# Codebase Map

This guide maps the checked-in source tree at MVGAL 0.7.52. Generated build directories, package outputs, vendored dependencies and research/session notes are excluded from the map.

## Repository root

| Path | Contents |
|---|---|
| `CMakeLists.txt` | Primary multi-component build; required DRM/PCI dependencies and optional component gates |
| `meson.build`, `meson_options.txt` | Independent Meson build for selected userspace components |
| `Cargo.toml`, `safe/` | Rust workspace: fence management, memory-safety helpers, capability model and FFI checks |
| `kernel/` | Linux kernel module sources, vendor adapters, UAPI implementation and KUnit-style tests |
| `include/mvgal/` | Public C headers, ioctl/UAPI types and API declarations |
| `src/userspace/` | C userspace core, API, scheduler, memory, interception, media placement and low-level daemon helpers |
| `src/toolchain/` | `mvgalc` custom compiler: parser, sema, IR, VISA, backends and `@host` interpreter (v0.7.51) |
| `runtime/` | C++20 daemon and Rust wrapper modules |
| `tools/` | Main CLI, inventory/status/configuration tools, probes, workload gate, `mvgal-media` and benchmarks |
| `benchmarks/` | Real-GPU benchmark scripts and dated result logs (stencil, pooled-vs-single, microbench) |
| `steam/`, `compat/`, `opengl/` | Steam helper/profile data and graphics/Windows compatibility pieces |
| `bindings/` | Language wrappers and client bindings (per-binding status in the source `bindings/README.md` — ruby/java/nodejs verified on the JSON protocol since v0.7.49; seven bindings remain on legacy framing) |
| `ui/`, `dashboard/` | Optional Qt dashboard and Haxe dashboard source |
| `config/`, `data/`, `systemd/` | Runtime configuration, privileged helpers, D-Bus/polkit policy and service unit |
| `packaging/`, `scripts/`, `configs/` | Distribution recipes, release/build helpers and COPR target configurations |
| `Jenkinsfile`, `Jenkinsfile.windows` | CI pipelines: the Linux package build and the Windows cross-compilation packaging pipeline (added in v0.7.28) |
| `cmake/toolchains/` | Cross-compilation toolchain files for the Windows targets: `mingw-w64-x86_64.cmake`, `mingw-w64-override.cmake`, `zig-cc-windows.sh` (v0.7.28) |
| `packaging/windows/` | Windows installer definitions: `mvgal.nsi` (NSIS), `mvgal.wxs` (WiX) and packaging notes (v0.7.28) |
| `packaging/jenkins/` | CI build scripts for each artifact format, including `build_windows.sh` used by the Windows pipeline |
| `src/tests/`, `kernel/tests/`, `safe/ffi_tests/` | Userspace, kernel and Rust FFI test sources |
| `professional/`, `misc/`, `tests/` | Examples, integrations, benchmark assets and validation helpers |

## Diagnostics and workload execution (v0.7.43–v0.7.52)

The daemon execution path has an explicit backend contract in `runtime/daemon/execution_backend.hpp`; OpenCL, CUDA, Vulkan and mock backends implement it, with a SYCL slot (`sycl_backend.cpp/.hpp`) for oneAPI/DPC++ environments. v0.7.44 added CUDA (`cuda_backend.cpp/.hpp`, PTX via the dynamically loaded driver API) and the partition planner; v0.7.45 turned the Vulkan backend (`vulkan_backend.cpp/.hpp`) into a real compute path — a `VkDevice` per PCI-BDF-matched `VkPhysicalDevice`, an embedded glslc-compiled SPIR-V reference kernel (`vulkan_ref_kernel_spv.h`), host-visible `VkDeviceMemory` staging, compute-queue submission, `VkFence` waits and CPU-validated output, using system `vulkan/vulkan.h` types at compile time with dlopen-resolved entry points. The mock is useful for exercising scheduler/IPC behavior without a GPU and must not be described as physical execution. `tools/mvgal-exec.c` is the CLI client for submitting workloads through this path (`--api vulkan` since v0.7.45). `tools/mvgal-doctor.c` gathers host, driver, runtime, topology, permission, and backend diagnostics; since v0.7.46 `mvgal doctor`, `mvgal verify` and `mvgal test` in `tools/mvgal.c` wrap the diagnostic surface. The scheduler and IPC/D-Bus wiring live in `runtime/daemon/scheduler.cpp`, `ipc_server.cpp`, and `dbus_service.cpp`; `partition_plan.hpp` provides heterogeneous workload partition planning, covered by `src/tests/tests/unit/test_partition_plan.cpp`. `src/tests/tests/test_daemon_dispatch.sh` (ctest `daemon_dispatch`, added v0.7.45) starts `mvgald` on an isolated socket and submits the reference workload through OpenCL, CUDA and Vulkan; `src/tests/tests/test_power_profile.sh` (ctest `power_profile`, added v0.7.46) covers the `[power]` `power_curve_profile` parsing.

v0.7.47 extends this surface in four directions. **Pooled user kernels:** the daemon's IPC protocol gained `SUBMIT_KERNEL` (`runtime/daemon/ipc_server.hpp`), handled in `ipc_server.cpp` and executed through `execution_backend.hpp`'s contract; `tools/mvgal-run.cpp` is the client that submits OpenCL C, SPIR-V (`--spirv`) or PTX (`--ptx`) sources with `--verify`, `--reduce` and caller-supplied `--input-a`/`--input-b` float32 arrays. Partition weights are measured per-GPU throughput blended by EWMA and projected wall-clock times drive an auto-fallback to best-single dispatch (`partition_plan.hpp`, `scheduler.cpp`). **Hotplug:** `device_registry` polls sysfs liveness every 100 ms, drops vanished PCI functions, reindexes and re-pools on rescan, and bumps a topology generation counter; `enumeratePciDevices()` dedupes by canonical `/sys/bus/pci/devices/<BDF>` path. **DMA-BUF pair gating:** `runtime/daemon/dmabuf_pair_table.hpp` is a BDF-keyed directional PASS/FAIL/SKIP table loaded from `MVGAL_DMABUF_PAIRS_FILE` (default `/etc/mvgal/dmabuf_pairs.conf`) that `MemoryManager` consults before direct cross-GPU dma-buf attempts; `src/tests/tests/integration/test_dmabuf_pairs.c` is both the validator (real Vulkan dma-buf export/import with CPU-checked patterns) and, with `MVGAL_DMABUF_PAIRS_OUT`, the table producer. **Capability reporting:** `tools/mvgal-caps.c`/`.h` is the read-only per-device Vulkan/OpenCL/CUDA/VA-API probe described in [Hardware Compatibility](HARDWARE_COMPATIBILITY.md). **CCL:** `src/userspace/ccl/` implements the real POSIX-SHM transport (per-pair channels, sequence/ack flow control) behind the `mvgal_ccl_*` API; ring/tree helpers live in `mvgal_ccl_core.c`/`mvgal_ccl_types.h`. PyTorch `ProcessGroupMVGAL` gained `gather()`/`scatter()`. The Intel shader plugin (`cmake/` module path fix) builds `libmvgal_intel_igc.so` against ocloc with `dg2` as the default target.

v0.7.48 extends this surface again. **JSON IPC:** `runtime/daemon/json_api.cpp/.hpp` implements the `'MVGJ'` control protocol (17 methods) over the same daemon objects as the native `'MVGL'` handlers, with `runtime/daemon/json_lite.cpp/.hpp`, an in-tree strict RFC 8259 subset parser/serializer (no third-party JSON dependency); the spec is `docs/IPC_PROTOCOL.md` and `IPC_VERSION` is now 2. **Cross-API dispatch:** `WorkloadApi::AUTO` (6) in `execution_backend.hpp` is resolved per GPU by the pure, unit-tested `chooseAutoBackend()` in `runtime/daemon/partition_plan.hpp` to the best-measured backend that can consume the program form; chunk resolutions are reported in `Workload::ChunkInfo.api` / `IpcWorkloadReport.chunks[].api`, clients are `mvgal-exec --api auto --partition` and `mvgal-run --auto` (multi-form `--kernel`/`--spirv`/`--ptx` over the new 64-byte v2 `SUBMIT_KERNEL` payload; v1 still accepted). **Power control:** `power_manager.cpp/.hpp` gained fan control (hwmon `pwm1`/`pwm1_enable`/`pwm1_policy`, opt-in ownership, `fan_hysteresis_percent`), voltage offsets (amdgpu `pp_od_clk_voltage` read-verify), PCI runtime-PM parking (`<pci>/power/control` + `power_state` verification) and the PSU power-budget allocator (`runtime/daemon/psu_budget.hpp`, `computeBudgetMw()`); IPC messages 53–59 and 64–65 plus `mvgal power-status`, `fan-status`, `voltage-status`, `park-status` expose them. **Measured gating in the library:** `src/userspace/memory/mvgal_dmabuf_pair_table.c` is the C reader of the same measured pair table the daemon consults, gating `mvgal_dmabuf_p2p_is_supported()`/`mvgal_dmabuf_get_copy_method()` in `dmabuf.c` on a measured `PASS`. **Compat plumbing:** `compat/wow64/wow64_fs_redir.{c,h}` + `tools/mvgal-wow64-redir` (path-mapping service, private MVWR socket protocol, explicitly unconnected to Wine) and `compat/windows/mvgal_dll_shim.{c,h}` + `libmvgal_dll_shim.so` (DLL hotfix registry, plumbing only). **Removed:** the dead 691-line legacy Vulkan ICD enumerator `mvgal_vk_icd.c`. Tests added: `test_fan_vf_control`, `test_fan_vf_e2e`, `test_pci_parking`, `test_pci_parking_e2e`, `test_psu_budget`, `test_power_budget_runtime`, `test_dmabuf_measured_gating`, `test_fs_redir`, `test_dll_shim`, `memory_alloc_e2e`, ctest `auto_dispatch`; `meson.build` was resynced with CMake (13 missing sources restored, `meson test` 8/8).

v0.7.49 extends this surface once more. **Microbenchmarks:** `tools/mvgal-microbench.c` measures cross-GPU bandwidth, latency and fence sync over the library's transfer paths, labelling each row `dmabuf-pair`/`cpu-staged` and gating on integrity hashes (ctest `microbench_matrix`; results in the source's `docs/BENCHMARKS.md`). It exposed and now gates a DMA-BUF GPU→GPU copy corruption fix in `src/userspace/memory/`. **Device-side reduction:** the `AUTO_REDUCE_SUM` contract runs two-phase tree reductions natively in `opencl_reduce_kernel`, `vulkan_reduce_compute` (GLSL→SPIR-V, push constants) and `cuda_reduce_kernel` (hand-written PTX), CPU-validated per chunk (ctest `reduce_dispatch`). **New smoke tests:** `cuda_compute_smoke` (real nvcc binary under `LD_PRELOAD=libmvgal_cuda.so`), `proton_smoke` (Win32 Vulkan app under Proton Experimental, incl. WoW64 32-bit and NTSYNC), and `bindings_smoke` (each binding's own client against an isolated daemon — 6 pass / 8 skip; ruby and java ported to the JSON protocol, nodejs is now a pure-JS client). **Capability detail:** `mvgal-caps` reports `display: active|inactive|unknown` per device with sysfs evidence. **Consumer packaging:** `cmake/MVGALConfig.cmake.in` exports `MVGAL::mvgal_core` for `find_package(MVGAL)`; `conanfile.py` (Conan 2) and `MODULE.bazel`/`BUILD.bazel`/`.bazelrc` (bzlmod) are checked in; `scripts/mvgal_ci.py` is the stdlib-only CI driver. **Library fixes:** `src/userspace/power/` is now `power_manager.c` alone — `power_curve.c` (which bypassed the power manager) was removed, `mvgal_power_curve_set_profile`/`mvgal_psu_get_status` implemented, and the PSU efficiency model moved into `power_manager.c`; the eleven previously declared-but-unbuilt `mvgal_coherency_*` functions are now compiled (`test_coherency`, `test_power_api`); kernel `MVGAL_IOC_GET_CAPS` publishes `p2p_matrix`. The Vulkan backend also honours `MVGAL_VULKAN_VALIDATE=1` for the Khronos validation layers.

v0.7.50 extends this surface once more. **Aggregation primitives:** `include/mvgal/mvgal_scan.h` + `src/userspace/execution/mvgal_scan.c` implement the distributed prefix scan (three-phase: local scan, host-side exclusive prefix of chunk totals, per-chunk offset), and `include/mvgal/mvgal_stencil.h` + `mvgal_stencil.c` implement the 1-D stencil with explicit halo exchange (radius ≤ 8, ZERO/CLAMP/WRAP, Jacobi stepping, `mvgal_stencil_stats_t` halo accounting); both are C-standard-library-only so they unit-test without a GPU (`test_prefix_scan`, `test_stencil`). On the daemon side the stencil is a real workload contract: `WorkloadOp::AUTO_STENCIL_1D` (12) maps per API to `OPENCL_STENCIL_KERNEL`/`VULKAN_STENCIL_COMPUTE`/`CUDA_STENCIL_KERNEL` in `execution_backend.hpp`, the scheduler's `StencilRunExecution` (`scheduler.cpp`) drives the multi-step halo loop over the v2 `SUBMIT_WORKLOAD` payload, and `tools/mvgal-exec.c --op stencil --iterations/--coeff/--boundary` is the client (`test_stencil_dispatch` ctest). **Frame pacing:** `steam/mvgal_frame_pacer.c` became a static library (`mvgal_frame_pacer`) shared by the daemon and the Vulkan layer, which now intercepts `vkQueuePresentKHR` (`src/userspace/intercept/vulkan/vk_layer.c`) and holds presents on refresh-aligned slots when `MVGAL_FRAME_PACING=1`; refresh comes from `MVGAL_REFRESH_HZ`, the connected DRM mode (libdrm), or 60 Hz. **Power:** `mvgal restore-power-limits` (IPC `RESTORE_POWER_LIMITS` = 66) restores driver-default caps. **Release tooling:** `scripts/mvgal_sbom.py` audits per-file SPDX headers and emits CycloneDX 1.5/SPDX 2.3 SBOMs (shipped at `share/mvgal/sbom/mvgal.cdx.json`); `scripts/mvgal-dist.sh` builds the deterministic, self-checking release tarball. **Correctness:** GPU enumeration is sorted by DRM card number across the library and daemon, the Vulkan layer manifest's `library_path` is templated (`@MVGAL_VK_LAYER_LIBRARY_PATH@`), the power-curve cap clamps to the driver-published range and disabling capping restores defaults, and `%post` removes stale `mvgal_icd.json` from all loader-scanned dirs.

v0.7.51 adds the `mvgalc` toolchain in `src/toolchain/` (parser, semantic analysis, IR, VISA, PTX/cubin/fatbin, LLVM IR/AMDGPU, SPIR-V/GEN, OpenCL C and MUSA backends) plus the media placement stack: `include/mvgal/mvgal_media.h`, `src/userspace/media/` and `tools/mvgal-media.c`. The probe reads VA-API profiles/entrypoints per DRM render node and sysfs display topology; the planner filters by codec/direction, honours exclusions and score ceilings, breaks ties deterministically and reports impossible requests with a reason. `libmvgal_vaapi.so` routes `vaGetDisplayDRM()` to the selected node (`MVGAL_VAAPI_TARGET`, `MVGAL_VAAPI_ROUTE=0` opts out). `benchmarks/bench_stencil.sh` measures the daemon's multi-step stencil path on real GPUs.

v0.7.52 extends the `.mvg` language with immutable `let`, expression-bodied functions, `|>` pipelines, host `struct` records with UFCS methods, `select ... from gpus` queries and a `@host` interpreter (`mvgalc run`); `.mvgt` tests with `expect = run` execute assertions. It also makes daemon throughput projection size-aware (elapsed time vs element count per GPU/API, whole K-step stencil totals, one-power-of-two extrapolation guard), fixes toolchain module merging/config-key mapping, hardens VA-API routing under GStreamer's `RTLD_LOCAL` plugin loading, adds `test_gst_vaapi_route.sh` and `test_dmabuf_timeline`, and clamps CUDA/Vulkan launch geometry to the real driver limits.

## Userspace core (`src/userspace/`)

- `api/`, `core/` — public C API implementation and process/fork handling.
- `daemon/` — C GPU manager, configuration and IPC helpers used by the userspace library; distinct from the C++ `runtime/daemon` executable.
- `scheduler/` — policy selection, load balancing, work splitting, strategy implementations and AI-related helpers.
- `memory/` — allocation bookkeeping, mapping/copy helpers, coherency, DMA-BUF, P2P DMA and unified heap.
- `execution/` — execution coordination, dispatch and reproducible-build helpers.
- `intercept/` — API-specific wrappers/layers: Vulkan, OpenCL, CUDA, D3D, WebGPU, vendor helpers and shader translation.
- `media/` — VA-API media inventory/planner and operator capability overrides (v0.7.51).
- `power/`, `sycl/`, `win32/` — the power manager (`power_manager.c`, sole file since v0.7.49), the SYCL entry point, and the WoW64 thunk.
- `vulkan_icd/` — separate Vulkan ICD implementation and IPC client; distinct from `intercept/vulkan/` layer.
- `transport/`, `network/`, `ccl/` — transport, remote/pool discovery and collective communication code.
- `testing/` — synthetic GPU topology used to exercise userspace discovery and policy paths; it creates no physical devices.

## Runtime daemon (`runtime/`)

`runtime/daemon/main.cpp` starts `mvgald`; the `Daemon` coordinates the daemon subsystems. The major modules are `device_registry` (inventory), `kernel_device` (ioctl client), `ipc_server`, `json_api`/`json_lite` (the two wire protocols), `dbus_service` (control surfaces), `scheduler`, `memory_manager`, `power_manager`, `psu_budget`, `metrics_collector`, `nvml_loader`, `steam_profile_loader` and `ntsync_bridge`. Kernel-device availability and operation errors are reported as runtime state; callers must not infer successful kernel control merely because the daemon is running.

`runtime/safe/` contains Rust integration wrappers. The independently packaged crates under `safe/` provide the underlying memory, fence and capability-model functionality. `Cargo.toml` is the workspace manifest; `bindings/rust` is explicitly excluded and has its own manifest.

## Kernel (`kernel/`)

`mvgal_core.c` registers the DRM-facing device and ioctl table. `mvgal_device.c` manages discovered devices and capability probing; `mvgal_sysfs.c` exposes device data; `mvgal_memory.c`, `mvgal_sync.c`, `mvgal_power.c`, `mvgal_scheduler.c`, `mvgal_dmabuf.c`, `mvgal_p2p.c`, `mvgal_virt.c` and `mvgal_ntsync.c` hold subsystem code. `vendors/` contains AMD, NVIDIA, Intel, Moore Threads and Adreno adapters. Adapter presence does not itself establish a supported submit/allocation path. Build integration lives in `kernel/CMakeLists.txt`, `Kbuild`, `Makefile` and `dkms/`.

## APIs and integrations

`include/mvgal/` is the public header surface (34 headers as of v0.7.51, including `mvgal_media.h`). `src/toolchain/` is the `mvgalc` compiler for `.mvg*` sources; `src/userspace/intercept/` contains loader-facing interposition components including `libmvgal_vaapi.so`, while `src/userspace/vulkan_icd/` is a separate ICD target. `src/userspace/media/` implements media placement; `tools/mvgal-media.c` is its CLI. `compat/` includes DXVK/VKD3D bridges, Vulkan compatibility code, preload and ntsync/WoW64 helpers. `steam/` contains profiles, compatibility metadata and frame-pacer code. Check `CMakeLists.txt`, subdirectory CMake files, and installed manifests before assuming an integration was built or registered.

## Build entry points and options

The root CMake build is the broadest build graph. Its main switches include `MVGAL_BUILD_KERNEL`, `MVGAL_BUILD_RUNTIME`, `MVGAL_BUILD_API`, `MVGAL_BUILD_GAMING`, `MVGAL_BUILD_TOOLS`, `MVGAL_ENABLE_RUST`, `MVGAL_BUILD_TESTS` and `MVGAL_BUILD_UI` (off by default). Feature-specific targets also depend on discovered libraries and nested CMake logic. Meson options are defined separately in `meson_options.txt`; do not assume CMake options map one-to-one. Rust components are built through Cargo. See [Build Guide](BUILD.md).

## How to trace a feature

1. Find its public contract under `include/mvgal/` or the relevant tool's `--help`/man page.
2. Follow the implementation in `src/userspace/` or `runtime/daemon/`.
3. For kernel control, follow the ioctl in `include/mvgal/mvgal_uapi.h` into `kernel/mvgal_core.c` and its handler.
4. Check capability probes and error returns in the backend before describing the operation as supported.
5. Check build/install rules and package manifests; source presence alone does not guarantee an installed feature.

See [Architecture](ARCHITECTURE.md) for runtime relationships and [Status](STATUS.md) for current limits.

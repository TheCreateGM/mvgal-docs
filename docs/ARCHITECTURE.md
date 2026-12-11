---
tags: [mvgal, architecture, reference]
aliases: [Architecture]
mvgal_version: "0.7.53"
mvgal_verified: 2026-12-12
mvgal_role: reference
mvgal_order: 6
---

# MVGAL Architecture

This page describes the 0.7.53 source tree. MVGAL is an experimental coordinator and integration layer, not a replacement GPU driver or a transparent way to combine arbitrary GPUs.

## Main components

| Component | Source | Role |
|---|---|---|
| Public interfaces and UAPI | `include/mvgal/` | Public C headers, ioctl structures, capability bits, scheduler and memory API contracts |
| Kernel modules | `kernel/` | DRM device/UAPI, PCI discovery, runtime capability reporting, sysfs, sync and vendor adapters; the native vendor driver retains GPU ownership |
| Userspace core | `src/userspace/` | GPU discovery, C API, scheduler policies, memory helpers, transports, API interception, media placement and test topology backend |
| Custom toolchain | `src/toolchain/` | `mvgalc` compiler for `.mvg*` sources: parser, sema, IR, VISA and vendor backends (v0.7.51) |
| Runtime daemon | `runtime/daemon/` | `mvgald`: device registry, kernel-device client, IPC and D-Bus, scheduler, memory/power managers, metrics, NVML and Steam profile loading |
| Rust components | `safe/`, `runtime/safe/` | Fence, memory-safety and capability helpers; workspace crates and the daemon-facing wrapper are separate source areas |
| Applications and tools | `tools/`, `src/monitoring/`, `ui/` | CLI and diagnostic tools, optional monitoring/exporter and optional Qt dashboard |
| API and platform integrations | `src/userspace/intercept/`, `src/userspace/vulkan_icd/`, `compat/`, `steam/`, `opengl/` | Vulkan layer/opt-in ICD, OpenCL and other wrappers, Linux/Windows compatibility helpers and Steam integration |
| Language bindings | `bindings/` | Clients/wrappers for Rust, Zig, Go, Python, Java, C#, Node.js, Swift and other languages |
| Packaging/deployment | `packaging/`, `config/`, `data/`, `systemd/` | RPM/DEB and other package recipes, helpers, policies and service units |

See [Codebase Map](CODEBASE.md) for a directory-level guide and build entry points.

## Runtime relationships

```mermaid
flowchart TD
    App[Application or diagnostic tool] --> API[Userspace API / API-specific integration]
    API --> Core[Userspace core: discovery, policies, memory helpers]
    API --> Daemon[mvgald: managers, IPC and telemetry]
    Daemon --> Client[Kernel-device client]
    Client --> UAPI[MVGAL DRM device and ioctl UAPI]
    UAPI --> Probe[PCI discovery and runtime capability probes]
    Probe --> Drivers[Native vendor drivers retain device ownership]
```

This is a map of control and reporting paths, not a claim that every API submits work through the daemon. API integrations and build targets are conditional, and each operation depends on the capabilities observed on the host.

## Workload execution boundary (v0.7.43–v0.7.52)

The daemon exposes a backend abstraction for workload execution, with OpenCL, CUDA, Vulkan and mock implementations plus a SYCL slot. Requests flow through the scheduler and daemon control surfaces (IPC and D-Bus) to that backend. The mock backend supports software-path development and scheduler exercise; it does not execute on a physical GPU. OpenCL execution depends on a usable OpenCL runtime and relevant device capabilities; the CUDA backend loads the CUDA driver dynamically and submits a reference PTX kernel (NVIDIA-only). Since v0.7.45 the Vulkan backend is a real compute path: it creates a `VkDevice` per PCI-BDF-matched `VkPhysicalDevice`, compiles an embedded SPIR-V reference kernel, stages inputs through host-visible `VkDeviceMemory`, submits to a compute queue, waits on a `VkFence`, and CPU-validates the output — validated on AMD RADV, NVIDIA proprietary and Intel Mesa including element-range partitioning across GPUs. Its Vulkan structs come from the system `vulkan/vulkan.h` at compile time while entry points are resolved via dlopen, so there is no link-time dependency and no Vulkan-header-less build gets a stub instead of a crash. The SYCL slot still depends on a compatible oneAPI/DPC++ environment and remains an honest stub where none exists. The scheduler also has a partition planner for distributing workloads across heterogeneous GPUs; its presence does not imply all backends can execute those partitions — CUDA pinned to a non-NVIDIA GPU correctly reports an error rather than a synthetic success. Since v0.7.47 the planner weights chunks by measured per-GPU throughput (EWMA-blended samples in `partition_plan.hpp`) and projects partitioned-vs-best-single wall-clock times, falling back to the fastest single GPU when pooling would be slower — the measured Vulkan case on the bench was 1.5x–2.8x slower pooled. The same release added the pooled user-kernel path: clients submit OpenCL C / SPIR-V / PTX sources over the daemon's `SUBMIT_KERNEL` IPC message, the daemon compiles per device and splits the element range by the measured weights, and `mvgal-run` exposes it with `--verify`/`--reduce`; `DeviceRegistry` now detects GPU hotplug/loss and rebalances queued work, dedupes PCI functions correctly, and `MemoryManager` consults a measured directional DMA-BUF pair table (`/etc/mvgal/dmabuf_pairs.conf`) before attempting direct cross-GPU imports. `mvgal-doctor` reports the detected environment and backend status, `mvgal-exec` exercises the daemon submission path (`--api vulkan` added in v0.7.45), `mvgal-caps` (v0.7.47) reports per-device API reachability with provenance, and since v0.7.46 `mvgal doctor`, `mvgal verify` and `mvgal test` wrap the diagnostics. v0.7.48 added **cross-API dispatch**: a workload submitted with `WorkloadApi::AUTO` has each chunk resolved per GPU to the best-measured-throughput backend that can consume the program form (OpenCL C / OpenCL-environment SPIR-V, Vulkan SPIR-V, or CUDA PTX), with the resolution recorded per chunk and reported in `WORKLOAD_REPORT`; `mvgal-exec --api auto --partition` and `mvgal-run --auto` (multi-form `--kernel`/`--spirv`/`--ptx` over the v2 64-byte `SUBMIT_KERNEL` payload) are the clients, and a measured AUTO run on the three-vendor bench resolved chunks to OpenCL (NVIDIA), Vulkan (Intel) and OpenCL (AMD) with the pooled result matching the single-GPU reference. The same release added a **JSON control protocol** (`'MVGJ'`) alongside the native `'MVGL'` binary protocol on the daemon socket — the supported path for language bindings — plus hardware-verified fan control, voltage-offset control and PCI runtime-PM parking in `power_manager`, and a system-wide PSU power-budget allocator; see [Power Management](POWER_MANAGEMENT.md). v0.7.49 added the **device-side reduction** contract: `AUTO_REDUCE_SUM` runs a two-phase tree reduction natively on OpenCL (`opencl_reduce_kernel`), Vulkan (`vulkan_reduce_compute`, GLSL→SPIR-V with push constants) and CUDA (`cuda_reduce_kernel`, hand-written PTX), with the scheduler validating CPU-side totals per chunk (`reduce_dispatch` ctest); it also added `tools/mvgal-microbench.c` (real cross-GPU transfer bandwidth/latency/fence-sync measurement, gated by `microbench_matrix` — see the source `docs/BENCHMARKS.md`), `mvgal-caps` display-ownership reporting, `find_package(MVGAL)`/`MVGAL::mvgal_core` export, Conan 2 and Bazel bzlmod builds, `scripts/mvgal_ci.py`, and verified binding smoke tests (`bindings_smoke`). v0.7.50 added the two remaining data-parallel primitives: **prefix scan** (`include/mvgal/mvgal_scan.h`, `src/userspace/execution/mvgal_scan.c` — per-chunk local scan, host-side exclusive prefix of chunk totals, per-chunk offset; inclusive/exclusive, exact partition validation) and **stencil with halo exchange** (`include/mvgal/mvgal_stencil.h`, `mvgal_stencil.c` — radius ≤ 8, ZERO/CLAMP/WRAP boundaries, Jacobi stepping, measured halo traffic). The stencil contract runs on every backend (`AUTO_STENCIL_1D` → `OPENCL_STENCIL_KERNEL`/`VULKAN_STENCIL_COMPUTE`/`CUDA_STENCIL_KERNEL`) via `mvgal-exec --op stencil`, with the scheduler's `StencilRunExecution` resolving ghosts per step and verifying against the CPU reference; `mvgal-caps` now indexes devices by DRM card number. Separately, the Vulkan interception layer now intercepts `vkQueuePresentKHR` and, with `MVGAL_FRAME_PACING=1`, holds presents on a refresh-aligned slot — see [Steam/Proton Integration](STEAM_INTEGRATION.md). Treat reported availability as diagnostic evidence, and validate actual execution on the target hardware.

## Media placement and toolchain boundary (v0.7.51–v0.7.53)

`mvgal_media`/`mvgal-media` answer "which GPU should this video job use" by probing VA-API profiles/entrypoints per DRM render node and planning codec/direction placement. It is a placement layer only: no unified VA-API device, no cross-vendor VA surface transfer, no NVENC routing, and split shares are never throughput-weighted — v0.7.53 added operator weights (`--weights`/`MVGAL_MEDIA_SPLIT_WEIGHTS`, largest-remainder division), which are a relative preference, not a throughput prediction. `libmvgal_vaapi.so` routes `vaGetDisplayDRM()` to the selected node under `MVGAL_VAAPI_TARGET`; `MVGAL_VAAPI_ROUTE=0` keeps the application's node.

Since v0.7.53 the daemon answers media planning too, without linking the GPL planner into the MIT daemon: `mvgal media-plan` and the JSON `plan_media` method execute the installed `mvgal-media` helper as a subprocess (`runtime/daemon/media_plan.{hpp,cpp}` — validated argv, never a shell) and relay its plan identically on both protocols, with the native `MEDIA_PLAN` message (80) carrying fixed request/response structs and an optional weights trailer. A "no capable GPU" helper answer is a valid result; a missing helper, timeout or malformed output is an error, never a fabricated placement.

`mvgalc` is a separate compiler/planner for `.mvg*` sources and IR, not a runtime scheduler replacement. It emits vendor inputs (PTX/cubin/fatbin, LLVM IR/AMDGPU, SPIR-V/GEN, OpenCL C, MUSA) and can run host-only `@host` code; GPU execution still depends on the installed vendor toolchain/driver and the daemon/backend paths described above.

## Device ownership and capability truth

The kernel module discovers devices through PCI and does not bind itself as their PCI driver. It enumerates display-class PCI devices in three classes: VGA (`0x0300`), 3D controllers (`0x0302`), and Generic Display Controllers (`0x0380`, `PCI_CLASS_DISPLAY_OTHER`) — the class Intel integrated GPUs enumerate as. Since v0.7.31, the kernel **skips** any display-class PCI device whose native driver is not bound (`pdev->driver` is `NULL`), so blacklisted GPUs like the MTT S30 are invisible to both kernel and userspace enumeration. This ensures the GPU index the kernel assigns matches what userspace sees through DRM/sysfs enumeration — fixing the index mismatch where the kernel enumerated a device userspace could not. Vendor drivers remain responsible for GPU command submission and their memory managers. The kernel reports capabilities obtained from probes; an unprobed or unsupported operation must fail or use its documented fallback. Several ioctl numbers and feature flags are reserved for future functionality and do not mean that the corresponding operation is implemented.

The Vulkan ICD is an optional, separate build component. Its presence does not mean a synthetic aggregate physical device exists. The Vulkan layer and ICD must be treated as distinct components. DMA-BUF import/export and peer transfers are device-pair dependent; host staging is the portable fallback where the userspace path supports it.

## CLI output and status contract

The diagnostic tools are meant to be read by people and by scripts, so two
things are fixed:

- **stdout carries only the requested output** — a GPU list, `--json`, a
  table. Informational logging goes to stderr, on every code path
  including the library's pre-initialisation fallback, which is the one
  the tools that print `Configuration loaded from ...` actually take.
- **SIGPIPE is ignored** by every tool, so `mvgal ... | head` exits 0
  instead of dying on signal 13 (shell status 141).

The tools also agree on what a degraded state means, so a script can rely
on the status:

| Tool | 0 | 1 | 2 |
|------|---|---|---|
| `mvgal status` | daemon running, kernel module loaded | daemon running, module absent (degraded) | daemon not running |
| `mvgal-compat` | fully operational | not operational | partially operational |
| `mvgal-hw-validate` | all checks passed | a check failed | — |
| `mvgal-workload` | workload passed | failed | — |
| `mvgal-dashboard --check` | display and daemon both up | no display | daemon not running |

`mvgal status` and `mvgal-status` now share the same three-tier exit code as
of v0.7.29: `0` = healthy, `1` = degraded (kernel module not loaded), `2` =
daemon down. Previously both always returned `1` on a Secure Boot machine
where the module could not load, making it impossible to distinguish a daemon
failure from a module-load failure via the shell.

`mvgal-compat` used to exit 0 while printing "Not operational", and
`mvgal-dashboard --check` printed "daemon not running" and then "OK" — the
two statements contradicted each other in one output.

`mvgal-config show-config` prints the **effective** configuration: the
parsed values with the built-in defaults applied, which is what the daemon
actually runs on. `mvgal-config show-config --raw` prints the literal
`/etc/mvgal/mvgal.conf` instead.

`mvgal-bench` does not measure GPU performance. It reports memory
bandwidth of `mmap`'d **host RAM** and a single-threaded **host CPU**
DAXPY; every figure is labelled with that hardware path, and `--metadata`
carries `hardware_path`, `mvgal_device_present` and `measures_gpu` so a
consumer can tell host figures from GPU figures without inferring it from
the tool name.

## Build topology

The primary build is CMake. Top-level options gate kernel, runtime, API, gaming, tools, Rust, tests and UI components. Meson is a separate build definition with its own smaller option set; Cargo builds the Rust workspace. A target may be omitted when its optional dependency is unavailable. See [Build Guide](BUILD.md) and the source `CMakeLists.txt` for the exact target graph.

## Related references

- [Codebase Map](CODEBASE.md) — source layout and subsystem ownership.
- [Status](STATUS.md) — version and verified limits.
- [API](API.md) — public interfaces; an API declaration does not establish backend support.
- [Hardware Compatibility](HARDWARE_COMPATIBILITY.md) — device discovery and capability reporting.
- [Scheduling Strategies](STRATEGIES.md) and [Memory Management](MEMORY.md) — policy and transfer boundaries.

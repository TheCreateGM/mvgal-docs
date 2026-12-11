---
tags: [mvgal, moc, index]
aliases: [MOC, Documentation Index, Home]
cssclasses: [moc]
mvgal_version: "0.7.53"
mvgal_verified: 2026-12-12
mvgal_role: index
---

# MVGAL Documentation — Map of Content

> [!info] Source version
> **MVGAL** — Multi-Vendor GPU Aggregation Layer for Linux.
> Source version **0.7.53**; the source changelog documents releases through **0.7.53**.
> Core architecture and status pages were reconciled against the source tree on **2026-12-12**.

Cross-vendor GPU discovery and integration components for Linux; operational support is capability-dependent.

## 🚀 Start Here

| Note | Purpose |
|------|---------|
| [[docs/QUICKSTART\|Quick Start]] | Get MVGAL running in 5 minutes |
| [[docs/INSTALL\|Installation]] | Full installation guide (COPR, Secure Boot, config) |
| [[docs/SECURE_BOOT\|Secure Boot & MOK]] | MOK enrollment for Secure Boot systems |
| [[docs/CHANGELOG\|Changelog]] | Release history through v0.7.53 |
| [[docs/STATUS\|Project Status]] | What is verified, and what is not |

## 📖 Reference

| Note | Purpose |
|------|---------|
| [[docs/ARCHITECTURE\|Architecture]] | System architecture overview |
| [[docs/CODEBASE\|Codebase Map]] | Directory map and subsystem ownership |
| [[docs/DESIGN\|Design Document]] | Design decisions, and which ones shipped |
| [[docs/API\|API Reference]] | Public C API reference (34 headers) |
| [[docs/MEMORY\|Memory Management]] | Transfer paths, allocation, and what is not implemented |
| [[docs/STRATEGIES\|Scheduling Strategies]] | The 13 public strategy identifiers |
| [[docs/POWER_MANAGEMENT\|Power Management]] | Power, DVFS, thermal |
| [[docs/HARDWARE_COMPATIBILITY\|Hardware Compatibility]] | Supported GPUs and platforms |
| [[docs/BUILD\|Build Guide]] | Build from source (CMake, Meson, Cargo, DKMS) |
| [[docs/TROUBLESHOOTING\|Troubleshooting]] | Common issues and fixes |
| [[docs/STEAM_INTEGRATION\|Steam/Proton]] | Steam integration, and what is dormant |

## 🔍 What's New in 0.7.53

> [!tip]
> The summary below follows the source changelog. For full details see [[docs/CHANGELOG|Changelog]].

**v0.7.53 is a media-placement release: the daemon answers media planning itself.** `mvgal media-plan` (CLI) and the `plan_media` JSON control method return codec/job GPU placement through `mvgald`. Because the planner (`src/userspace/media/`) is GPL-3.0-only and the daemon is MIT, the daemon never links it: `runtime/daemon/media_plan.{hpp,cpp}` executes the installed `mvgal-media` helper as a subprocess — argv built from closed-set, validated values, never a shell — and relays its plan on both protocols with identical results. A helper "no capable GPU" answer is a valid impossible plan, not a transport error; a missing helper is NOT_FOUND, a 10 s overrun TIMEOUT, and malformed helper output is a hard error. The native `'MVGL'` protocol carries the same query as `MEDIA_PLAN` (message 80, fixed `IpcMediaPlanRequest` → `IpcMediaPlanResponse`); weights ride an optional `IpcMediaPlanWeights` trailer so old peers keep working. Covered by `test_media_plan_ipc` (28 assertions including real-hardware relay agreement).

**Weighted split.** `mvgal-media plan --mode split --weights SPEC` (or `MVGAL_MEDIA_SPLIT_WEIGHTS`) applies relative operator weights — comma-separated `gpu<index>=<weight>` or `*=<weight>`, weights 1..1000, later entries override — instead of an equal division: one job is reserved per selected GPU and the rest are distributed by largest remainder in deterministic score order. `mvgal media-plan`/`plan_media` accept the same weights (grammar validated before the helper runs). Weights are a relative preference, never a throughput prediction; split shares are still not throughput-weighted.

**Toolchain builtins.** `exp2` and `log2` math builtins now work across the host interpreter, semantic/lowering paths, C backend, LLVM IR backend, PTX backend and SPIR-V backend.

## 🔍 What's New in 0.7.52

> [!tip]
> The summary below follows the source changelog. For full details see [[docs/CHANGELOG|Changelog]].

**v0.7.52 is a toolchain/language and scheduler-correctness release.** The `.mvg` language gained a real multi-paradigm host layer: immutable `let`, expression-bodied functions, `|>` pipelines, flat `struct` records with UFCS method syntax (`v.length()` → `length(v)`), declarative `select ... from gpus` queries and a tree-walking `@host` interpreter (`mvgalc run`). `.mvgt` tests with `expect = run` now execute assertions, including host-only modules that need no kernel entry point. The EBNF/semantics reference is `docs/MVGAL_LANGUAGE.md` in the source tree.

**Scheduler projections are now size-aware.** The daemon's throughput projection fits elapsed time against element count per GPU/API instead of blending measurements from different workload sizes with one EWMA (the old projection could over-estimate a 33M-element run by ~20x). Stencil projections use whole K-step totals, and a coverage guard refuses to extrapolate a sample more than one power-of-two away from the target. Verified on the three-GPU host: projected split 322–325 ms vs 403 ms measured; projected single 234–240 ms vs 296 ms measured.

**Toolchain/config correctness:** `check`/`ir`/`compile`/`build` now merge `struct`/global declarations and `@include` provenance everywhere; multi-input commands share one include-visit set; `sdk.*` keys resolve to documented tool paths inside the SDK root and missing tools are hard errors; `mvgalc ir` emits the `source` provenance record; and `shader.stage`, `shader.target`, `linker.strip`, `linker.dedup` and `platform.libdir` are enforced rather than silently ignored. Tools-only CMake configurations no longer fail to link `mvgal-media`.

**Media/VA-API hardening:** `test_gst_vaapi_route.sh` proves GStreamer `va` H.264 decode placement under `LD_PRELOAD` in both directions (forced onto an H.264-capable node decodes; forced onto the decode-incapable AMD node fails; auto completes). `vaapi_wrapper` now resolves real libva symbols by dlopening `libva.so.2`/`libva-drm.so.2` when `dlsym(RTLD_NEXT)` fails (GStreamer loads plugins `RTLD_LOCAL`). `test_dmabuf_timeline` adds ordered cross-vendor timeline-semaphore validation: AMD→Intel completes 8/8 rounds on the bench; NVIDIA/Mesa timeline-fd interop is rejected by the drivers. CUDA launch config now respects `cuFuncGetAttribute` max threads/block, and the Vulkan backend reads SPIR-V `OpExecutionMode LocalSize` for dispatch group counts.

## 🔍 What's New in 0.7.51

> [!tip]
> The summary below follows the source changelog. For full details see [[docs/CHANGELOG|Changelog]].

**v0.7.51 lands the `mvgalc` custom toolchain and the media placement stack.** `src/toolchain/` is a C++20 compiler (`mvgalc`) for the `.mvg*` family: parser, semantic analysis, IR, lowering, and PTX/cubin/fatbin, LLVM IR/AMDGPU, SPIR-V/GEN, OpenCL C and MUSA backends, with strict schemas for all 33 `.mvgal-*` configuration extensions and device probing/weighted planning. Source docs: `MVGALC.md`, `MVGAL_LANGUAGE.md`, `MVGAL_CONFIG.md`, `MVGAL_PIPELINE.md`, `MVGAL_BACKENDS.md`, `MVGAL_EXTENDING.md`.

**Media placement is real, not aspirational.** `include/mvgal/mvgal_media.h` + `src/userspace/media/` probe VA-API profiles/entrypoints per DRM render node and sysfs display topology; the planner filters by codec/direction, honours exclusion masks and score ceilings, breaks ties deterministically and reports impossible requests with a reason. `mvgal-media` (`list`, `plan`, `--json`, `--mode split`, `--exclude`, `--max-score`, `--width/--height`) exits 0/1/2 for placement found / no capable GPU / usage-or-probe error. `libmvgal_vaapi.so` routes `vaGetDisplayDRM()` to the selected node (`MVGAL_VAAPI_TARGET=auto|decode|encode|index:N|node:PATH`; `MVGAL_VAAPI_ROUTE=0` keeps the app node). Operator overrides are grant-only via `MVGAL_MEDIA_OPERATOR_CAPS` / `mvgal_media_apply_operator_caps()`.

**Honest limits recorded:** there is no unified VA-API device, one stream is not split across GPUs, VA surfaces do not move between vendors, only the DRM display path is intercepted, NVENC is not routed, and split shares are round-robin rather than throughput-weighted. OBS/GStreamer routing beyond the tested FFmpeg/GStreamer `va` paths is not claimed.

## 🔍 What's New in 0.7.50

> [!tip]
> The summary below follows the source changelog. For full details see [[docs/CHANGELOG|Changelog]].

**v0.7.50 closes the data-parallel gap and puts frame pacing on the real presentation path.** The **stencil** primitive (`mvgal_stencil.h`/`.c`) implements 1-D stencils of radius ≤ 8 with ZERO/CLAMP/WRAP boundaries and explicit halo exchange — the first primitive whose chunk boundaries need values produced on a neighbouring GPU. Every backend honours the same contract (`AUTO_STENCIL_1D`, `OPENCL_STENCIL_KERNEL`, `VULKAN_STENCIL_COMPUTE`, `CUDA_STENCIL_KERNEL`) with ghost cells resident on-device between steps; `mvgal-exec --op stencil --iterations N --coeff A,B,C --boundary …` is the client, and `test_stencil`/`test_stencil_dispatch` verified max absolute error 0 on the three-GPU host. The **prefix-scan** primitive (`mvgal_scan.h`/`.c`) adds the standard three-phase distributed scan with inclusive/exclusive modes (`test_prefix_scan`, 1238 assertions).

**Frame pacing is live.** The Vulkan layer now intercepts `vkQueuePresentKHR`: with `MVGAL_FRAME_PACING=1` each present is held on a refresh-aligned slot before forwarding — refresh from `MVGAL_REFRESH_HZ`, else the connected DRM mode (libdrm), else 60 Hz. The pacer gained the synchronous `mvgal_fp_acquire_slot()` API, its async-path collapsed-deadline bug was fixed, and it is now a static library shared by daemon and layer (`test_frame_pacer`, `test_vulkan_present_pacing`).

**New operations and tooling:** `mvgal restore-power-limits` (IPC 66) restores driver-default power caps; `mvgal-caps` indexes devices by DRM card number; `scripts/mvgal_sbom.py` audits per-file SPDX headers and emits CycloneDX 1.5/SPDX 2.3 SBOMs shipped at `share/mvgal/sbom/mvgal.cdx.json`; `scripts/mvgal-dist.sh` builds the deterministic, self-checking release tarball; `bindings_protocol_conformance` statically guards the JSON-protocol ABI the bindings hard-code.

**Fixes:** Go `go.mod` restored (`.gitignore`'s `*.mod` kbuild rule had swallowed it); RPM spec/Arch PKGBUILD now build from source archives (`%setup` name fixed, `package()` via `cmake --install`); the daemon's 10 ms-per-empty-read IPC throttle is gone (~110 ms → ~7 ms per stencil step); GPU enumeration is sorted by DRM card so `list-gpus` indices match the daemon; the layer manifest's `library_path` is templated so tests exercise the build under test; power-curve caps clamp to the driver-published range and disabling capping restores defaults; `%post` removes stale `mvgal_icd.json` from every loader-scanned directory.

## 🔍 What's New in 0.7.49

> [!tip]
> The summary below follows the source changelog. For full details see [[docs/CHANGELOG|Changelog]].

**v0.7.49 is a verification-and-correctness release on the three-vendor bench.** The new `mvgal-microbench` tool measures real cross-GPU bandwidth, latency and fence sync over the library's transfer paths — and it is what exposed a DMA-BUF GPU→GPU copy corruption (short splice transfers reported success, leaving stale destination tails; both loops now transfer exactly `size` bytes or fall back to staged copy). First measured numbers are in the source's `docs/BENCHMARKS.md`: 4.4–5.3 GiB/s on the measured-PASS DMA-BUF pairs, 10–12 GiB/s host-staged, 61 ns fence round trip.

**The bindings are verified now.** `bindings_smoke` runs each binding's own client against a live daemon: python, go and rust pass; **ruby and java were ported** from the never-implemented `MVGA` framing to the `'MVGJ'` JSON protocol, and Node.js got a pure-JS client (`bindings/nodejs/mvgal.js`) — all verified live. The seven bindings still on legacy framing are honestly marked non-functional in the new `bindings/README.md`. `mvgal-caps` gained `display: active|inactive|unknown` per device with sysfs evidence.

**Consumer packaging and config truth landed.** `find_package(MVGAL)` exports `MVGAL::mvgal_core` (verified with a downstream CMake project); Conan 2 (`conan create` verified) and Bazel bzlmod (`bazel build //:mvgal`, bazel 9.3.3) integrations are checked in; the 32-bit library build is verified; `scripts/mvgal_ci.py` provides stdlib-only `report`/`test` CI drivers; and `docs/CONFIGURATION.md` was rewritten as the reference for all ~70 `MVGAL_*` variables actually read — `MVGAL_THERMAL_AWARE`, `MVGAL_POWER_AWARE` and `MVGAL_REPLICATE_THRESHOLD` now genuinely override config files, the C load balancer's `power_aware` flag has a real penalty, and the daemon's `scoreGpu` gained an NVML/hwmon-backed power factor.

**New hardware-facing tests:** ctest `proton_smoke` builds a Win32 Vulkan compute app (MinGW, 64- and 32-bit) and runs it under Proton Experimental — layer interception, CPU-verified dispatch on all three vendors, NTSYNC coexistence and the WoW64 path all pass (8/8 sub-checks); `cuda_compute_smoke` verifies the CUDA LD_PRELOAD wrapper against a real nvcc binary; and the `AUTO_REDUCE_SUM` contract runs device-side tree reductions on OpenCL/Vulkan/CUDA with CPU-validated totals.

**Correctness fixes:** kernel `MVGAL_IOC_GET_CAPS` now publishes `p2p_matrix` (previously all NONE); Vulkan reduce gained the missing inter-dispatch barrier; NVIDIA descriptor writes are zero-initialized (fixes a `vkUpdateDescriptorSets` crash); `clReleaseEvent` use-after-free and a Vulkan layout-validation error fixed; eleven declared-but-unbuilt `mvgal_coherency_*` functions now exist in CMake/Meson; `mvgal_power_curve_set_profile`/`mvgal_psu_get_status` implemented and `power_curve.c` (which bypassed the power manager) removed; DXVK/VKD3D bridges fail honestly on `dlopen` failure; `WITH_VULKAN` defaults correctly; `mvgal-exec` reports the resolved op. GCC/Clang builds are warning-free.

## 🔍 What's New in 0.7.48

> [!tip]
> The summary below follows the source changelog. For full details see [[docs/CHANGELOG|Changelog]].

**v0.7.48 turns the spec's power *control* surfaces into real, hardware-verified paths.** Fan control (`mvgal set-fan-control`/`set-fan-speed`/`set-fan-curve`/`set-fan-profile`, `fan-status`, IPC 54–57) drives hwmon `pwm1`/`pwm1_enable`/`pwm1_policy` per GPU and only takes `pwm1_enable` ownership on explicit opt-in — the old build wrote `pwm1` every poll regardless of mode. Voltage offsets (`set-voltage-offset`, IPC 58–59) implement amdgpu `pp_od_clk_voltage` with read-verify; no bench GPU exposes it, so that branch is unit-tested only. PCI runtime-PM parking (`mvgal park`/`unpark`/`park-status`/`set-pci-runtime-pm`, IPC 64–65) reports "parked" only from the kernel's `power_state`. Every request returns an explicit outcome (`verified`/`written-unverified`/`refused`/`no-hardware-path`/`not-managed`/`bad-argument`). A system-wide **PSU power-budget manager** allocates `capacity × (100 − margin) − reserve` across GPUs by weighted water-filling with slew-limited increases and read-back-verified cap writes.

**The daemon now speaks JSON.** A second protocol (`'MVGJ'`) shares the socket with the native `'MVGL'` binary protocol — same 28-byte frame, UTF-8 JSON payload, magic chosen per connection — giving language bindings 17 methods with no struct layouts to reproduce. Go, Rust and Python bindings were ported and verified on the live three-vendor daemon; before this, none of the thirteen bindings could talk to the daemon at all. Native IPC `version` is now `2` and enforced; the IPC `vendor` field carries real PCI vendor ids.

**Cross-API dispatch (`api=AUTO`)** resolves each chunk of one workload to the best-measured backend per GPU — OpenCL C / OpenCL-environment SPIR-V, Vulkan SPIR-V, or CUDA PTX — and reports the resolution per chunk. `mvgal-run --auto` accepts combinable `--kernel`/`--spirv`/`--ptx` forms over the new v2 `SUBMIT_KERNEL` payload. On the bench, chunks landed on OpenCL (NVIDIA), Vulkan (Intel) and OpenCL (AMD) with a pooled result matching the single-GPU reference exactly.

**A kernel NULL dereference that killed the daemon on any allocation request is fixed** — the module never initialised its memory manager, so the allocation ioctl called `kmem_cache_alloc()` on a NULL cache; `mvgal_init()` now initialises memory/scheduler/sync, the ioctl returns `-ENODEV` when absent, and the daemon checks module feature bits before allocating. The library's DMA-BUF P2P label now requires a measured PASS in the same pair table the daemon consults. Compat plumbing landed (WoW64 fs-redir service, DLL shim registry — unconnected to Wine), meson was resynced with CMake, and the dead legacy ICD enumerator was deleted.

## 🔍 What's New in 0.7.47

> [!tip]
> The summary below follows the source changelog. For full details see [[docs/CHANGELOG|Changelog]].

**v0.7.47 pools user-supplied kernels across GPUs and adds per-device capability reporting.** The daemon accepts an OpenCL C program over IPC (`SUBMIT_KERNEL`), compiles it per device, splits the element range by measured per-GPU throughput weights (EWMA in `runtime/daemon/partition_plan.hpp`), and validates pooled-vs-single results element-wise; `mvgal-run` is the client, with `--verify`, `--reduce`, `--input-a`/`--input-b`, and SPIR-V (`--spirv`, Vulkan) / PTX (`--ptx`, CUDA) forms of the same contract. On the three-vendor bench pooled OpenCL measured 1.14x–1.49x over best-single at 1M–33M elements.

**The daemon now handles hotplug and dedupes correctly.** `DeviceRegistry` polls sysfs liveness every 100 ms, drops vanished GPUs, reindexes and re-pools on a 1 s rescan, and scheduler selection requires `isAvailable()`; `enumeratePciDevices()` canonicalises PCI paths so identical cards are no longer registered twice (a three-GPU host previously pooled six devices). Cross-GPU DMA-BUF attempts consult a measured per-pair table (`dmabuf_pair_table.hpp`, `/etc/mvgal/dmabuf_pairs.conf`) written by the new `test_dmabuf_pairs` ctest — on the 2026-11-21 bench only AMD-RADV-as-exporter pairs passed real cross-vendor dma-buf round trips.

**`mvgal-caps` reports which device reaches which API.** Read-only and unprivileged, it reports Vulkan/OpenCL/CUDA/VA-API per PCI device with `status`/`source`/`reason` provenance (`VK_EXT_pci_bus_info`, `cl_khr_pci_bus_info`/`CL_DEVICE_TOPOLOGY_AMD`, `cuDeviceGetAttribute`, render nodes), `--json` schema `mvgal-caps` v1, and `--no-probe --sysfs DIR` fixture mode.

**CCL is real now.** The SHM transport uses one POSIX shared-memory segment with per-pair channels, sequence/ack flow control and timeouts; ring/tree all-reduce, all-gather, broadcast, reduce-scatter, barrier and async requests are covered by `test_ccl`. DMA-BUF/NVLink transport IDs honestly return `MVGAL_CCL_ERR_NOT_SUPPORTED`.

**Shader backends hardened.** The Intel SPIR-V→GEN plugin builds again (root `CMAKE_MODULE_PATH` fix; default ocloc target `dg2`, was `skl`), both backends zero outputs before validation (use-after-free fix), and the AMD backend's `system()` command construction — a command-injection path via caller-supplied target triples — is now fork/execv argv. RPM `%files` covers `mvgal-cli` and conditional shader plugins.

## 🔍 What's New in 0.7.46

> [!tip]
> The summary below follows the source changelog. For full details see [[docs/CHANGELOG|Changelog]].

**v0.7.46 wires power management end to end and adds CLI diagnostics.** The `[power]` `power_curve_profile` key (`silent|balanced|performance|custom`) is now parsed by the daemon's `applyPowerConfig()` — previously the pkexec helper persisted it but nothing read it. An explicit `power_curve` list still takes precedence. New `mvgal` subcommands persist `[power]` keys through the helper's generic `set-config` action: `set-power-curve`, `set-power-limit`, `psu-config`, `psu-headroom`. New diagnostics: `mvgal doctor [--json]` (delegates to `mvgal-doctor`), `mvgal verify` (end-to-end self-check including an optional Vulkan dispatch smoke test), and `mvgal test` (delegates to `mvgal-hw-validate`).

**v0.7.46 also removes phantom power telemetry.** `PowerManager::readTemperature()`, `readPowerDraw()`, `readFanSpeed()`, `writePowerLimit()` and `writeFrequency()` no longer return fabricated values (50 °C, 100 W, 0 RPM, unconditional success) when no vendor interface is present — callers keep their last known readings — and the fixed per-state NVML wattage writes (250/150/50/20 W) that ignored the card's actual rating are gone.

**v0.7.45 lands a real Vulkan compute backend.** `runtime/daemon/vulkan_backend.cpp` creates a `VkDevice` per PCI-BDF-matched `VkPhysicalDevice`, compiles an embedded SPIR-V reference kernel, stages inputs through host-visible `VkDeviceMemory`, submits to a compute queue, waits on a `VkFence`, and CPU-validates the mapped output — the same contract as the OpenCL/CUDA backends. Validated on AMD RADV (RX 6400), NVIDIA proprietary (RTX 3050) and Intel Mesa (Arc A380), including element-range partitioning across GPUs. A new `daemon_dispatch` ctest (`src/tests/tests/test_daemon_dispatch.sh`) starts `mvgald` on an isolated socket and submits the reference workload through OpenCL, CUDA and Vulkan via `mvgal-exec`; `mvgal-exec --api vulkan` was added. The backend now uses real `vulkan/vulkan.h` types at compile time (runtime entry points still resolved via dlopen), fixing undersized-struct crashes inside `libvulkan_intel`/`libnvidia-glcore`, and PCI matching uses `vkGetPhysicalDeviceProperties2` with all-zero BDFs from software rasterizers filtered out.

## 🔍 What's New in 0.7.43

> [!tip]
> The summary below follows the source changelog. For full details see [[docs/CHANGELOG|Changelog]].

**v0.7.43 adds a daemon execution-backend seam and diagnostic tools.** The daemon now routes workload requests through a common backend interface, with OpenCL and mock implementations, and its scheduler is wired through IPC and D-Bus. `mvgal-exec` exercises workload submission through that path; `mvgal-doctor` gathers system, device, runtime, permission, and backend diagnostics. Mock execution is for exercising software paths and does not establish physical GPU execution.

**v0.7.42 hardens teardown and unload reporting.** Thermal and DVFS workers synchronize re-arming with stop; module-unload checks detect wedged modules across the shared inventory, avoid forced removal, and bound the polkit wait. Status tools now provide daemon-down diagnostics and identify wedged modules.

**v0.7.41 fixes DKMS placement.** Rebuilt `mvgal_ntsync` now uses the same DRM module destination claimed by the RPM.

## 🔍 What's New in 0.7.38

> [!tip]
> The summary below follows the source changelog. For full details see [[docs/CHANGELOG|Changelog]].

**v0.7.38 closes the last distribution-portability gap in the Vulkan layer.**
On openEuler 22.03 — which ships Vulkan 1.2 headers — the command-DAG emitter
did not compile: `VkDependencyInfo` was an unknown type and
`PFN_vkCmdPipelineBarrier2` undeclared. `include/mvgal/mvgal_cmd_dag.h` now
defines `MVGAL_HAVE_SYNC2` from `VK_VERSION_1_3` / `VK_KHR_synchronization2`,
stores a barrier payload as an opaque handle, and gates the lowering helpers
and the `vkCmdPipelineBarrier2` slot behind it. A recorded sync2 barrier on
such a build now reports `VK_ERROR_FEATURE_NOT_PRESENT` with an explanatory
log instead of being silently dropped. Vulkan 1.3 builds are unchanged,
including runtime lowering to `vkCmdPipelineBarrier`.

**The 0.7.33 → 0.7.37 releases are the ones that fixed the 0.7.32 test report.**
Every tool now shares `tools/mvgal_device_state.h`, which really opens
`/dev/mvgal0` and reports not-loaded / wedged / loaded-but-unusable / OK
instead of trusting `stat()` (C2, M6), so `mvgal-hw-validate`, `mvgal-probe`,
`mvgal-info`, `mvgal-status` and the daemon can no longer disagree about the
same node (H1, M1). The kernel-module wedge itself (C1) was an idle-gate sweep
that re-queued itself unconditionally, so `cancel_delayed_work_sync()` never
returned during teardown and `mvgal` stayed in `MODULE_STATE_GOING` with
refcount −1 and `/dev/mvgal0` unopenable (ENXIO) until reboot; `unload-module`
now detects that state up front and says a reboot is required (H4). Strategy
changes now reach a running daemon: `mvgal set-strategy` and `mvgal-config`
reload it after saving and say whether the change is live (H2), `--force` is
documented in `--help` and the man page and emits the same single-GPU fallback
warning as `mvgal-config -f` (H3), and `mvgal set-strategy --help` exists.
`show-stats` prints a `Daemon: NOT RUNNING` banner and exits 2 instead of a
zeroed table (M3), `mvgal-status --once` returns the documented exit 2 (M2),
`mvgal restart` on a stopped daemon says it started it (M5), `set-strategy
custom` warns when the script is missing and notes the shipped stub is a
no-op (M4), the Vulkan ICD is one line — `available, not registered (opt-in)`
(M7) — benchmark help no longer claims a daemon is required (L1), bash/zsh/fish
completions ship (L2), internal engineering docs are excluded from the RPM
(L3), dashes are ASCII (L4), `Also see:` lists the companion tools (L5), and
JSON output is clean (L6). The release also added shader intermediate-format
detection and routing for SPIR-V, PTX, cubin, fatbin, hsaco, LLVM IR/bitcode,
assembly and Intel GEN.

**Packaging work landed alongside.** COPR build **#11253985** is green on 56
chroots, including openSUSE Leap 16.0 and Tumbleweed, Mageia 9 and 10, and
openEuler 22.03 and 24.03 on both x86_64 and aarch64. Getting there required
an `__has_include(<drm/drm.h>)` fallback with local `_IOC` macros in
`runtime/daemon/kernel_ioctl_types.hpp`, `cmake_build`/`cmake_install`
fallbacks plus a `CMakeCache.txt` dispatch for chroots whose rpm macros expect
a build directory CMake never created, a local `VK_API_VERSION_1_3` for
Vulkan 1.2 headers, an aarch64-correct pause in `mvgal_ccl_transport.c`, and a
`MODULE_IMPORT_NS()` fix that makes the `.modinfo` dma-buf record identical
across kernel releases.

## 🔍 What's New in 0.7.32

**v0.7.32 fixes seven issues from the 0.7.31 test report.** The headline fix is
`mvgal unload-module`, which always failed because the core `mvgal` module has
hard dependents (the vendor shims and `mvgal_ntsync`) that were never removed
first — `modprobe -r mvgal` cannot remove a module with dependents. It now
routes through the pkexec helper, which unloads in reverse dependency order
and names the blocker if one holds a reference. Other fixes: `mvgal-bench --json`
produced invalid JSON in the compute and memory-bandwidth suites (missing comma
after `measurement_note`); `mvgal set-strategy` suggested `--force` but did not
implement it; the shipped config used `round_robin` as the default strategy on
single-GPU installs (now `single`); `mvgal -c <unreadable> show-config` exited
0 (now 1); `mvgal-probe` reported zeros for PCIe generation, link width, BAR
sizes and subsystem ID; `mvgal-gui` hung forever with no display (now fails
fast); `set-power-curve` is gated behind `--experimental`; and `mvgal-enum`
prints actionable guidance for blacklisted GPUs like the MTT S30.

## 🔍 What's New in 0.7.31

> [!tip]
> The summary below follows the source changelog. For full details see [[docs/CHANGELOG|Changelog]].

**v0.7.31 is a field-report-driven correctness release** addressing the 0.7.30 test report on a single-GPU Secure Boot host (Fedora 43, kernel 7.2.13-200.fc44.x86_64, Intel UHD Graphics 770, plus a blacklisted MTT S30). COPR build #11229933 succeeded on `fedora-43-x86_64`. Key fixes:

- **C1: GPU index mismatch corrected** — the kernel module now includes `PCI_CLASS_DISPLAY_OTHER` (0x0380) so Intel integrated GPUs are found alongside discrete cards, and skips display-class PCI devices whose native driver is not bound (blacklisted MTT S30), so kernel and userspace enumeration agree on which GPUs exist and their indices. The Intel PCI ID `0x4680` comment is corrected from "DG2" to "UHD Graphics 770 (Alder Lake)".
- **C2: MTT backend compile guard fixed** — `mvgal_mtt.c` now checks `MVGAL_FULL_STACK` (the real compile-time guard from `Kbuild` ccflags) instead of the non-existent `CONFIG_MVGal_MTT` typo, so MTT GPUs are probed when the vendor module is built. The `find_module()` calls — removed from the kernel symbol table in 7.x — are replaced by a `/proc/modules` read.
- **C3: udev permissions corrected** — udev rules and the pkexec helper now set `GROUP="mvgal"` and `MODE="0660"` (were `GROUP="video"` and `MODE="0666"`), so users in the `mvgal` group can access `/dev/mvgal0` and `/dev/mvgal_ntsync`.
- **H1: Blacklisted GPU visibility** — `mvgal-enum` and `mvgal list-gpus` now scan PCI for display-class GPUs with no DRM node and warn about present-but-unusable devices instead of silently omitting them.
- **H2: Start degraded mode check** — `mvgal start` now checks for `/sys/module/mvgal` after launching the daemon and prints a degraded-mode warning if the kernel module is absent or failed to load.

## 🔍 What's New in 0.7.30

> [!tip]
> The summary below follows the source changelog. For full details see [[docs/CHANGELOG|Changelog]].

**v0.7.30 is a field-report-driven correctness and packaging release** addressing the 0.7.30 test report on a single-GPU Secure Boot host (Fedora 44, kernel 7.2.12-200.fc44.x86_64, Intel UHD Graphics 770). Multi-GPU aggregation could not be exercised (single GPU), and the kernel module path stays unavailable under Secure Boot until the MOK is enrolled (see [SECURE_BOOT.md](docs/SECURE_BOOT.md)). COPR build #11217288 succeeded on all 18 enabled chroots. Key fixes:

- **Vulkan ICD opt-in no longer breaks all Vulkan** — `mvgal-vulkan-env.sh` no longer forces `VK_ICD_FILENAMES`/`VK_DRIVER_FILES` to *only* the MVGAL ICD (which reports zero devices when the kernel module is absent); `MVGAL_ICD_ONLY=0` by default preserves vendor ICDs, the duplicate `MVGAL_VULKAN_ENABLE` export and stale `VK_LAYER_PATH` are normalised, and `MVGAL_PREFIX` defaults to `/usr`.
- **OpenCL ICD steps aside when the kernel module is absent** — `libmvgal_opencl.so` reports 0 platforms instead of a half-working platform whose context creation fails.
- **GUI dashboard status cards refresh on startup** — `MainWindow` auto-refreshes via a single-shot `QTimer` so the cards no longer stay "Checking…".
- **Benchmark caveats everywhere** — `mvgal-bench compute` and other single-suite paths now print the "What is actually measured" caveat block in the same form as `all`, so host-proxy vs. GPU figures are unambiguous.
- **Standardised exit codes** — usage/error paths exit `2` across tools; the contract is documented in the man pages.
- **Config log lines are DEBUG-only** — gated behind `--verbose`, so unstripped CLI output no longer falls through to stderr before `mvgal_log_init`.
- **Install-time cleanup and metadata** — `%post` removes leftover `/etc/OpenCL/vendors/mvgal.icd.disabled`; man pages were added for `mvgal-gui`, `mvgal-dashboard`, `mvgal-load`, `mvgal-unload`, `mvgal-workload`, `mvgal-probe`; and `mvgal-daemon.preset` (disabled) documents that `%post` enables the unit on first install.

## 🔍 What's New in 0.7.29

> [!tip]
> The summary below follows the source changelog. For full details see [[docs/CHANGELOG|Changelog]].

**v0.7.29 is a test-report-driven correctness release** addressing 15 issues from the v0.7.28 field validation on a single-GPU Secure Boot host (Fedora 44, kernel 7.2.11, Intel UHD 770). Key fixes:

- **Vulkan layer env var corrected** — `mvgal --help` and all Steam/compat scripts now use `MVGAL_VULKAN_ENABLE=1` instead of the wrong `VK_LAYER_MVGAL=1` / `ENABLE_MVGAL=1` that the manifest never checked.
- **`/etc/mvgal` security hardened** — config dir is now explicitly `0755 root:root` in the RPM (was `0775 group:mvgal`), closing a privilege-escalation path via `custom_strategy.lua`.
- **Three-tier status exit codes** — `mvgal status` and `mvgal-status` now return `0` (healthy), `1` (degraded — module absent), or `2` (daemon down), replacing the always-`1` behaviour on Secure Boot machines.
- **Benchmark commands fixed** — `mvgal benchmark`/`bench-*` now forward `mvgal-bench` output instead of suppressing it and printing "No workload data".
- **set-strategy validation** — multi-GPU strategies are refused on single-GPU machines, matching `mvgal-config`.
- **Config path validation** — `-c/--config` rejects paths outside `/etc/mvgal/`, mirroring the pkexec helper's safety check.
- **OpenCL ICD park** — parked manifest moved to `/usr/lib/mvgal/mvgal.icd.parked`, out of the loader's scan directory.
- **Workload device de-duplication** — `mvgal-workload` skips the MVGAL aggregating ICD platform.
- **Probe error demotion** — `mvgal-probe` logs `/dev/mvgal0` open failure as a notice, not a scary error.
- **`listen_addr` default** — changed to `127.0.0.1` (loopback only).

**v0.7.28 is a correctness and packaging release, validated on the physical
three-vendor bench (AMD Navi 24 + NVIDIA RTX 3050 + Intel Arc A380).** The
CUDA shim now reports the native driver's device count instead of the MVGAL
GPU count, and maps CUDA ordinals to MVGAL GPUs by PCI BDF instead of
modulo — the old mapping attributed CUDA device 0 (RTX 3050) to MVGAL GPU 0
(Intel Arc). The `-1` sentinel is rejected before context creation,
allocation and launch (the old `mvgal_gpu < gpu_count` guard was true for
`-1`), kernel launches are restricted to eligible GPUs, and
`MVGAL_CUDA_DEBUG=1` now raises the log level so the attribution line is
visible. A new `test_cuda_multidevice` integration harness brings ctest to
27/27 (4.73 s). The release also adds a Windows cross-compilation packaging
pipeline (NSIS and WiX installers built from `Jenkinsfile.windows`), and the
RPM ships a `systemd-sysusers` fragment (`g mvgal - -`) so the `mvgal`
group is declared before dependency resolution — fixing `dnf install`
failing with `nothing provides group(mvgal)`. In the source documentation,
SPEC_COMPLIANCE findings 4 and 5 are resolved and finding 6 has its first
physical evidence.

**v0.7.27 fixes three hardware-detection and reporting defects that made
valid hardware look missing or report no stats.** The Vulkan ICD filename
check did not match Fedora's `radeon_icd.x86_64.json`, so AMD GPUs were
reported as having no Vulkan driver, and the AMD shader-backend probe
pointed at mesa's software rasterizer (`libvulkan_lvp.so`) instead of
RADV's `libvulkan_radeon.so`. The WoW64 layer check only looked in
`/usr/lib`, so a correctly installed multilib Fedora package reported
"not built". And `mvgal-info` left NVIDIA temperature and utilization at
their `-1` sentinel, because the proprietary driver exposes no hwmon
source — it now fills those fields from NVML, only where sysfs left them
empty, and never fabricates a value.

**v0.7.26 is a packaging release; runtime behaviour is unchanged.** The
RPM files list now always includes `mvgal-workload`, which the build
produces whenever CMake finds OpenCL — the previous conditional listing
made a Fedora build that found OpenCL fail in `%install` with an
"installed but unpackaged" error. The AppImage dependency self-check now
resolves `not found` entries and verifies against the staged `usr/lib`,
and the application icons are normalized to 256×256, which the Flatpak,
RPM and AppImage exports require.

**v0.7.25 fixed a defect that made the modules unloadable, and the
documented Secure Boot recovery could not have repaired them.** The
modules were compressed with `xz -9e`, producing a CRC64 xz stream that
the kernel's decoder rejects, so they failed at *decompression* — before
the signature was examined. Enrolling the MOK correctly still left the
system broken, and the journal pointed at a signature problem that was
not the cause. The release also closed the reload path (the daemon had
chowned systemd's `RuntimeDirectory`, and SIGHUP was handled by a branch
that did not exist), and fixed the tools' reporting: the Vulkan probe
called a staged manifest "ACTIVE", the D-Bus methods were registered
without `SD_BUS_VTABLE_UNPRIVILEGED` so sd-bus refused every non-root
call, and a multi-GPU strategy was accepted on a single-GPU host.

**v0.7.24 is an audit and validation-path release.** It fixes daemon device-node
access and D-Bus name conflict reporting, corrects PCIe/NUMA/class-code
discovery, repairs sysfs and kernel resource-lifetime issues, separates shared
system memory from dedicated VRAM, and fixes power caps that were silently
overwritten. It adds `mvgal-workload`, a host-staged OpenCL workload gate that
checks execution against a CPU reference and requires two distinct vendors.
The source changelog records a remaining clean-boot hardware check for a PCI
enumeration fix. See [[docs/STATUS|Status]] for implementation and validation
boundaries.

## ⚠️ Read Before Relying on a Feature

The following implementation limits were checked against the 0.7.53 source
tree on **2026-12-12**. Build presence and API declarations do not prove device
execution support.

| Area | Current boundary | Page |
|------|------------------|------|
| Vendor GPU submission and VRAM allocation | Native drivers own those paths; current vendor adapters report unsupported operations | [[docs/MEMORY\|Memory]] |
| Frame pacing | Since v0.7.50 the Vulkan layer intercepts `vkQueuePresentKHR` and paces presents when `MVGAL_FRAME_PACING=1`; it is a software refresh-aligned interval, not a hardware vblank wait | [[docs/STEAM_INTEGRATION\|Steam]] |
| Compatibility bridges | `compat/steam/` and the other bridge dirs still have no `CMakeLists.txt`; since v0.7.48 `compat/wow64/` (fs-redir service) and `compat/windows/` (DLL shim) build only under `MVGAL_ENABLE_FULL_STACK` and are not connected to Wine/Proton | [[docs/STEAM_INTEGRATION\|Steam]] |

## 🗂️ All Notes

```dataview
TABLE WITHOUT ID
  file.link AS "Note",
  mvgal_role AS "Role",
  mvgal_verified AS "Verified"
FROM "docs"
WHERE file.name != "CHANGELOG"
SORT file.name ASC
```

## 🏷️ Tags

```dataview
LIST
FROM #mvgal
SORT file.name ASC
```

---
*Obsidian vault — plugins in use: Dataview (queries above), Tag Wrangler (tag discipline), Obsidian Git (sync), Templater, Linter. Published site is generated by `tools/generate_site.py`, which resolves wikilinks, renders callouts, and precomputes these Dataview queries at build time.*

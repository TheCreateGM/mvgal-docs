---
tags: [mvgal, status, reference]
aliases: [Project Status, Status]
mvgal_version: "0.7.53"
mvgal_verified: 2026-12-12
mvgal_role: reference
mvgal_order: 5
---

# MVGAL Project Status

## Source version

The source repository reports **0.7.53** in CMake, Cargo, Meson, Conan and the generated public version header. The source changelog has entries through **0.7.53**. This documentation snapshot was reconciled against that source on 2026-12-12. Package publication and physical hardware validation are separate questions; a successful build or installed artifact does not establish runtime support.

## v0.7.53 daemon media planning and weighted-split updates

v0.7.53 puts media placement behind the daemon. `mvgal media-plan` (CLI) and the JSON control method `plan_media` answer "which GPU should this codec/job use" through `mvgald`, relaying the plan the GPL `mvgal-media` helper produces. The licence boundary is preserved by a process boundary, not a link: `runtime/daemon/media_plan.{hpp,cpp}` executes the installed helper with argv built from closed-set, validated values (never a shell), located via `MVGAL_MEDIA_HELPER`, beside the daemon binary, dev-build siblings, then `$PATH`. A helper "no capable GPU" answer (exit 1) is a valid impossible plan, not a transport error; a missing helper is NOT_FOUND, a 10 s overrun is TIMEOUT, and malformed helper output is a hard error so a broken tool can never fabricate a placement. The native `'MVGL'` protocol carries the same query as `MEDIA_PLAN` (message 80, fixed `IpcMediaPlanRequest` → `IpcMediaPlanResponse`, optional `IpcMediaPlanWeights` trailer for split weights). Covered by `test_media_plan_ipc` (28 assertions, including real-hardware relay agreement); protocol documented in source `docs/IPC_PROTOCOL.md`.

**Weighted split** is the second half of the release: `mvgal-media plan --mode split --weights SPEC` (or `MVGAL_MEDIA_SPLIT_WEIGHTS`) and the matching `--weights` on `mvgal media-plan` / `plan_media` `weights` apply relative operator weights — comma-separated `gpu<index>=<weight>` or `*=<weight>`, weights 1..1000, later entries override — instead of an equal division. One job is reserved per selected GPU and the rest are distributed by largest remainder in deterministic score order; the plan reason is tagged operator-sourced with a `weighted` suffix. Weights are a relative preference, never a throughput prediction, and split shares remain throughput-unweighted. The toolchain gained `exp2`/`log2` math builtins across the host interpreter, semantic/lowering, C, LLVM IR, PTX and SPIR-V backends. Source test evidence for 2026-12-11/12 (`build_agent`, same three-vendor host): CTest **81 tests: 80 passed, 1 skipped (`hotplug_real`) / 0 failed**, and `media_plan_ipc` **19 pass / 0 fail** including daemon-vs-direct `mvgal-media plan --json` agreement on real hardware; the SBOM check confirms the MIT/GPL boundary held. See [Changelog](CHANGELOG.md) § v0.7.53.

## v0.7.52 toolchain/language and scheduler-correctness updates

v0.7.52 extends the `.mvg` language into a real multi-paradigm host layer without pretending to be a general-purpose OO runtime: immutable `let`, expression-bodied functions, `|>` pipelines, flat `struct` records with uniform-function-call method syntax, declarative `select ... from gpus` queries and a tree-walking `@host` interpreter (`mvgalc run`). `.mvgt` tests with `expect = run` now execute assertions, including host-only modules that need no kernel entry point; the normative EBNF/semantics reference is source `docs/MVGAL_LANGUAGE.md`. The daemon's throughput projection is now size-aware: it fits elapsed time against element count per GPU/API instead of blending measurements from different workload sizes, uses whole K-step stencil totals, and refuses to extrapolate a sample more than one power-of-two away from the target. On the three-GPU bench the re-measure projected 322–325 ms split vs 403 ms measured and 234–240 ms single vs 296 ms measured.

The same release fixes toolchain correctness (`struct`/global/include-provenance merging across `check`/`ir`/`compile`/`build`, one include-visit set for multi-input commands, `sdk.*` keys resolving to real tool paths, `mvgalc ir` emitting `source` provenance, enforced `shader.stage`/`shader.target`/`linker.strip`/`linker.dedup`/`platform.libdir`), media/VA-API routing (`vaGetDisplayDRM` placement, libva symbol fallback for GStreamer's `RTLD_LOCAL` plugin loading, corrected VAEntrypoint/profile constants), cross-vendor timeline-semaphore measurement (`test_dmabuf_timeline`: AMD→Intel 8/8 rounds; NVIDIA/Mesa timeline-fd interop rejected by the drivers), CUDA launch clamping to `cuFuncGetAttribute` max threads/block, and Vulkan dispatch sizing from SPIR-V `OpExecutionMode LocalSize`. Source test evidence for 2026-12-05: CTest 77 passed / 1 skipped (`hotplug_real`) / 0 failed, toolchain suite 125 passed. See [Changelog](CHANGELOG.md) § v0.7.52.

## v0.7.51 custom toolchain and media-placement updates

v0.7.51 lands `mvgalc`, a C++20 custom compiler in `src/toolchain/` for the `.mvg*` family: parser, semantic analysis, IR, lowering, and PTX/cubin/fatbin, LLVM IR/AMDGPU, SPIR-V/GEN, OpenCL C and MUSA backends, with strict schemas for all 33 `.mvgal-*` configuration extensions and device probing/weighted planning. It is a compiler and planner, not a transparent driver: it emits real vendor inputs and invokes vendor tools when present, but does not load GPU drivers or replace daemon scheduling. Source docs: `MVGALC.md`, `MVGAL_LANGUAGE.md`, `MVGAL_CONFIG.md`, `MVGAL_PIPELINE.md`, `MVGAL_BACKENDS.md`, `MVGAL_EXTENDING.md`.

The same release replaces the aspirational video path with a real media placement stack: `include/mvgal/mvgal_media.h`, `src/userspace/media/` and `tools/mvgal-media.c` probe VA-API profiles/entrypoints per DRM render node plus sysfs display topology, and the planner filters by codec/direction, honours exclusion masks and score ceilings, breaks ties deterministically and reports impossible requests with a reason. `libmvgal_vaapi.so` routes `vaGetDisplayDRM()` to the selected node (`MVGAL_VAAPI_TARGET`, `MVGAL_VAAPI_ROUTE=0` opts out); operator overrides are grant-only via `MVGAL_MEDIA_OPERATOR_CAPS`. Honest limits: no unified VA-API device, no cross-GPU stream split, no VA surface movement between vendors, only the DRM display path is intercepted, NVENC is not routed, and split shares are round-robin rather than throughput-weighted. `test_media_plan` covers the planner (81 assertions after operator-override additions); Meson parity was added for `libmvgal_media`/`mvgal-media`/`test_media_plan`. See [Changelog](CHANGELOG.md) § v0.7.51.

## v0.7.50 aggregation-primitive and presentation-path updates

v0.7.50 is a feature release on the same three-vendor bench (kernel 7.3.6-300.fc45, Fedora 45, NVIDIA driver 620.73.04). It closes the last documented data-parallel gap: **cross-GPU stencil aggregation with halo exchange** — the fourth primitive after map, reduce and scan, and the first whose chunk boundaries need values produced on a neighbouring GPU. `include/mvgal/mvgal_stencil.h` + `src/userspace/execution/mvgal_stencil.c` implement a 1-D stencil of radius up to 8 with `ZERO`/`CLAMP`/`WRAP` boundaries, explicit halo resolution, multi-iteration Jacobi stepping and per-run halo-traffic statistics; `include/mvgal/mvgal_scan.h` + `mvgal_scan.c` add the **prefix-scan** primitive as the standard three-phase distributed scan (per-chunk local scan → host-side exclusive prefix of chunk totals → per-chunk offset), with inclusive/exclusive modes and exact partition validation. Every vendor backend implements the stencil contract (`AUTO_STENCIL_1D`, `OPENCL_STENCIL_KERNEL`, `VULKAN_STENCIL_COMPUTE` from a real SPIR-V compute pipeline, `CUDA_STENCIL_KERNEL` PTX) with ghost cells resident on-device between steps — a multi-step run crosses the bus twice per step, not once per element. `mvgal-exec --op stencil` is the client; `test_stencil` (4229 assertions) and `test_stencil_dispatch` (20 checks) cover it, and the integration test measured max absolute error 0 on the three-GPU host. The scan is exercised by `test_prefix_scan` (1238 assertions).

**Frame pacing is now real.** The Vulkan layer intercepts `vkQueuePresentKHR` and, with `MVGAL_FRAME_PACING=1`, holds each present on a refresh-aligned slot before forwarding to the driver; the refresh rate comes from `MVGAL_REFRESH_HZ`, else the connected DRM output's mode (libdrm), else 60 Hz. `steam/mvgal_frame_pacer.c` gained the synchronous `mvgal_fp_acquire_slot()` API (blocks until the next slot, never delays a late frame) plus enable/refresh getters, the asynchronous queue path's collapsed-deadline bug was fixed, and the pacer is now a static library shared by the daemon and the layer. `test_frame_pacer` (43 assertions) and `test_vulkan_present_pacing` (real headless swapchain) cover it.

**Operations and tooling:** `mvgal restore-power-limits` (IPC `RESTORE_POWER_LIMITS` = 66) restores driver-default power limits — needed because a cap outlives the daemon that wrote it; `mvgal-caps` indexes devices by DRM card number (matching the library and daemon order) and reports it in JSON; `bindings_protocol_conformance` statically checks each ported binding's frame magic/version/header size and method names against the daemon; `scripts/mvgal_sbom.py` emits CycloneDX 1.5 and SPDX 2.3 SBOMs under a per-file SPDX policy (`test_sbom` verifies them, including that generated files are not audited as sources); and `scripts/mvgal-dist.sh` builds the deterministic, self-checking release tarball.

**Correctness fixes:** the Go binding's `go.mod` was never committed (`.gitignore`'s `*.mod` rule for kbuild also matched it) and broke `bindings_smoke` on clean checkouts; the RPM spec and Arch PKGBUILD could not build from a source archive at all (`%setup -n` mismatch; `package()` now goes through `cmake --install`); the daemon's IPC header read slept 10 ms per empty poll (~110 ms per stencil step → ~7 ms); GPU enumeration is now sorted by DRM card number so `mvgal list-gpus` indices match the daemon; the Vulkan layer manifest's `library_path` is templated so tests exercise the build under test, not the installed library; the power-curve cap is clamped to the driver-published range instead of being silently rejected below the minimum, disabling capping restores driver defaults, and JSON power status reports `curve_requested_mw`/`curve_applied_mw`/`curve_clamped`/`curve_unsupported`; and `%post` removes stale `mvgal_icd.json` manifests from all loader-scanned directories. See [Changelog](CHANGELOG.md) § v0.7.50.

## v0.7.49 verification and correctness updates

v0.7.49 is a verification-and-correctness release on the same three-vendor bench (kernel 7.3.6-300.fc45, Fedora 45, NVIDIA driver 620.73.04). **Real-hardware microbenchmarks** arrived as `mvgal-microbench` (`tools/mvgal-microbench.c`, ctest `microbench_matrix`): cross-GPU bandwidth, latency and fence sync over the library's own transfer paths, each row labelled `dmabuf-pair` or `cpu-staged` and gated on data-integrity hashes. First numbers (`docs/BENCHMARKS.md` in the source tree): the measured-PASS DMA-BUF pairs (RX 6400 → RTX 3050/A380, amdgpu exporter) move 32 MiB at 4.4–5.3 GiB/s through the kernel splice; host-staged fallbacks reach 10–12 GiB/s; the userspace fence round trip is 61 ns. The microbenchmark is also what exposed a real **DMA-BUF GPU→GPU copy corruption**: `mvgal_dmabuf_copy_gpu_to_gpu()` never advanced the destination fd in its splice loop and reported success on partial progress, leaving stale tails — both loops now transfer exactly `size` bytes or fall through to the staged copy.

**Bindings are now in a verified state.** ctest `bindings_smoke` starts `mvgald` on an isolated socket and runs each binding's own client (6 pass / 0 fail / 8 skip on the validation host). Ruby and Java were ported from the never-implemented `MVGA` binary framing to the `'MVGJ'` JSON protocol, and Node.js got a pure-JS client (`bindings/nodejs/mvgal.js`) replacing the unbuildable napi addon. The seven bindings still on legacy framing are honestly listed as non-functional in the new `bindings/README.md`. Two transport bugs were fixed en route (ruby `SO_RCVTIMEO` packing, node's response reader vs the post-reply telemetry stream).

**Consumer packaging landed.** `find_package(MVGAL)` works via the installed `MVGAL::mvgal_core` target and `cmake/MVGALConfig.cmake.in`; a Conan 2 recipe (`conan create` verified with a CMakeDeps consumer) and Bazel bzlmod integration (`MODULE.bazel`/`BUILD.bazel`/`.bazelrc`, bazel 9.3.3 + rules_foreign_cc) are checked in. The 32-bit library build is verified (`-DCMAKE_C_FLAGS=-m32`, with a CPUID-gated `clflush` replacing an unconditional `__builtin_ia32_clflush` in `coherency.c`). `scripts/mvgal_ci.py` (stdlib-only) provides `report`/`test` CI drivers. `docs/CONFIGURATION.md` was rewritten as the reference for all ~70 `MVGAL_*` variables actually read, and `MVGAL_THERMAL_AWARE`/`MVGAL_POWER_AWARE`/`MVGAL_REPLICATE_THRESHOLD` now genuinely override config files.

**Hardware-facing additions:** `mvgal-caps` reports per-device `display: active|inactive|unknown` with sysfs evidence; ctest `proton_smoke` runs a Win32 Vulkan compute app under Proton Experimental (all 8 sub-checks pass, including the WoW64 32-bit path and NTSYNC coexistence); ctest `cuda_compute_smoke` verifies the CUDA LD_PRELOAD wrapper against a real nvcc binary; and the `AUTO_REDUCE_SUM` contract runs device-side tree reductions on OpenCL/Vulkan/CUDA with CPU-validated totals (`reduce_dispatch`).

**Correctness fixes:** the kernel `MVGAL_IOC_GET_CAPS` handler now publishes `p2p_matrix` (previously every pair read NONE); the Vulkan reduce path gained the missing inter-dispatch `vkCmdPipelineBarrier`; NVIDIA reduce descriptor writes are fully zero-initialized (fixes a `vkUpdateDescriptorSets` crash in `libnvidia-glcore`); a `clReleaseEvent` use-after-free and a Vulkan descriptor-layout validation error were fixed; eleven `mvgal_coherency_*` functions declared but never built are now implemented in CMake and Meson (`test_coherency`, 102 assertions); `mvgal_power_curve_set_profile` and `mvgal_psu_get_status` are implemented (`test_power_api`, 42 assertions); `src/userspace/power/power_curve.c` — which duplicated the power API and wrote sysfs bypassing the initialized power manager — was removed, with the PSU efficiency model moving into `power_manager.c`; DXVK/VKD3D bridges now fail honestly when `dlopen` fails; a default configure no longer silently omits Vulkan tests (`WITH_VULKAN` was tested but never declared); and `mvgal-exec` reports the resolved contract op instead of a hardcoded `ref_kernel`. GCC and Clang userspace builds report zero warnings. See [Changelog](CHANGELOG.md) § v0.7.49.

## v0.7.48 control-surface and protocol updates

v0.7.48 turns three power *control* surfaces the spec describes but the daemon could not reach into real, hardware-verified paths. **Fan control** (`enable_fan_control`, `mvgal set-fan-control`/`set-fan-speed`/`set-fan-curve`/`set-fan-profile`, `fan-status`, IPC 54–57) drives hwmon `pwm1`/`pwm1_enable`/`pwm1_policy` per GPU and only takes ownership of `pwm1_enable` on explicit opt-in — the previous build wrote `pwm1` on every poll regardless of mode. **Voltage offsets** (`voltage_offset_mv`, `mvgal set-voltage-offset`, `voltage-status`, IPC 58–59) implement amdgpu `pp_od_clk_voltage` with read-table → edit → commit → re-read verification; no GPU on the bench exposes the interface, so the verify branch is unit-tested only. **PCI runtime-PM parking** (`mvgal park`/`unpark`/`park-status`/`set-pci-runtime-pm`, IPC 64–65) writes `<pci>/power/control` and reports "parked" only from the kernel's read-only `power_state`. Every request returns an explicit outcome (`verified`, `written-unverified`, `refused`, `no-hardware-path`, `not-managed`, `bad-argument`) and the CLI exits non-zero unless hardware confirmed. Measured per vendor in `docs/hardware_logs/2026-11-22/`: AMD exposes `pwm1`/`pwm1_enable` but root-only (unprivileged write → `refused`), NVIDIA exposes no hwmon fan control (→ `refused`/`written-unverified`), Intel DG2 has no fan-control node (→ `no-hardware-path`).

The same release adds a **system-wide PSU power-budget manager**: `mvgald` probes each GPU's hardware power-limit range (NVML constraints or hwmon `power1_cap_*`), allocates `capacity × (100 − margin) − system_reserve` by weighted water-filling over hardware minima, slew-limits increases, reads back every cap write, and restores probed defaults on disable/stop. New `psu_system_reserve_watts`/`psu_budget_slew_percent` keys, `mvgal power-status [--json]` (schema `mvgal-power`), IPC `GET_POWER_STATUS` (53) and D-Bus `GetStatistics` budget keys.

**The daemon now speaks a JSON control protocol (`'MVGJ'`)** on the same Unix socket as the native `'MVGL'` binary protocol — same 28-byte frame header, UTF-8 JSON payload, protocol chosen by the first frame's magic and fixed for the connection. This is the supported path for language bindings: 17 methods covering devices, capabilities, statistics, power/fan/voltage/parking status, scheduling mode, GPU enable/priority, workload submit/wait/report and memory alloc/free, with the daemon's error codes preserved. Implementation is `runtime/daemon/json_api.cpp` over the same daemon objects as the native handlers, plus `json_lite.cpp`, a strict RFC 8259 subset parser written in-tree (no third-party JSON dependency). Specification: `docs/IPC_PROTOCOL.md`. Go, Rust and Python bindings were ported to it and verified against the live three-vendor daemon. The native IPC `version` field is now `2` (the fan-status record grew a field) and is enforced — an unknown version is refused; the JSON protocol shares the number. The IPC device descriptor's `vendor` field now carries the real PCI vendor id instead of an internal 1–4 code.

**Cross-API dispatch (`api=AUTO`)** lets one element-range workload's chunks resolve to different vendor backends per GPU: the scheduler picks, per GPU, the best-measured-throughput backend that can consume the program form (OpenCL C / OpenCL-environment SPIR-V, Vulkan SPIR-V, CUDA PTX), records the resolution per chunk, and reports it in `WORKLOAD_REPORT`. `mvgal-exec --api auto --partition` and `mvgal-run --auto` (multi-form `--kernel`/`--spirv`/`--ptx` over the new 64-byte v2 `SUBMIT_KERNEL` payload) are the clients. Measured on the three-vendor bench: chunks resolved to OpenCL (NVIDIA), Vulkan (Intel) and OpenCL (AMD), pooled result matching the single-GPU reference exactly (`docs/hardware_logs/2026-11-22/auto_dispatch.log`).

A **kernel NULL dereference that killed the daemon on any memory-allocation request** was fixed: the module never initialised its memory manager/scheduler/sync subsystems, so the allocation ioctl called `kmem_cache_alloc()` on a NULL cache with IRQs disabled. `mvgal_init()` now initialises all three, the ioctl returns `-ENODEV` when the subsystem is absent, and the daemon checks the module's reported feature bits (`MVGAL_UAPI_FEATURE_*`) before allocating, falling back to host memory with a log line. Regression test `memory_alloc_e2e` drives both protocols. Related: the library's DMA-BUF P2P label now requires a measured PASS in the same pair table the daemon consults (`src/userspace/memory/mvgal_dmabuf_pair_table.c`), and the dead 691-line legacy ICD enumerator `mvgal_vk_icd.c` was deleted. Compat plumbing landed: a WoW64 filesystem-redirection service (`compat/wow64/`, `mvgal-wow64-redir`) and a DLL hotfix registry (`compat/windows/`) — both explicitly unconnected to Wine/Proton. meson.build was resynced with CMake (13 missing sources restored; `meson test` 8/8). Assessment ctest: **55 PASS / 1 SKIP** (`hotplug_real`, privilege-gated) across 56 entries. See [Changelog](CHANGELOG.md) § v0.7.48.

## v0.7.47 capability and pooling updates

v0.7.47 adds `mvgal-caps`, a read-only unprivileged per-device API capability report: Vulkan, OpenCL, CUDA and VA-API are probed separately for each PCI device and reported with a `status`/`source`/`reason` triple, with attribution through `VK_EXT_pci_bus_info`, `cl_khr_pci_bus_info`/`CL_DEVICE_TOPOLOGY_AMD`, `cuDeviceGetAttribute` PCI attributes and per-device render nodes. Identity is the PCI address; unattributable API devices are listed rather than guessed, and `--no-probe --sysfs DIR` runs without any vendor library. It reports per-device reachability only — no pooling is claimed.

The daemon now executes user-supplied kernels pooled across GPUs: a client submits an OpenCL C program over IPC (`SUBMIT_KERNEL`), the daemon compiles it on every participating device with that device's own compiler, splits the element range using measured per-GPU throughput weights (EWMA-blended, `partition_plan.hpp`), and reads each chunk's output back. `mvgal-run` is the client; `--verify` compares the pooled result against a single-GPU reference run element-wise, `--reduce` asks for a host-side reduction of the element-wise output, and the same contract exists as SPIR-V (`--spirv`, Vulkan backend) and PTX (`--ptx`, CUDA backend). On the three-vendor bench the pooled OpenCL C run measured 1.14x–1.49x over the best single GPU at 1M–33M elements; the Vulkan partitioned path measured 1.5x–2.8x *slower* than best-single because the Intel Arc dominates that backend — motivating the measured-throughput weighting and projected-time auto-fallback added in the same release.

The daemon also gained device hotplug handling: `DeviceRegistry` checks sysfs liveness every 100 ms, drops vanished PCI functions, reindexes survivors and re-pools re-appeared functions on a 1 s rescan, while scheduler selection requires `isAvailable()` so queued work rebalances. `enumeratePciDevices()` now dedupes by canonical PCI function path — previously the DRM-node and PCI-bus scans spelled the same function differently and a three-GPU host pooled six devices. Cross-GPU DMA-BUF attempts are now gated by a measured per-pair table (`runtime/daemon/dmabuf_pair_table.hpp`, loaded from `MVGAL_DMABUF_PAIRS_FILE`, default `/etc/mvgal/dmabuf_pairs.conf`) produced by the new `test_dmabuf_pairs` ctest; on the 2026-11-21 bench only AMD-RADV-as-exporter pairs passed real cross-vendor dma-buf round trips. The MVGAL-CCL transport is now real (POSIX SHM segment, per-pair channels, sequence/ack flow control) with ring/tree all-reduce, all-gather, broadcast, reduce-scatter, barrier and async requests covered by `test_ccl`. The Intel SPIR-V→GEN shader plugin now builds (root `CMAKE_MODULE_PATH` fix) and is ctest-covered; the AMD backend's `system()` command construction was replaced with fork/execv argv, closing a command-injection path through caller-supplied target triples. See [Changelog](CHANGELOG.md) § v0.7.47.

## v0.7.46 power and diagnostics updates

v0.7.46 wires the `[power]` section of `mvgal.conf` to the daemon end to end. `applyPowerConfig()` in `daemon.cpp` now parses `power_curve_profile` (`silent|balanced|performance|custom`) via `profileToPowerCurve()` — previously the pkexec helper persisted the key but nothing read it, so `set-power-curve` reported success while the daemon kept compiled defaults. An explicit `power_curve` list takes precedence over a named profile, and an unknown profile name is warned about rather than applied. The release also adds `mvgal` CLI subcommands `set-power-curve`, `set-power-limit`, `psu-config` and `psu-headroom`, which persist `[power]` keys through the pkexec helper's new generic `set-config` action (restricted to keys the daemon actually parses) and reload the daemon, plus diagnostics `mvgal doctor [--json]` (delegates to `mvgal-doctor`), `mvgal verify` (end-to-end self-check with an optional Vulkan dispatch smoke test) and `mvgal test` (delegates to `mvgal-hw-validate`).

The same release removes phantom power telemetry: `PowerManager::readTemperature()`, `readPowerDraw()`, `readFanSpeed()`, `writePowerLimit()` and `writeFrequency()` no longer return fabricated values (50 °C, 100 W, 0 RPM, unconditional success) when no vendor interface is present — callers keep their last known readings — and the fixed per-state NVML wattage writes (250/150/50/20 W) that ignored the card's actual rating are gone. See [Changelog](CHANGELOG.md) § v0.7.46.

## v0.7.45 execution updates

v0.7.45 replaces the Vulkan backend stub with a real compute path: `runtime/daemon/vulkan_backend.cpp` creates a `VkDevice` per PCI-BDF-matched `VkPhysicalDevice`, compiles an embedded SPIR-V reference kernel (`vulkan_ref_kernel_spv.h`), stages inputs through host-visible `VkDeviceMemory`, submits to a compute queue, waits on a `VkFence`, and CPU-validates the mapped output — the same contract as the OpenCL/CUDA backends. It was validated on AMD RADV (RX 6400), NVIDIA proprietary (RTX 3050) and Intel Mesa (Arc A380), including element-range partitioning across GPUs. The backend previously hand-declared Vulkan structs whose undersized declarations let drivers overflow caller storage; structs now come from the system `vulkan/vulkan.h` at compile time while entry points are still resolved via dlopen, and systems without Vulkan headers get an honest "unavailable" stub. PCI matching uses `vkGetPhysicalDeviceProperties2` and filters all-zero BDFs reported by software rasterizers. A new `daemon_dispatch` ctest (`src/tests/tests/test_daemon_dispatch.sh`) starts `mvgald` on an isolated socket and submits the reference workload through OpenCL, CUDA and Vulkan via `mvgal-exec` (`--api vulkan` added). See [Changelog](CHANGELOG.md) § v0.7.45.

## v0.7.44 execution updates

v0.7.44 adds CUDA, Vulkan, and SYCL daemon backend implementations/slots plus heterogeneous workload partition planning. The CUDA backend dynamically loads the CUDA driver and submits a reference PTX kernel. Vulkan command submission remains an explicit stub pending per-ICD integration; SYCL availability depends on a compatible oneAPI/DPC++ environment. The partition planner has a unit test, which validates planning logic rather than physical multi-vendor execution. See [Changelog](CHANGELOG.md) § v0.7.44.

## What the code provides

The source includes a Linux DRM-facing kernel module, GPU discovery and capability reporting, a userspace library/API, the `mvgald` runtime daemon, the `mvgalc` `.mvg*` toolchain, media placement (`mvgal_media`/`mvgal-media`/`libmvgal_vaapi`), several API integration targets, management/diagnostic tools, Rust safety crates, language bindings, UI sources, tests and distribution packaging definitions. Exact components depend on build options, dependency discovery and package selection.

v0.7.43 makes the Vulkan ICD build on systems whose headers predate Vulkan
1.3. `src/userspace/vulkan_icd/CMakeLists.txt` only ran its compile check
when a Vulkan include directory had been discovered; otherwise it treated
"Vulkan was found" as "headers are 1.3 or newer", so pkg-config reporting a
1.2 SDK on openEuler 22.03 led to the ICD being compiled against 1.2 headers
and failing with `unknown type name 'VkPhysicalDeviceToolProperties'`. The
check now always runs, letting the compiler search its default include path
when no directory is reported, and the ICD target is skipped with a warning
when 1.3 headers are absent so the rest of MVGAL still builds there. See
[Changelog](CHANGELOG.md) § v0.7.43.

v0.7.38 makes the Vulkan command-buffer DAG compile against Vulkan 1.2
headers. openEuler 22.03 ships headers without `VkDependencyInfo` or
`PFN_vkCmdPipelineBarrier2`, so the recorded barrier payload is now an
opaque handle, the synchronization2 lowering helpers and the
`vkCmdPipelineBarrier2` slot are compiled only when the headers provide
them, and a recorded sync2 barrier on such a build reports
`VK_ERROR_FEATURE_NOT_PRESENT` instead of being silently dropped. Vulkan
1.3 behaviour, including runtime lowering to `vkCmdPipelineBarrier`, is
unchanged. See [Changelog](CHANGELOG.md) § v0.7.38.

v0.7.37 fixes the two remaining openEuler 22.03 build failures.
`vk_layer.c` uses `VK_API_VERSION_1_3` to advertise its spec and instance
API version, and that constant only exists in Vulkan headers from
1.2.170; a local `VK_MAKE_API_VERSION(0,1,3,0)` fallback keeps the layer
compiling on older headers. The spec now builds whichever directory
actually received the CMake cache: openEuler configures in-source while
its `cmake_build` macro expects an out-of-tree `x86_64-openEuler-linux-gnu`
directory that was never created.

v0.7.36 defines `cmake_build`/`cmake_install` fallbacks for chroots that
ship no `cmake-rpm-macros`. On openEuler the macro was left undefined, so
the literal token reached the build script and bash read it as a job
specification, aborting with `fg: no job control` after a successful
configure. Fedora, RHEL and SUSE are unaffected and keep the standard
out-of-tree macro path.

v0.7.35 removes the hard requirement on `drm/drm.h` in
`runtime/daemon/kernel_ioctl_types.hpp`, using `__has_include()` plus
equivalent `_IOC` definitions for `DRM_IOWR` and `DRM_COMMAND_BASE`. This
unblocks openSUSE Leap 16 on both architectures and Mageia Cauldron
aarch64, and generates identical ioctl numbers. `mvgal-config` also
reloads a running daemon after saving a strategy and says whether the
change is live, matching `mvgal set-strategy`.

v0.7.34 fixes the root cause of the module-unload wedge. The idle-gate
sweep re-queued itself unconditionally, so `cancel_delayed_work_sync()`
never returned during teardown and `mvgal` stayed in `MODULE_STATE_GOING`
(`Unloading`, refcount `-1`) with `/dev/mvgal0` unopenable (`ENXIO`) until
reboot; the sweep now honours a stopping flag set before cancellation.
The spec also stops putting section macros in comments (rpm parsed one as
a real marker and reported a second install section) and drops the
build-time `dkms` dependency.

v0.7.33 is the release that closes the 0.7.32 test report. **C1/C2/H1/M6**
— every tool now shares `tools/mvgal_device_state.h`, which actually opens
`/dev/mvgal0` and reports not-loaded, wedged, loaded-but-unusable or OK
instead of trusting `stat()`. **H4** — unload-module detects the wedged
state up front, uses a non-blocking rmmod, names the modules that really
hold the reference, never suggests rmmod for unloaded modules, and the
helper no longer leaks shell `Killed` notices. **M5** — `mvgal restart` on
a stopped daemon says it started it. **L2** — bash, zsh and fish
completions ship. **L3** — only user-facing documentation is installed.
**L6** — no blank line before the JSON closing brace. Shader
intermediate-format detection and routing was added for SPIR-V, PTX,
cubin, fatbin, hsaco, LLVM IR/bitcode, assembly and Intel GEN. The 0.7.33-2
rebuild fixed aarch64 (`__builtin_ia32_pause()` was used unconditionally),
made the `.modinfo` dma-buf record identical across kernel releases via
`MODULE_IMPORT_NS()`, and guarded `Recommends` for RPM older than 4.12.

v0.7.32 fixes seven issues from the 0.7.31 test report: unload-module always
failed because the core module has hard dependents; bench --json produced
invalid JSON; set-strategy suggested --force but did not implement it;
the shipped config used round_robin on single-GPU installs; -c with an
unreadable file exited 0; mvgal-probe reported zeros for PCIe/BAR/subsystem;
and mvgal-gui hung with no display. See [Changelog](CHANGELOG.md) § v0.7.32.

v0.7.31 is a field-report-driven correctness release addressing the 0.7.30 test report on a single-GPU Secure Boot host (Fedora 43, kernel 7.2.13-200.fc44.x86_64, Intel UHD Graphics 770, plus a blacklisted MTT S30). COPR build #11229933 succeeded on `fedora-43-x86_64`. Key fixes: **C1** — the kernel module now includes `PCI_CLASS_DISPLAY_OTHER` (0x0380) so Intel integrated GPUs are found alongside discrete cards, and skips display-class PCI devices whose native driver is not bound (blacklisted MTT S30), so kernel and userspace enumeration agree on GPU indices; **C2** — `mvgal_mtt.c` now checks `MVGAL_FULL_STACK` (the real compile-time guard) instead of the non-existent `CONFIG_MVGal_MTT` typo, and the `find_module()` calls removed from kernel 7.x are replaced by a `/proc/modules` read; **C3** — udev rules and the pkexec helper now set `GROUP="mvgal"` and `MODE="0660"` (were `GROUP="video"` and `MODE="0666"`); **H1** — `mvgal-enum` and `mvgal list-gpus` now scan PCI for display-class GPUs with no DRM node and warn about present-but-unusable devices; **H2** — `mvgal start` now checks for `/sys/module/mvgal` after launching the daemon and prints a degraded-mode warning if the kernel module is absent.

v0.7.30 is a field-report-driven correctness and packaging release from the 0.7.30 test campaign on a single-GPU Secure Boot host (Fedora 44, kernel 7.2.12-200.fc44.x86_64, Intel UHD Graphics 770). Multi-GPU aggregation could not be exercised (single GPU), and the kernel module path remains unavailable under Secure Boot until the MOK is enrolled (see [SECURE_BOOT.md](SECURE_BOOT.md)). The headline fixes: `mvgal-vulkan-env.sh` no longer forces `VK_ICD_FILENAMES`/`VK_DRIVER_FILES` to *only* the MVGAL aggregating ICD (which reports zero devices when the kernel module is absent), defaulting to `MVGAL_ICD_ONLY=0` so vendor ICDs are preserved; the OpenCL ICD reports zero platforms when the kernel module is absent instead of exposing a half-working platform whose context creation fails; the GUI dashboard status cards auto-refresh on startup via a single-shot `QTimer` instead of staying "Checking…"; `mvgal-bench compute` and other single-suite paths now print the "What is actually measured" caveat like `all`; usage/error paths are standardized to exit `2` across tools (documented in man pages); the two configuration log lines are `DEBUG`-only and gated behind `--verbose`; `%post` removes leftover `/etc/OpenCL/vendors/mvgal.icd.disabled`; man pages were added for `mvgal-gui`, `mvgal-dashboard`, `mvgal-load`, `mvgal-unload`, `mvgal-workload`, `mvgal-probe`; and `mvgal-daemon.preset` (disabled) documents that `%post` enables the unit on first install. COPR build #11217288 succeeded on all 18 enabled chroots.

v0.7.29 is a test-report-driven correctness release addressing 15 issues from the v0.7.28 field validation on a single-GPU Secure Boot host. The headline fixes: the Vulkan layer activation variable was documented as `VK_LAYER_MVGAL=1`/`ENABLE_MVGAL=1` but the manifest only enables on `MVGAL_VULKAN_ENABLE=1`; `/etc/mvgal` is now explicitly `0755 root:root` in the package (was `0775 group:mvgal`, a privilege-escalation path); `mvgal status` and `mvgal-status` now use a three-tier exit code (`0` healthy, `1` degraded, `2` daemon down) instead of always returning `1`; benchmark subcommands forward `mvgal-bench` output instead of suppressing it; `mvgal set-strategy` now refuses multi-GPU strategies on single-GPU machines; `mvgal-config show-config` handles `ENUM`-typed entries and shows only the effective view by default; `-c/--config` now rejects paths outside `/etc/mvgal/`; start/stop are idempotent (exit 0 when already in the target state); the OpenCL ICD park location moved to `/usr/lib/mvgal/`; `mvgal-workload` skips the MVGAL aggregating ICD platform to avoid double-counting; `mvgal-probe` demotes its `/dev/mvgal0` open failure to a notice; and `listen_addr` defaults to `127.0.0.1`.

v0.7.28 is a correctness and packaging release. The CUDA shim reported
the MVGAL GPU count from `cuDeviceGetCount`/`cudaGetDeviceCount` instead
of the native driver's, and mapped CUDA ordinals to MVGAL GPUs by modulo,
so CUDA device 0 (RTX 3050) was attributed to MVGAL GPU 0 (Intel Arc).
The shim now probes each ordinal's PCI BDF once and matches it against
the NVIDIA MVGAL GPUs, passes native counts through, rejects the `-1`
sentinel before context creation, allocation and launch (the old
`mvgal_gpu < gpu_count` guard was true for `-1`), restricts kernel
launches to eligible GPUs, and lets `MVGAL_CUDA_DEBUG=1` raise the log
level. A new `test_cuda_multidevice` harness brings ctest to 27/27
(4.73 s). The release also adds a Windows cross-compilation packaging
pipeline (NSIS and WiX installers from `Jenkinsfile.windows`), and the
RPM ships a `systemd-sysusers` fragment so the `mvgal` group is declared
before dependency resolution — `dnf install` no longer fails with
`nothing provides group(mvgal)`. See [Changelog](CHANGELOG.md) § v0.7.28.

v0.7.27 fixes three hardware-detection and reporting defects. The Vulkan
ICD filename check did not match Fedora's `radeon_icd.x86_64.json`, so
AMD GPUs were reported as having no Vulkan driver; the AMD shader-backend
probe pointed at mesa's software rasterizer instead of RADV; the WoW64
layer check only looked in `/usr/lib` and reported "not built" on a
correctly installed multilib Fedora package; and `mvgal-info` left
NVIDIA temperature and utilization at their `-1` sentinel — the
proprietary driver exposes no hwmon source for them — and now fills
only those empty fields via NVML, never fabricating a value. See
[Changelog](CHANGELOG.md) § v0.7.27.

v0.7.26 is a packaging release with no runtime behaviour changes. The RPM
files list now always includes `mvgal-workload`, which the build produces
whenever CMake finds OpenCL — the previous conditional listing made a
Fedora build that found OpenCL fail in `%install`. The AppImage
dependency self-check now resolves `not found` entries and verifies
against the staged `usr/lib`, and the application icons are normalized
to 256×256 for the Flatpak, RPM and AppImage exports. See
[Changelog](CHANGELOG.md) § v0.7.26.

v0.7.25 is a packaging and reporting release. Its headline defect made the
modules unloadable and the documented Secure Boot recovery unable to
repair them: the modules were compressed with `xz -9e`, producing a
CRC64 xz stream that the kernel's decoder rejects (it accepts CRC32 and
below), so the module failed at *decompression* — before the signature
was examined. A user who enrolled the MOK correctly still had a system
that would not load MVGAL, and the journal pointed at a signature problem
that was not the cause. CRC64 is xz's default check at every compression
level, so `xz -9` was equally broken. v0.7.25 uses the kernel's own
settings from `scripts/Makefile.modinst`
(`xz --check=crc32 --lzma2=dict=1MiB`), which is also byte-identical to
what DKMS builds.

Two related gaps were closed with it: the daemon had chowned systemd's
`RuntimeDirectory`, which made every `systemctl reload mvgald` fail with
`status=233` while `restart` kept working; and SIGHUP was installed but
the handler had no case for it, so a reload did nothing and reported
success. The remainder of the release is reporting: the Vulkan probe
called a staged manifest "ACTIVE", the D-Bus methods were registered
without `SD_BUS_VTABLE_UNPRIVILEGED` (so sd-bus refused every non-root
call and left the GUI and dashboard dead for members of the `mvgal`
group), the OpenCL ICD registration was frozen at install time, and a
multi-GPU strategy was accepted on a single-GPU host. See
[Changelog](CHANGELOG.md) § v0.7.25.

The 0.7.23–0.7.24 releases mainly fixed correctness and observability issues found by packaging and exercising the installed system. The latest audit fixed daemon device access and D-Bus name ownership checks; PCIe generation, NUMA and class-code reporting; sysfs setup and kernel work/reference lifecycle defects; GPU memory totals; and inert power-control paths. It added `mvgal-workload`, an end-to-end OpenCL workload gate requiring at least two distinct vendors. See [Changelog](CHANGELOG.md) for the full source-derived details.

## Runtime boundaries

- The kernel module is above-driver discovery/control scaffolding. It does not take ownership of GPU PCI functions; native vendor drivers remain in charge of GPU submission and their memory managers.
- Capabilities are intended to come from runtime probes. Unsupported kernel submission and VRAM allocation are not made functional by ioctl declarations or adapter files; callers must honor explicit unsupported results and fallbacks.
- The Vulkan layer and Vulkan ICD are distinct components. The ICD does not provide a fabricated physical device representing multiple vendors.
- API interception, strategy identifiers and memory APIs do not prove safe work distribution. Correctness depends on workload/API semantics, available backend operations and probed capabilities.
- DMA-BUF/P2P paths depend on the device pair and driver support. Host staging is the fallback where supported by the particular userspace path.
- Moore Threads and Adreno adapters and Windows/Steam compatibility code are experimental integration surfaces. Treat each as unvalidated until the exact hardware, driver and workload path has been exercised.
- `mvgalc` compiles `.mvg*` sources and can run host-only `@host` code, but GPU execution still depends on installed vendor toolchains/drivers and the daemon/backend paths; it is not a transparent driver replacement.
- Media placement chooses a render node for VA-API jobs; it does not create a unified VA-API device, move VA surfaces between vendors, route NVENC, or guarantee OBS/GStreamer compatibility beyond the tested paths.

## Build and validation

CMake is the primary broad build; Meson and Cargo cover separate portions. Optional dependencies and build switches determine which targets exist. Unit/integration tests, synthetic topology, successful package builds and physical multi-vendor validation provide different evidence and should be reported separately. The synthetic topology backend is a test fixture and does not create devices.

The 2026-12-05 pass on the same three-vendor host (kernel 7.3.6-300.fc45, Fedora 45, GCC 16.2.1) records CTest **78 tests: 77 passed, 1 skipped (`hotplug_real`), 0 failed** and the custom toolchain suite **125 passed / 0 failed / 0 skipped**, including compile+run `.mvgt` cases on the real GPUs. It also records `test_gst_vaapi_route.sh` (7/7) and `test_dmabuf_timeline` (AMD→Intel 8/8 timeline-ordered rounds; NVIDIA/Mesa timeline-fd interop rejected). The source test table records 55 PASS / 1 SKIP across 56 ctest entries in the 2026-11-22 assessment pass (`build_assess`), including the new `auto_dispatch`, `memory_alloc_e2e`, `test_fan_vf_control`, `test_fan_vf_e2e`, `test_pci_parking`, `test_pci_parking_e2e`, `test_psu_budget`, `test_power_budget_runtime`, `test_dmabuf_measured_gating`, `test_fs_redir` and `test_dll_shim`; `hotplug_real` reports SKIP without pkexec/spare-GPU prerequisites by design. The 2026-11-21 pass on the same three-vendor host recorded 43/43 including `user_kernel`, `test_dmabuf_pairs` (the honest measured pair matrix — 2 PASS / 4 FAIL, expected), `hotplug_e2e`, `test_ccl`, the shader-backend tests and the `mvgal-caps` suite; the 2026-11-14 pass recorded 32/32. These are bench results for that host, not a universal hardware claim — see [Hardware Compatibility](HARDWARE_COMPATIBILITY.md) for the measured pair matrix.

The 2026-11-14 validation pass on the same three-vendor host (kernel 7.3.3-300.fc45, Fedora 45, Mesa 26.2.6, NVIDIA driver 620.70.06) records `ctest` 32/32 passed (7.94 s) in `build_check` and 30/30 (7.85 s) in `build_output`, plus a per-GPU × per-API dispatch matrix: OpenCL, CUDA and Vulkan all `COMPLETE` on the NVIDIA GPU; Vulkan `COMPLETE` on the Intel Arc A380 and AMD RX 6400 with OpenCL also complete there; CUDA pinned to non-NVIDIA GPUs returns an honest `ERROR (error_code=6)` rather than faking success. The new `daemon_dispatch` test exercises real daemon IPC dispatch for all three backends including element-range partitioning across physical GPUs. The SYCL backend remains an honest stub — no oneAPI runtime exists on the host. This is dated bench evidence for that host, covering only the embedded reference kernel, not arbitrary workloads, graphics paths, DMA-BUF/P2P transfers, hotplug, or MTT hardware.

The source changelog's 0.7.24 known-issues entry records a PCI enumeration reference-lifetime fix that still needs a clean-boot hardware check on the host where it was found; the 0.7.28 entry does not restate it. The 2026-10-25 bench run (ctest 27/27, including `uapi_probe`, on the three-vendor bench host) does not substitute for that check on the affected machine. Do not turn this source-level fix into a claim of completed physical validation.

## Package state

This docs repository's `package/` directory contains **0.7.53** RPM, DEB, AppImage, tarball and Flatpak artifacts matching the documented source version. The `mvgal-packages` Jenkins run produced the multi-format artifacts covering `fedora-43/44/45`, `fedora-eln`, `fedora-rawhide`, `rhel` and `epel` 8–10, `almalinux-9/10`, `almalinux-kitten-10`, `centos-stream-8/9/10`, `amazonlinux-2023/2027`, `opensuse-leap-16.0`, `opensuse-tumbleweed`, `mageia-9/10` and `openeuler-22.03/24.03` on x86_64 and aarch64. Chroots that cannot build for environmental reasons — `openeuler-20.03` (CMake 3.17), `mageia-8` (end of life), `mageia-cauldron` (mirror failures), `epel-7`/`rhel-7` (archive gone), `centos-stream+epel-next-8` (unreachable metadata) and `custom-1` (empty chroot) — were removed from the project instead of being left permanently red. Its package README and individual manifests should be consulted for exact contents. Presence here does not establish that a remote repository has published the same version or that the artifacts have passed hardware validation.

## Further reading

- [Architecture](ARCHITECTURE.md) and [Codebase Map](CODEBASE.md)
- [Hardware Compatibility](HARDWARE_COMPATIBILITY.md)
- [Build Guide](BUILD.md)
- [Troubleshooting](TROUBLESHOOTING.md)
- [Source changelog mirror](CHANGELOG.md)

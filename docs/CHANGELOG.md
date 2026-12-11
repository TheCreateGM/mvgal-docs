---
tags: [mvgal, changelog, reference]
aliases: [Changelog, Release Notes]
mvgal_version: "0.7.53"
mvgal_verified: 2026-12-12
mvgal_role: reference
mvgal_order: 13
---

# Changelog

All notable changes to MVGAL (Multi-Vendor GPU Aggregation Layer) are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/),
and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [0.7.53] - 2026-12-12

Media-placement release. The daemon now answers media planning itself —
`mvgal media-plan` on the CLI and the `plan_media` JSON method — by running
the GPL `mvgal-media` helper across a process boundary rather than linking
it, and split plans accept operator-supplied weights. The toolchain gained
`exp2`/`log2` math builtins across every backend.

### Added

- **Daemon media-placement IPC.** `mvgal media-plan --codec C --job
  dec|enc [--mode best|lowest-power|split] [--jobs N] [--exclude LIST]
  [--max-score S] [--width W --height H] [--json]` and the JSON control
  method `plan_media` answer media placement through `mvgald`. The planner
  is GPL-3.0-only and the daemon is MIT, so the daemon does not link it:
  `runtime/daemon/media_plan.{hpp,cpp}` executes the installed `mvgal-media`
  helper across a process boundary (argv built from closed-set, validated
  values; never a shell) and relays its plan on both protocols with identical
  results. A helper "no capable GPU" answer (exit 1) is a valid impossible
  plan, not a transport error; a missing helper is NOT_FOUND, a 10 s overrun
  is TIMEOUT, and malformed helper output is a hard error so a broken tool
  can never produce a fabricated placement. Covered by
  `test_media_plan_ipc` (28 assertions, real-hardware relay agreement
  included); protocol documented in source `docs/IPC_PROTOCOL.md`.
- **Native `MEDIA_PLAN` message (80).** The binary `'MVGL'` protocol carries
  the same query as fixed `IpcMediaPlanRequest` → `IpcMediaPlanResponse`
  structs (`runtime/daemon/ipc_server.hpp`); an optional
  `IpcMediaPlanWeights` trailer (`char spec[256]`) carries split weights and
  old peers that send only the request are read as "no weights".
- **Weighted media job split.** `mvgal-media plan --mode split --weights
  SPEC` (or `MVGAL_MEDIA_SPLIT_WEIGHTS`) applies relative operator weights
  to the split shares instead of an equal division: comma-separated
  `gpu<index>=<weight>` or `*=<weight>` entries, weights 1..1000, later
  entries override earlier. Allocation reserves one job per selected GPU and
  distributes the rest by largest remainder in deterministic score order;
  the reason is tagged as operator-sourced with a `weighted` suffix. The
  daemon accepts the same `--weights` on `mvgal media-plan`, validates the
  grammar before executing the helper, and carries it as an optional
  `IpcMediaPlanWeights` trailer; `plan_media` takes it as a `weights`
  string. Weights are a relative preference, never a throughput prediction.
- **Toolchain math builtins `exp2` and `log2`** across the host interpreter,
  semantic/lowering paths, C backend, LLVM IR backend, PTX backend and
  SPIR-V backend, with toolchain coverage exercising both functions.

## [0.7.52] - 2026-12-05

Toolchain/language and scheduler-correctness release. The `.mvg` language
gained a real multi-paradigm host layer, executable `.mvgt` tests, media/VA-API
routing was hardened and measured, and daemon throughput projection became
size-aware instead of blending samples from different workload sizes.

### Added

- **Enforced toolchain configuration semantics.** `shader.stage` accepts only
  the implemented compute stage; `shader.target` accepts backend names and
  feeds single-target codegen (precedence `target.backend` >
  `backends.prefer` > `shader.target`); `linker.strip = true` omits the IR
  `source` provenance record; `linker.dedup = true` folds identical duplicate
  `struct` declarations across merged modules; and `platform.libdir` is part
  of the emitted `*.mvgal-loader.json` contract. Covered by regression checks
  in `test_toolchain.sh`.
- **MVGAL language multi-paradigm layer.** Immutable `let` bindings (explicit
  or inferred type), expression-bodied functions, the `|>` pipeline operator,
  flat host records (`struct`) with uniform-function-call method syntax,
  declarative `select ... from gpus` device queries, a `@host` interpreter
  (`mvgalc run`), and executable `.mvgt` tests via `expect = run`.
- **`mvgalc test` executes assertions.** Cases with `expect = run` now run the
  named `@test`/`@host` entry after compilation, or directly for a host-only
  module with no kernel entry point.
- **Formal EBNF and semantics reference** for the language, including honest
  limits of the host and GPU subsets, in source `docs/MVGAL_LANGUAGE.md`.
- **Checked-in language examples** (procedural, functional, object/UFCS,
  host-script/query, virtual ISA) and an executable `.mvgt` test project,
  exercised by the toolchain test suite.
- **GStreamer VA-API routing test** (`test_gst_vaapi_route.sh`): a real gst
  `va` plugin H.264 decode under `LD_PRELOAD` of the wrapper proves placement
  in both directions — forced onto an H.264-capable node decodes, forced onto
  the decode-incapable AMD node fails — and auto mode completes. Node
  selection comes from `mvgal-media list --json`, never hardcoded.

### Fixed

- **Tools-only CMake configurations** (`MVGAL_BUILD_API=OFF` and
  `MVGAL_BUILD_RUNTIME=OFF`) failed to link `tools/mvgal-media`: the
  `mvgal_media` static library lived inside `src/userspace/`, which those
  configurations do not add. The planner now lives in `src/userspace/media/`
  and is added before its consumers whenever tools or the userspace layers
  are built; tools that need in-tree targets skip with a message instead of
  linking system copies.
- **Toolchain module merge dropped declarations.** `struct` and global
  declarations were lost on the `check`, `ir`, `compile` and `build` paths, so
  record-using programs failed with "unknown struct" even though the same
  code ran under `mvgalc run`. Structs, globals and include provenance now
  merge everywhere (`mergeModules` and `compileModules` share one
  implementation).
- **Multi-input `mvgalc check`/`ir`/`compile` duplicate includes.** A shared
  `@include` was parsed once per root and then rejected the user's own code
  with "duplicate definition". Input files now share one include-visit set,
  matching the project build path.
- **`loader.*` and `interop.*` configuration keys could be silently dropped**
  when an `sdk.musa` key parsed earlier orphaned the `else if` chain that maps
  those keys. The raw settings map still recorded them, so `mvgalc config
  --json` looked correct while the loader manifest was wrong.
- **`sdk.*` keys resolved to the SDK root itself.** Each key now resolves the
  documented tool inside the root (`bin/nvcc`, `bin/llc`,
  `compiler/latest/bin/ocloc`, `bin/mcc`, ...), relative roots resolve against
  the configuration file's directory, and a configured root that does not ship
  the tool is a hard error instead of a silent PATH fallback.
- **`mvgalc ir` never emitted the `source` provenance record**, so
  `linker.strip` had nothing to strip.
- **`vaapi_wrapper` libva symbol resolution.** The wrapper submitted accounting
  for every VA call but always used `gpu_mask = 1` and never changed the render
  node; it now routes at display creation — the only point where a VA display
  can be placed — and uses the selected index for accounting. It also resolves
  the real libva symbols by dlopening `libva.so.2`/`libva-drm.so.2` when
  `dlsym(RTLD_NEXT)` fails, because GStreamer loads plugin objects with
  `RTLD_LOCAL` and every `vaInitialize` under gst returned -1 ("unknown libva
  error"). FFmpeg only worked because it links libva globally.
- **`test_dmabuf_timeline` cross-vendor synchronization validation.** Orders
  the writer/reader dependency with an opaque-fd timeline semaphore exported
  on one device and imported on the other, 8 rounds per ordered pair with no
  `vkQueueWaitIdle` and no host fence wait on the writer. The writer kernel
  embeds a deterministic LCG busy loop and a round-specific pattern, so a
  broken cross-device ordering reads the previous round's data and fails
  deterministically. Measured on the three-vendor bench: AMD→Intel completes
  all 8 rounds; NVIDIA rejects Mesa-exported timeline fds and Mesa rejects
  NVIDIA's.
- **Scheduler throughput projection is size-aware.** It now fits elapsed time
  against element count per GPU/API instead of blending measurements from
  different workload sizes with a single EWMA; the old projection could
  over-estimate a 33M-element run by roughly 20x after samples from small runs.
  Stencil projections use whole K-step totals (not a per-step projection
  multiplied by K), and a coverage guard refuses to extrapolate a sample more
  than one power-of-two away from the target. Verified end to end on the
  three-GPU host: 322–325 ms projected split vs 403 ms measured, 234–240 ms
  projected single vs 296 ms measured.
- **CUDA/Vulkan backend launch details.** The CUDA backend queries
  `cuFuncGetAttribute` for the kernel's maximum threads per block and clamps
  the launch configuration; the Vulkan backend reads `OpExecutionMode
  LocalSize` from the SPIR-V module and uses it to compute dispatch group
  counts. Device-group creation initializes the temporary index array before
  use, fixing undefined behavior in `mvgal_device_group_create`.

## [0.7.51] - 2026-12-05

Custom toolchain and media-placement release. `mvgalc` compiles the `.mvg*`
source/IR/virtual-ISA family to real vendor inputs; the media stack probes
VA-API capabilities per render node and plans placement instead of pretending
a unified VA-API device exists.

### Added

- **Custom compiler toolchain `mvgalc`.** C++20 compiler in `src/toolchain/`
  with parser, semantic analysis, IR, lowering, and PTX/cubin/fatbin,
  LLVM IR/AMDGPU, SPIR-V/GEN, OpenCL C and MUSA backends. Strict schemas for
  all 33 `.mvgal-*` configuration extensions, device probing and
  weighted/aligned planning. Documentation in source `docs/MVGALC.md`,
  `MVGAL_LANGUAGE.md`, `MVGAL_CONFIG.md`, `MVGAL_PIPELINE.md`,
  `MVGAL_BACKENDS.md`, and `MVGAL_EXTENDING.md`.
- **Cross-GPU stencil benchmark.** `benchmarks/bench_stencil.sh` drives the
  daemon's multi-step stencil path on real GPUs — boundary-mode correctness
  sweep (zero/clamp/wrap all match the single-GPU reference) and
  partitioned-vs-best-single timing. Measured on the project host: the 3-GPU
  split is 1.25–1.80x slower because the slowest chunk bounds the run; raw log
  in `benchmarks/results/2026-12-03-stencil-opencl.txt`.
- **Media placement API and planner.** `include/mvgal/mvgal_media.h`,
  `src/userspace/media/mvgal_media.c` and `mvgal_media_probe.c`. The probe
  reads VA-API profiles and entrypoints per DRM render node plus the sysfs
  display topology; the planner filters by codec and direction, honours an
  exclusion mask and a score ceiling, breaks ties deterministically, and
  reports an impossible request as impossible with a reason.
- **`mvgal-media` tool and man page.** `list`, `plan`, `--json`, `--mode
  split`, `--exclude`, `--max-score`, `--width/--height`. Exit 0 when a
  placement exists, 1 when no GPU reports the capability, 2 for usage or
  probe errors.
- **VA-API node routing in `libmvgal_vaapi.so`.** `vaGetDisplayDRM()` opens
  the GPU chosen from the probed inventory (`MVGAL_VAAPI_TARGET=auto|decode|
  encode|index:N|node:PATH`), closing the routed fd at `vaTerminate()`.
  `MVGAL_VAAPI_ROUTE=0` keeps the application's node.
- **`test_media_plan`** (63 assertions): capability-first selection, exclusion,
  score ceiling, resolution limits, deterministic ties, even split, cap parser
  rejection and VA/V4L2 mappings.
- **Operator capability overrides for media.** `mvgal_media_apply_operator_caps()`
  and the `MVGAL_MEDIA_OPERATOR_CAPS` environment loader
  (`src/userspace/media/mvgal_media_operator.c`). Overrides are grant-only
  (codec/direction flags and an optional max resolution), flip codec-table
  provenance to `MVGAL_MEDIA_SRC_OPERATOR`, and treat a spec syntax error or
  unknown selector as a hard error so a config typo cannot silently grant
  nothing. `mvgal-media` reports `source=operator` for overridden GPUs.
  18 new assertions (81 total, 0 failures).
- **Meson parity for the media stack.** `libmvgal_media`, `mvgal-media` and
  `test_media_plan` build and pass under Meson as well as CMake.
- **License metadata convergence.** Per-file SPDX identifiers normalized to
  the intended `-only` expressions (3 kernel headers said bare `GPL-2.0`,
  eight files said `-or-later`), and `License:` in the RPM specs,
  `conanfile.py` and `meson.build` now match the SBOM aggregate
  `(MIT OR Apache-2.0) AND GPL-2.0-only AND GPL-3.0-only AND MIT`.
- **Legacy packaging decision executed.** `src/pkg/debian/` and `src/pkg/dbus/`
  are maintained (contract in `src/pkg/README.md`); the drifted `src/pkg/rpm/`
  spec and the never-tested `snap/` and `flatpak/` trees were deleted.
- **Stale planning documents** (completion percentages from the 0.2–0.4 era)
  are bannered as historical snapshots and indexed under "Historical audits" in
  source `docs/INDEX.md`; nothing points at them for current status.

### Changed

- `professional/video_encoding.md` no longer claims a unified VA-API device,
  automatic OBS routing or cross-vendor surface transfer. It documents the
  real `mvgal-media`/LD_PRELOAD path, the tested FFmpeg case, and what is not
  implemented.

### Fixed

- `vaapi_wrapper.c` submitted accounting for every VA call but always used
  `gpu_mask = 1` and never changed the render node. It now routes at display
  creation, the only point where a VA display can be placed, and uses the
  selected index for accounting.
- The wrapper's `VAEntrypoint` values were 2 and 3 (IZZ and IDCT); encode is
  6/7/8. Corrected.
- VA profile decoding used stale constants: 19/21 are VP9 Profile0/2 (not
  HEVC) and 32/33 are AV1 Profile0/1 (33 is not AV1). The planner now maps the
  `va.h` values and the test pins them.
- The MVGAL virtual node `renderD131` was counted as a GPU; non-PCI DRM nodes
  are filtered.
- CUDA backend now queries `cuFuncGetAttribute` for the kernel's maximum
  threads per block and clamps the launch configuration, preventing launches
  that exceed the kernel's declared limit.
- Vulkan backend now reads `OpExecutionMode LocalSize` from the SPIR-V module
  and uses it to compute dispatch group counts, fixing launches that assumed a
  fixed local size.
- Device-group creation initializes the temporary index array before use,
  fixing undefined behavior in `mvgal_device_group_create`.

## [0.7.50] - 2026-11-29

Aggregation-primitives and presentation-path release: the cross-GPU
**stencil** and **prefix-scan** primitives land (closing the documented
"stencils not implemented; halo exchange absent" gap), the Vulkan layer
now intercepts `vkQueuePresentKHR` so frame pacing is on the real
presentation path for the first time, `mvgal restore-power-limits`
returns driver defaults, and the release gained an SBOM tool and a
deterministic source-tarball builder.

### Added

- **Cross-GPU stencil aggregation primitive** — the fourth
  data-parallel primitive and the first with a neighbourhood
  dependency. `include/mvgal/mvgal_stencil.h` and
  `src/userspace/execution/mvgal_stencil.c` implement a 1-D stencil of
  arbitrary radius (up to `MVGAL_STENCIL_MAX_RADIUS` = 8) with
  `ZERO`/`CLAMP`/`WRAP` boundary modes, explicit halo resolution
  (`mvgal_stencil_halos`), multi-iteration Jacobi-style stepping,
  per-run halo-traffic statistics (`mvgal_stencil_stats_t`) and a CPU
  reference (`mvgal_stencil_step_ref`, `mvgal_stencil_reference_run`).
  Chunk boundaries need values the owning GPU does not hold, so halo
  exchange is the primitive's contract, not a kernel detail. Every
  vendor backend implements the same contract — `AUTO_STENCIL_1D`
  (portable; the scheduler picks the device), `OPENCL_STENCIL_KERNEL`,
  `VULKAN_STENCIL_COMPUTE` (a real compute pipeline built from
  `src/tests/tests/integration/shaders/mvgal_stencil.comp`) and
  `CUDA_STENCIL_KERNEL` (PTX) — with ghost cells resident on the device
  between steps, so a multi-step run crosses the bus twice per step in
  total rather than once per element. The scheduler's
  `StencilRunExecution` drives the step loop, resolves each ghost from
  the neighbour chunk (or the boundary rule at the ends of the global
  range) and verifies the result against `mvgal_stencil_reference_run`.
  Split grains are weighted for a stencil differently from an
  element-wise kernel: the halo makes per-chunk work slightly
  superlinear, so a single throughput measurement is preferred and a
  10% floor keeps a small GPU from being handed a chunk whose halo cost
  exceeds its share. Client: `mvgal-exec --op stencil --iterations N
  --coeff A,B,C --boundary zero|clamp|wrap` over the v2
  `SUBMIT_WORKLOAD` payload. Tests: `test_stencil` (unit, 4229
  assertions) and `test_stencil_dispatch` (integration, 20 checks).
  Measured on the three-GPU host: 1M elements over 20 steps across AMD
  RX 6400, NVIDIA RTX 3050 and Intel Arc A380 verifies with max
  absolute error 0 and 120 halo values exchanged; 8M elements over 50
  steps likewise.
- **Cross-GPU prefix-scan aggregation primitive** — the third
  data-parallel primitive after map and reduce, and the one neither
  can express (every output element depends on all inputs before it).
  `include/mvgal/mvgal_scan.h` and `src/userspace/execution/mvgal_scan.c`
  implement the standard three-phase distributed scan: per-chunk local
  scan, a host-side exclusive prefix of the chunk totals, then an
  offset applied to each chunk's local scan — the cross-GPU offset
  propagation that turns G independent per-GPU scans into one exact
  global scan. Inclusive and exclusive modes, empty chunks, uneven
  splits and partition validation (a partition that does not tile
  `[0, n)` is rejected). A device supplies its own on-GPU local scan
  through `mvgal_scan_local_fn`; `mvgal_scan_local_ref` is the default
  and the correctness oracle. Built into `mvgal_core` (CMake and
  Meson); exercised by `test_prefix_scan` (1238 assertions across a
  matrix of sizes, chunk counts and both modes, exact integer checks,
  cross-chunk offset propagation), clean under `-Wall -Wextra` and
  ASan/UBSan.
- **Frame pacing is on the presentation path.** `steam/mvgal_frame_pacer.c`
  gained the synchronous slot API `mvgal_fp_acquire_slot()` (blocks
  until the next refresh-aligned slot, never delays a late frame),
  `mvgal_fp_set_enabled()`, `mvgal_fp_is_enabled()`,
  `mvgal_fp_get_refresh_hz()` and `mvgal_fp_get_frame_interval_ns()`.
  The asynchronous queue path was corrected: it derived every target
  from a timestamp the release thread only updated after waking, so
  queued frames collapsed onto one target; the two paths now use
  separate deadline chains. The Vulkan layer (`vk_layer.c`) now
  intercepts `vkQueuePresentKHR`: it counts every present and, with
  `MVGAL_FRAME_PACING=1`, holds the present back on the refresh-aligned
  slot before forwarding to the driver. Refresh rate comes from
  `MVGAL_REFRESH_HZ`, otherwise the connected DRM output's mode
  (libdrm), otherwise 60 Hz. `mvgal_vk_layer_present_count()` and
  `mvgal_vk_layer_paced_present_count()` expose the counters. The pacer
  is now a static library (`mvgal_frame_pacer`) shared by the daemon
  and the layer so both use one slot implementation. New tests:
  `test_frame_pacer` (43 assertions) and `test_vulkan_present_pacing`
  (a real headless swapchain through the layer, with a control run that
  switches pacing off at run time).
- **`mvgal restore-power-limits`** — new CLI command (IPC message
  `RESTORE_POWER_LIMITS` = 66) puts the driver's default power limit
  back on every GPU. Needed because a cap outlives the daemon that
  wrote it.
- **`mvgal-caps` indexes devices by DRM card number** — the same order
  the library and the daemon use — and reports the card number in its
  JSON output, so one index means one GPU in every tool.
- **Software bill of materials.** `scripts/mvgal_sbom.py` audits the
  per-file SPDX identifiers against a per-tree policy and emits
  CycloneDX 1.5 and SPDX 2.3 documents; `test_sbom` checks both
  documents, the sha256 of every listed file, that generated files
  (kbuild's `*.mod.c`, CMake and cargo output) are not audited as
  sources, and that a hand-written file without a header still fails.
  Packages ship the CycloneDX document at `share/mvgal/sbom/mvgal.cdx.json`.
- **`scripts/mvgal-dist.sh`** builds the release tarball: deterministic
  (sorted names, fixed ownership and mtime — two runs hash identically),
  complete (tracked files plus untracked non-ignored files, so a tree
  with uncommitted work still produces a tarball that matches itself),
  and self-checking (the extracted tarball configures, builds and
  passes the stencil test). Records the SHA-256 in `dist/` and can
  write it into `packaging/arch/PKGBUILD` (`--update-pkgbuild`).
- **`bindings_protocol_conformance` test**
  (`src/tests/tests/test_bindings_protocol_conformance.sh`): a static
  check that each ported language binding's frame magic, protocol
  version and header size still match the daemon's, and that every
  method name a binding sends is one the daemon dispatches. The
  bindings speak the JSON control protocol over the socket without
  linking the C library, so the protocol constants they hard-code are
  the ABI that can drift; the test needs no daemon, no hardware and no
  toolchain. Bindings never ported are reported as such and cannot
  pass.
- **`test_caps_json_valid`** now reports the loader-sandbox section as
  skipped when the `unshare` bind did not take effect, instead of
  failing with a message that blamed the tool; it also proves the
  namespace really took effect and keeps stdout free of anything but
  the JSON document.

### Fixed

- **Go binding missing `go.mod`.** `.gitignore`'s `*.mod` rule (there
  for kbuild's object metadata) also matched `bindings/go/go.mod`, so
  the file was never committed and `bindings_smoke` failed on a clean
  checkout.
- **RPM spec and Arch PKGBUILD could not build from a source archive.**
  `%setup -n mvgal-v%{version}` did not match the directory both GitHub
  tag archives and the release tarball produce (`mvgal-%{version}`), so
  `%prep` failed before compiling; `packaging/arch/PKGBUILD` had the
  same class of bug (`cd "$srcdir/$pkgname"` vs the extracted
  `$pkgname-$pkgver`, and `package()` installing from paths CMake does
  not create). `package()` now installs through `cmake --install`, so
  the package layout is the project's install rules by construction.
- **IPC read throttle.** `IpcClientConnection::readMessageHeader()`
  slept 10 ms per empty read, throttling the daemon loop and every
  multi-step workload with it (a stencil step cost ~110 ms). It now
  reports MESSAGE/NONE/CLOSED, the loop polls at 1 ms while work is
  running, and a step costs ~7 ms.
- **Meson `test_vulkan_layer_submit` missing build edge.** The test
  executable links the Vulkan loader, not `libVK_LAYER_MVGAL.so`, so a
  fresh `meson test` left the layer unbuilt and the loader silently
  skipped the implicit layer. The test now declares
  `depends : [libvk_layer]`.
- **Vulkan layer manifest `library_path`.** The literal
  `"libVK_LAYER_MVGAL.so"` resolved through the system library path, so
  layer tests exercised the *installed* library instead of the build
  under test. The template now takes `@MVGAL_VK_LAYER_LIBRARY_PATH@`;
  the installed manifest keeps the bare soname and a build-tree manifest
  points at the built library.
- **Unstable GPU enumeration order.** `readdir()` order is not stable
  across boots; on the test host it produced Intel, AMD, NVIDIA while
  the daemon's registry reported NVIDIA, Intel, AMD, so `mvgal
  list-gpus` printed indices that did not match the commands beside
  them. Enumeration is now sorted by DRM card number; `mvgal list-gpus`
  prints the PCI address next to every GPU; `test_gpu_detection`
  asserts the ordering.
- **Power-curve cap silently rejected below the driver minimum** (30 W
  × 30% = 9 W against a 20 W floor) left the GPU at 70 W while the
  configuration claimed it was capped. Requests are now clamped to the
  driver-published range (NVML constraints on NVIDIA,
  `power1_cap_min`/`power1_cap_max` on the DRM drivers). Disabling
  capping now also restores the driver default — previously only the
  PSU-budget controller did — and the daemon's JSON power status
  reports `curve_requested_mw`, `curve_applied_mw`, `curve_clamped`
  and `curve_unsupported` per GPU.
- **RPM `%post` stale ICD cleanup.** A leftover `mvgal_icd.json` in
  `/usr/local/share/vulkan/icd.d` or `/etc/vulkan/icd.d` (in addition
  to `/usr/share/vulkan/icd.d`) is now removed — a manifest in a
  loader-scanned directory is loaded by every Vulkan application, and
  through pressure-vessel by every game inside Steam.
- **RPM/SBOM plumbing.** The spec no longer embeds a literal `%install`
  in a comment (rpm parsed it as a real marker); the SBOM audit uses
  python3 and py3.6-compatible `subprocess` calls and ignores kbuild
  `.o.d` depfiles; the SRPM tarball prefix and fat LTO objects were
  fixed in `scripts/mksrpm.sh`/`mvgal-dist.sh`.

## [0.7.49] - 2026-11-28

Verification-and-correctness release: real-hardware microbenchmarks and a
Proton smoke test were added, the language bindings were brought to a
verified state (Ruby and Java ported to the JSON protocol, a pure-JS Node
client), `find_package(MVGAL)` / Conan 2 / Bazel bzlmod consumers are
supported, and a DMA-BUF GPU→GPU copy corruption found by the new
microbenchmark was fixed.

### Added

- **Multi-GPU microbenchmarks (`mvgal-microbench`).** Measures cross-GPU
  bandwidth, latency and fence sync over the library's own transfer paths,
  labelling each row's transport (`dmabuf-pair` vs `cpu-staged`) and gating
  on data-integrity hashes, never on throughput. ctest `microbench_matrix`;
  first real numbers in the source's `docs/BENCHMARKS.md` (RX 6400 → RTX
  3050/A380 on the measured PASS DMA-BUF pairs at 4.4–5.3 GiB/s kernel
  splice; host-staged fallbacks 10–12 GiB/s; 61 ns fence round trip).
- **CUDA compute smoke.** ctest `cuda_compute_smoke` compiles a real
  nvcc-built 1M-element vector add, runs it under
  `LD_PRELOAD=libmvgal_cuda.so`, and CPU-verifies the GPU results while
  asserting the wrapper reports the honest native device count. PASS on the
  RTX 3050 (CUDA 13.2, driver 620.73.04); self-skips without nvcc/libcuda.
- **`find_package(MVGAL)` consumer support.** `mvgal_core` is installed and
  exported as `MVGAL::mvgal_core` with package config/version files
  (`cmake/MVGALConfig.cmake.in`), verified with a downstream CMake project.
  Environment-variable layering was extended: `MVGAL_THERMAL_AWARE`,
  `MVGAL_POWER_AWARE` and `MVGAL_REPLICATE_THRESHOLD` (K/M/G suffixes) now
  override config files in the C library (`mvgal_config_load*` *and*
  `mvgal_config_init`); the C load balancer gained a real power-headroom
  penalty on the previously inert `power_aware` flag; and the daemon's
  `scoreGpu` gates its thermal penalty on `MVGAL_THERMAL_AWARE` and applies
  a new hwmon/NVML-backed power factor (`GpuCapabilities.tdpWatts` from
  `power1_max`, µW/mW unit-normalised per driver convention).
- **`docs/CONFIGURATION.md` rewritten** as the complete reference: every one
  of the ~70 `MVGAL_*` environment variables actually read by the code
  (activation, strategies, per-backend trios, daemon/IPC, paths,
  sandboxing, CCL, diagnostics), both `[mvgal.conf]` parser scopes
  (`[core]`/`[power]` for mvgald vs the C config sections), precedence
  rules, and explicit "written-but-not-read" honesty notes for
  `MVGAL_ENABLED`/`MVGAL_GPUS`/`MVGAL_LOW_LATENCY`/`ENABLE_MVGAL`.
- **Conan 2 recipe and Bazel bzlmod integration.** `conanfile.py`
  (`conan create` verified end-to-end, including a CMakeDeps consumer
  project) and `MODULE.bazel` + `BUILD.bazel` + `.bazelrc` (`bazel build
  //:mvgal` verified with bazel 9.3.3 via rules_foreign_cc). Hunter
  consumers use the same exported CMake config; no fake ports were added.
- **Python CI/diagnostics driver `scripts/mvgal_ci.py`** (stdlib only):
  `report` collects host/kernel-module/daemon/GPU facts to JSON, `test`
  builds, runs ctest and serially retries load-flaky tests (distinguishes
  a proton_smoke timeout under `-j$(nproc)` from a real regression).
  Referenced from `docs/BUILDING.md`.
- **32-bit library build verified.** `cmake -DCMAKE_C_FLAGS=-m32` builds
  `libmvgal_core.a` and a 32-bit consumer links and runs (`-m32` fallout in
  `coherency.c` fixed: unconditional `__builtin_ia32_clflush` replaced by a
  CPUID-gated `clflush` with a barrier fallback; `mvgal_core` no longer
  gated behind `MVGAL_BUILD_API` so daemon-less/32-bit builds exist).
- **Language-binding smoke test and binding repairs.** ctest
  `bindings_smoke` starts mvgald on an isolated socket and runs each
  binding's own client: python, go and rust pass; **ruby and java were
  ported** from a 16-byte `MVGA` binary framing the daemon never
  implemented to the JSON control protocol, and a **pure-JS Node client**
  (`bindings/nodejs/mvgal.js`) replaced the unbuildable napi addon as the
  package entry point — all three verified live. The seven bindings still
  on legacy framing are listed as non-functional in the new
  `bindings/README.md` (6 pass / 0 fail / 8 skip on the validation host).
  Two transport bugs fixed en route: ruby `SO_RCVTIMEO` timeval packing
  (EINVAL) and node's response reader breaking on the daemon's post-reply
  telemetry stream.
- **`mvgal-caps` display-ownership detection.** Every device now reports
  `display: active|inactive|unknown` with sysfs evidence (`boot_vga`,
  connector `status`) in `display_detail` — a tri-state, never a guess.
  Fixture-tested in `test_caps_scan`/`test_caps_json_valid` and verified
  live (AMD HDMI-active, NVIDIA/Intel inactive).
- **Steam/Proton smoke test (spec section 12).** ctest `proton_smoke`
  builds a Win32 Vulkan compute app (MinGW, 64-bit and 32-bit), runs it
  under the installed Proton Experimental runtime and asserts layer
  discovery and interception inside the game process, CPU-verified
  compute dispatch on every vendor device the winevulkan host exposes,
  NTSYNC coexistence and the WoW64 32-bit path, plus a layer-disabled
  control run. All 8 sub-checks pass on the three-vendor host (Proton
  Experimental, `ntsync: up and running`, kernel 7.3.6).
- **Device-side reduction (`AUTO_REDUCE_SUM`).** A two-phase tree
  reduction (64-wide workgroups, local-memory tree, ping-pong partials)
  runs natively on OpenCL, Vulkan (GLSL→SPIR-V, 12-byte push constants) and
  CUDA (hand-written PTX); the scheduler validates each backend total
  against a CPU reduction (tolerance 1e-3) and, for `api=AUTO`, compares
  pooled partitioning against a best-single-GPU run before committing.
  ctest `reduce_dispatch`; logs in `docs/hardware_logs/2026-11-28/`.
- **`MVGAL_VULKAN_VALIDATE=1`** enables the Khronos validation layers on
  the daemon's direct Vulkan execution backend.

### Fixed

- **DMA-BUF GPU→GPU copy data corruption** (found by `mvgal-microbench`):
  `mvgal_dmabuf_copy_gpu_to_gpu()` never seeked the destination fd in the
  splice loop and returned `MVGAL_SUCCESS` whenever *any* byte had moved,
  so short transfers silently left destination tails stale; the sendfile
  path likewise treated partial progress as completion. Both loops now
  advance both fds to the requested offsets, must transfer exactly `size`
  bytes, and otherwise fall through to the staged CPU copy. Regression
  gate: ctest `microbench_matrix` (integrity hashes over 32 MiB buffers on
  every ordered GPU pair).
- The Vulkan reduce path returned 0 on all three vendor drivers:
  inter-dispatch storage dependencies inside one command buffer are not
  implicit, so a `vkCmdPipelineBarrier` (shaderWrite→shaderRead,
  compute→compute) now separates every reduce dispatch stage.
- The NVIDIA execution path crashed in `vkUpdateDescriptorSets`
  (`libnvidia-glcore`) because reduce descriptor writes left
  `dstArrayElement`/`pNext` uninitialized; all write sites are now fully
  zero-initialized.
- Fixed a `clReleaseEvent` use-after-free in the OpenCL reduce execution
  and a `VkDescriptorSetAllocateInfo.pSetLayouts` pointer-vs-array
  descriptor-layout validation error in the Vulkan path.
- Kernel UAPI: `MVGAL_IOC_GET_CAPS` never published `p2p_matrix` (every
  pair read NONE, including the self-connectivity diagonal). The handler
  now converts the internal detection matrix into the UAPI byte encoding
  and same-GPU pairs report `MVGAL_UAPI_P2P_P2P`; verified live —
  `test_p2p_matrix` went from skip to pass, 3 GPUs, full matrix. Note for
  module installs: `xz -cf`-compressed `.ko.xz` files failed kernel-side
  decompression (`decompression failed with status 6`) on the Fedora
  kernel; the uncompressed `.ko` loads fine.
- `mvgal-exec` printed the hardcoded op name `ref_kernel` for every
  workload; it now reports the resolved contract op.
- Added the missing coherency implementation to CMake and Meson. Eleven
  `mvgal_coherency_*` functions were declared but absent from every
  library; the domain registry no longer leaks, and semaphore/destroy
  races are fixed.
- Implemented `mvgal_power_curve_set_profile` and `mvgal_psu_get_status`,
  and validated PSU capacity and margin bounds.
- Removed `src/userspace/power/power_curve.c`, which duplicated the power
  API and wrote sysfs while bypassing the initialized power manager. The
  PSU efficiency model moved into `power_manager.c`.
- DXVK and VKD3D bridges now fail when `dlopen` fails instead of returning
  a fabricated success.
- Fixed all remaining Clang userspace warnings, including format
  attributes and alignment-unsafe ELF casts; GCC and Clang builds now
  report zero compiler warnings.
- Fixed a default configure silently omitting three Vulkan integration
  tests: `WITH_VULKAN` was tested but never declared, so it defaulted to
  false even when Vulkan was detected. It now defaults to the detected
  support while an explicit `-DWITH_VULKAN=OFF` still disables those
  tests.

### Changed

- Aligned Meson, packaging trees, kernel NTSYNC string, bindings, REST
  server and Gentoo ebuild on version 0.7.49.
- Removed five tracked prebuilt ELF binaries; they are now built from
  source and ignored by git.
- Replaced emoji status markers with words throughout authored tracked
  text and rewrote `docs/INDEX.md` around the current status documents.
  Vendored upstream sources remain byte-identical.
- Added `test_coherency` (102 assertions) and `test_power_api` (42
  assertions).

## [0.7.48] - 2026-11-22

Control-surface and protocol release: the daemon gained real fan control,
voltage-offset control and PCI runtime-PM parking (each with config keys, CLI
commands, IPC messages and hardware read-back), a system-wide PSU power-budget
allocator, and a JSON control protocol that makes the language bindings
functional for the first time. Cross-API dispatch (`api=AUTO`) lets one
workload's chunks resolve to different vendor backends, and a kernel memory-path
defect that killed the daemon on any allocation request was fixed.

### Added

- **Fan control, voltage-offset control and PCI runtime-PM parking, with
  hardware-verified outcomes.** Fan control (`enable_fan_control`,
  `mvgal set-fan-control on|off [gpu|all]`, `set-fan-speed`, `set-fan-curve`,
  `set-fan-profile`, `fan-status`, IPC 54–57) drives the hwmon
  `pwm1`/`pwm1_enable`/`pwm1_policy` pair per GPU. `pwm1_enable` decides who
  owns the fan, so MVGAL writes it only on opt-in, on an explicit duty change
  under a non-direct mode, or on hand-back — previously `applyFanControl()`
  wrote `pwm1` on every poll regardless of mode, fighting firmware on boards
  in modes 1/2/4. Hand-back restores a previously *observed* BIOS mode (`2`)
  when there is one and the driver's automatic mode (`3`) when there is not.
  An applied curve is held until the curve value moves outside
  `fan_hysteresis_percent` (default 5), so a GPU hovering near a curve knee
  does not re-write the fan every poll. Curves are per GPU and come from
  config (`fan_profile`, `fan_curve`, `fan_poll_interval_ms`) or live request,
  and are deliberately not persisted to `pwm1_auto_transactions`, which is
  hardware owned by the firmware. On NVIDIA, where NVML has no `pwm1_enable`,
  enabling fan control is refused rather than emulated. **Voltage offsets**
  (`voltage_offset_mv`, `mvgal set-voltage-offset <mV> [gpu|all]`,
  `voltage-status`, IPC 58–59) implement the one interface that exists:
  amdgpu `pp_od_clk_voltage`, read-table → per-level `v` → `w` commit →
  re-read-and-compare, since the attribute is write-only and a partial edit
  would zero every level not resent. **PCI runtime-PM parking**
  (`mvgal park [gpu]`, `unpark`, `park-status`, `set-pci-runtime-pm`,
  `allow_d3cold_override`, IPC 64–65) writes `<pci>/power/control`; "parked"
  is reported only when the kernel's read-only `<pci>/power_state` reads
  D3hot/D3cold, replacing the previous literal `"unknown"` with a
  measurement. An explicit `mvgal park` is the operator's one-off decision
  and does **not** enable autonomous parking; `mvgal set-pci-runtime-pm on`
  is what does. Waking is never gated, is verified against `power_state`
  rather than the `runtime_resume` return value, and an `ACTIVE` transition
  will not overwrite a `power/control` MVGAL did not set. Every request
  returns one of `verified`, `written-unverified`, `refused`,
  `no-hardware-path`, `not-managed` or `bad-argument`; the CLI exits non-zero
  unless the hardware confirmed it. `written-unverified` is a real steady
  state, not a failure: on the live bench NVIDIA exposes only an aggregate
  fan sensor and the `pwm1`/`pwm1_target` pair has no shared contract. Measured
  per vendor in `docs/hardware_logs/2026-11-22/fan_vf_control.log` and
  `pci_runtime_pm.log`: AMD Navi 24 exposes `pwm1` (0–255) and `pwm1_enable`
  (mode 1, manual) but both are 0644 root:root, so an unprivileged duty write
  reports `refused`; NVIDIA GA107 exposes no hwmon under the function and NVML
  answers `NO_PERMISSION`; Intel DG2's `i915` hwmon exports only
  `temp1_input`/`fan1_input`, so it reports `no-hardware-path`. **No GPU on
  this bench exposes `pp_od_clk_voltage` or `gpu_od/`**, so every offset
  request reports `no-hardware-path` and the read-back-verify branch has never
  executed on real hardware. With the opt-in closed the fixed build ran ~24
  fan polls per GPU and left `pwm1`/`pwm1_enable` untouched by mtime. Tests:
  `test_fan_vf_control`, `test_fan_vf_e2e`, `test_pci_parking`,
  `test_pci_parking_e2e`. Docs: `docs/POWER_MANAGEMENT.md`,
  `docs/SPEC_COMPLIANCE.md` findings 13–17, `docs/MISSING_FEATURES.md`
  gates 3–4.
- **JSON control protocol for language bindings (`'MVGJ'`).** The daemon now
  speaks a second protocol on the same Unix socket: the same 28-byte frame
  header (seven `uint32` in network byte order) but with a UTF-8 JSON
  document as the payload instead of a packed C struct. A client picks the
  protocol with the magic in its first frame (`0x4D56474A` for JSON,
  `0x4D56474C` for the native binary protocol) and the daemon echoes it; the
  choice is fixed for the life of the connection. The reason is concrete:
  the native payloads are byte-exact structs, so every binding would have to
  redeclare each layout — and the bindings that shipped did, with a third
  protocol the daemon never implemented, so **none of the thirteen language
  bindings could talk to the daemon at all**. The JSON protocol is now the
  supported way for a binding to talk to MVGAL: 17 methods (`ping`,
  `query_devices`, `query_capabilities`, `get_statistics`,
  `get_power_status`, `get_fan_status`, `get_voltage_offset_status`,
  `get_parking_status`, `get_scheduling_mode`, `set_scheduling_mode`,
  `set_gpu_enabled`, `set_gpu_priority`, `submit_workload`, `wait_workload`,
  `workload_report`, `alloc_memory`, `free_memory`), the daemon's own error
  codes preserved in the reply, and no struct layouts to reproduce.
  Implementation: `runtime/daemon/json_api.{hpp,cpp}` (method dispatch over
  the same daemon objects the native handlers use, so the two protocols
  cannot drift) and `runtime/daemon/json_lite.{hpp,cpp}` (a small strict
  RFC 8259 subset parser/serializer written for this project, because the
  daemon is built on every mainstream distribution with no third-party
  dependency policy; the parser rejects trailing commas, comments,
  `NaN`/`Infinity`, unpaired surrogates and over-deep nesting). Specification:
  `docs/IPC_PROTOCOL.md`.
- **Go, Rust and Python bindings ported to the real protocol and verified on
  hardware.** `bindings/go/mvgal.go`, `bindings/rust/src/lib.rs` and
  `bindings/python/mvgal.py` now frame requests the way the daemon reads
  them, and all three were run against the live daemon on the three-vendor
  bench (AMD RX 6400, Intel Arc A380, NVIDIA RTX 3050): device query,
  capability query, a real `api=auto` compute workload that completed with a
  per-GPU chunk, and (Go) a memory allocation/free round trip.
  `bindings/go/cmd/mvgal-test` and `bindings/rust/examples/probe.rs` are the
  runnable proofs; both print only values the daemon returned and exit
  non-zero on failure.
- **The board's own fan-control mode is now reported.** `mvgal fan-status`
  shows a `hw-mode` column and the JSON report shows `hardware_mode`: the
  value of `pwm1_enable` as the *board* sees it (1 manual, 2 firmware,
  3 driver-automatic, 4 on-demand, -1 unreadable), which is a different claim
  from MVGAL's own `managed` flag. On this bench the AMD card reports
  `manual` with nobody driving it — exactly the case that `managed: false`
  alone hides. The field is also in the JSON protocol and in the native
  fan-status record.
- **System-wide PSU power-budget manager with per-GPU cap enforcement.**
  `mvgald` now turns the user-configured PSU ceiling into real per-GPU power
  caps instead of only lowering a DVFS clock ceiling. At each control tick it
  probes each GPU's hardware range (NVML
  `nvmlDeviceGetPowerManagementLimitConstraints`/`...DefaultLimit`, or hwmon
  `power1_cap_min`/`max`/`default`; Intel-style `power1_max` is treated as a
  fixed cap), computes `capacity × (100 − margin) − system_reserve`, and
  allocates it with weighted water-filling over the hardware minima. Thermal
  throttling releases a GPU's share to the rest of the pool; reductions are
  immediate and increases are slew-limited (`psu_budget_slew_percent`,
  default 10% of the GPU's max per tick). Caps are written through
  NVML/hwmon and **read back**: a silently clamped or permission-denied write
  is reported as not applied, with the DVFS fallback used only when no
  hardware write succeeded. Disabling enforcement or stopping the daemon
  restores the probed default limits. New `psu_system_reserve_watts` and
  `psu_budget_slew_percent` config keys, optional `mvgal psu-config <watts>
  <margin> [reserve]` third argument, new `mvgal power-status [--json]`
  (schema `mvgal-power`), new IPC `GET_POWER_STATUS`, and D-Bus
  `GetStatistics` keys for the budget and each GPU's allocated/applied cap.
  Tests: `test_psu_budget` and `test_power_budget_runtime`.
- **Cross-API dispatch (`api=AUTO`): one workload, chunks resolved to
  different vendor APIs.** The daemon can now split one element-range
  workload across GPUs running different APIs. A client submits the
  `AUTO_ELEMENTWISE` contract with `WorkloadApi::AUTO`; the scheduler
  resolves, per GPU, the backend with the best measured throughput that can
  consume the workload's program form (OpenCL: OpenCL C source or
  OpenCL-environment SPIR-V via `clCreateProgramWithIL` when the ICD
  supports it; Vulkan: a SPIR-V module; CUDA: PTX), rewrites the chunk to
  that backend's concrete API/op, and records the resolution per chunk in
  `Workload::ChunkInfo.api` / `IpcWorkloadReport.chunks[].api`. Selection
  lives in the pure, unit-tested `chooseAutoBackend()`
  (`runtime/daemon/partition_plan.hpp`): measured partition-chunk
  throughput first, single-dispatch second, and a one-shot cold-start
  rotation by GPU index when nothing is measured. A workload that resolves
  to one GPU falls back to plain single dispatch; the projected-time
  auto-fallback applies to AUTO with per-target resolved measurements; the
  `--verify` reference run uses the first chunk's resolved API. Backends
  never see AUTO: a request that reaches one unresolved is rejected. Clients:
  `mvgal-exec --api auto --partition` (new WORKLOAD_REPORT fetch printing
  each chunk's resolved API) and `mvgal-run --auto` (user kernel, forms
  combinable: `--kernel k.cl --spirv k.spv --ptx k.ptx` over the new 64-byte
  v2 `SUBMIT_KERNEL` format; the daemon accepts v1 and v2 payloads
  side-by-side). Tests: `test_partition_plan` extended; new hardware ctest
  `auto_dispatch`. Measured on the three-vendor bench: reference and
  multi-form user kernels both completed with chunks resolved to OpenCL
  (NVIDIA), Vulkan (Intel) and OpenCL (AMD); the multi-form pooled result
  matched the single-GPU reference exactly. Log:
  `docs/hardware_logs/2026-11-22/auto_dispatch.log`.
- **WoW64 filesystem redirection library + daemon tool**
  (`compat/wow64/wow64_fs_redir.{c,h}`, `tools/mvgal-wow64-redir`,
  `libmvgal_wow64_fs_redir.so`, unit test `test_fs_redir`). A standalone
  path-mapping service: Windows drive roots → host directories, tab-separated
  config (`/etc/mvgal/mvgal-fs-redir.conf`), inotify watch, and a private
  28-byte MVWR Unix-socket query protocol. Traversal above a mapped root
  (`..`) is rejected. Explicitly **not** connected to Wine/Proton: no Wine
  patches, filesystem-call hooks or handle translation exist.
- **DLL hotfix registry** (`compat/windows/mvgal_dll_shim.{c,h}`,
  `libmvgal_dll_shim.so`, unit test `test_dll_shim`): name → handler lookup
  with `dlsym` fall-through for unregistered names. Plumbing only: no DLL
  export set, no Wine loader integration.

### Fixed

- **A memory allocation killed the daemon — with a kernel oops behind it.**
  The kernel module never called `mvgal_memory_init()`, so the memory
  manager's slab cache was `NULL`; the allocation ioctl then called
  `kmem_cache_alloc()` with that NULL pointer, the kernel took a NULL
  dereference with IRQs disabled, and the calling process — the daemon,
  whichever client asked — was killed. The daemon's
  `MemoryManager::allocate()` reaches that ioctl, so *any* allocation
  request through either the native protocol (`ALLOC_MEMORY`, message 20)
  or the JSON protocol (`alloc_memory`) took the daemon down; a kernel bug
  reachable from userspace. Fixed on both sides: the module now initialises
  the memory manager, the scheduler and the synchronisation primitives in
  `mvgal_init()` and tears them down in `mvgal_exit()`; the kernel paths
  return `-ENODEV` instead of dereferencing a cache that does not exist; and
  user space asks first — the module reports which subsystems are live in
  its version reply (`MVGAL_UAPI_FEATURE_MEMORY_MANAGER` and friends), the
  daemon checks that bit before issuing an allocation or DMA-BUF import, and
  falls back to host memory with a log line when the kernel cannot serve the
  request. Regression test: `memory_alloc_e2e`
  (`src/tests/tests/test_memory_alloc_e2e.sh`), which drives both protocols
  and requires the daemon to still be answering afterwards.
- **The daemon's userspace copy of the kernel version struct was 12 bytes
  where the kernel's is 16**, so the `feature_flags` field could not be read
  at all. The struct now matches, and `KernelDevice` caches the feature mask
  when it opens the device.
- **The IPC device descriptor's `vendor` field carried the wrong values.** It
  is declared as an `mvgal_vendor_t` (PCI vendor ids), but the daemon filled
  it with the registry's internal 1..4 code, so a client could not tell an
  NVIDIA GPU from an unknown one and the value disagreed with the JSON
  control protocol. Both `QUERY_DEVICES` and `QUERY_DEVICE_CAPABILITIES`
  replies now carry the documented PCI vendor id.
- **The `version` field of the IPC frame header now means something.** It was
  `1` everywhere, so the version check had never fired. `IPC_VERSION` is now
  `2`, because the per-GPU fan-status record grew a field; every client that
  speaks the native protocol (`tools/mvgal.c`, `tools/mvgal-exec.c`,
  `src/userspace/daemon/ipc.c`, the Vulkan ICD client) sends `2`, and an
  unknown version is refused loudly. The JSON control protocol shares the
  number.
- **Library P2P/DMA-BUF label now requires measured evidence.**
  `mvgal_dmabuf_p2p_is_supported()` returned true for any pair of enabled
  GPUs, so `mvgal_dmabuf_get_copy_method()` advertised
  `MVGAL_MEMORY_COPY_DMA_BUF` for every ordered pair — including the four
  cross-vendor pairs on the validation bench that fail at driver level —
  while the bytes actually moved through host staging. The library now reads
  the same measured verdict file as the daemon (new C reader
  `src/userspace/memory/mvgal_dmabuf_pair_table.c`: same format,
  canonicalization and last-line-wins rule), keyed by the descriptor's own
  PCI address, and reports `DMA_BUF` only for a measured `PASS`;
  `FAIL`/`SKIP`/unknown report `CPU`. `mvgal_dmabuf_copy_gpu_to_gpu()` also
  returns `NOT_SUPPORTED` instead of dereferencing a NULL host mapping in its
  CPU fallback paths. Tests: `test_dmabuf_measured_gating` (31 assertions).
  Docs: `docs/MEMORY.md`, `docs/SPEC_COMPLIANCE.md` finding 12,
  `docs/STATUS.md`, `docs/GAP_ANALYSIS.md`. Suite: 51/51 with
  `-DWITH_VULKAN=ON`.
- **Fan/voltage/parking control defects** (details in the source changelog):
  `setVoltageOffset()` in the userspace power model returned `true` for every
  request while writing nothing, and the interface behind it
  (`mvgal_power_set_voltage_offset`) was never bound — an undervolt asked for
  was recorded, reported and ignored. `applyFanControl()` wrote `pwm1` on
  every poll without consulting `pwm1_enable`. `setFanCurve()` recorded
  every curve at index 0, so a per-GPU curve became a fleet-wide one, and
  `shouldApplyFanCurve()` re-applied an unchanged value every poll.
  `readRuntimeSuspendedTime` divided `power/runtime_suspended_time` by 1000
  as though it were microseconds; the kernel PM core reports milliseconds, so
  ~4 hours of accumulated runtime displayed as "14 ms". `mvgal park` flipped
  `enable_pci_runtime_pm` in config, turning a single operator request into
  standing permission for autonomous parking. `wakeGpuRuntime()` returned the
  `runtime_resume` write status as if it had confirmed the device resumed.
  `PowerManager::init()` sized its per-GPU state vectors once at startup, so
  a GPU arriving after boot had no fan, power-curve or parking state.
  `MVGAL_IPC_FAN_STATUS_*` was used as the value type for offset, parking and
  temperature requests; renamed to `MVGAL_IPC_U32_*`. `mvgal --help` and
  `mvgal.1` disagreed with the binary about several subcommands; verified
  against `mvgal --help` output.
- **Compat plumbing defects found by review and sanitizers:** a heap overflow
  in `canonicalize_win_root()` (ASan), `realpath()` into undersized caller
  buffers in `mvgal_wow64_fs_redir_resolve()`, a double `close(fd)` on the
  listen failure path, `mvgal_wow64_fs_redir_is_redirected()` ignoring
  normalization failure past PATH_MAX, the DLL shim registry storing
  caller-owned name pointers, and dead code in `install()`.
- **Deterministic resolution of the duplicated power-curve API.**
  `src/userspace/power/power_curve.c` and `power_manager.c` both define nine
  `mvgal_power_curve_*`/`mvgal_psu_*` functions; any consumer pulling both
  objects failed with "multiple definition". The `power_curve.c` copies are
  now weak so the `power_manager.c` (g_pm state-machine) definitions win;
  which implementation should be authoritative remains a maintainer decision
  (`docs/assessment.md`).

### Changed

- **meson.build resynced with CMake** — the core source list had missed 13
  files, `mvgal-info` missed the NVML query helper, and the Vulkan layer
  missed ten of its twelve sources plus the `mvgal_core` linkage.
  `meson compile` and `meson test` (8/8) pass again.
- **`build.zig` does not build with the installed Zig (0.16)** — it targets
  the pre-0.12 build API. Zig components remain optional and disabled by
  default (`MVGAL_ENABLE_ZIG=OFF`); recorded as deferred in
  `docs/assessment.md` rather than half-ported.

### Removed

- **Dead legacy Vulkan ICD enumerator (`mvgal_vk_icd.c`).** A 691-line
  duplicate of device enumeration with the legacy synthetic-device shape,
  never referenced by CMake, meson, `build.sh` or any test, so no consumer
  could ever load it. Deleted rather than wired; production enumeration stays
  in `src/userspace/vulkan_icd/icd_entry.c` (zero synthetic devices).

## [0.7.47] - 2026-11-21

Heterogeneous-execution and capability-reporting release: user-supplied
kernels now run pooled across GPUs in OpenCL C, SPIR-V or PTX, the daemon
detects GPU hotplug and rebalances live, a measured DMA-BUF pair table
gates cross-GPU transfers, the CCL transport is real, and the new
`mvgal-caps` tool reports per-device API reachability with provenance.

### Added

- **`mvgal-caps`: per-device API capability report.** Read-only,
  unprivileged tool reporting Vulkan, OpenCL, CUDA and VA-API reachability
  separately per PCI device, each with a `status`/`source`/`reason`
  triple (`available` only after a successful probe, `absent` with the
  reason, `unknown` when the probe could not run). Devices are attributed
  through `VK_EXT_pci_bus_info`, `cl_khr_pci_bus_info` /
  `CL_DEVICE_TOPOLOGY_AMD`, `cuDeviceGetAttribute` PCI attributes and the
  device's own render node; unattributable entries are listed, never
  guessed. Identity is the PCI address
  (`pci:0000:03:00.0:1002:743f`). `--json` is schema-tagged
  (`mvgal-caps` v1); `--no-probe --sysfs DIR` runs without any vendor
  library. No cross-vendor pooling is claimed — it reports per-device
  facts. Tests: `test_caps_scan`, `test_caps_json_valid`,
  `test_caps_live_json`.
- **User-supplied compute kernels pooled across GPUs.** The daemon
  accepts an OpenCL C program over IPC (`SUBMIT_KERNEL`), compiles it on
  every participating device with that device's own compiler, splits the
  element range using measured per-GPU throughput weights, and reads each
  chunk's output back. `--verify` additionally runs the same kernel over
  the whole range on a single GPU and compares element-wise (relative
  tolerance 1e-4) with FNV-1a fingerprints of both. New tool `mvgal-run`
  submits kernels and prints the per-GPU split, timings and verdict;
  clients can ship their own float32 inputs (`--input-a`/`--input-b`) and
  request a host-side reduction (`--reduce`). The same element-wise
  contract is available as SPIR-V (`--spirv`, Vulkan backend) and PTX
  (`--ptx`, CUDA backend); on the three-vendor bench all three forms of
  one kernel produced identical results (ctest `user_kernel`, 9/9).
  IPC payloads are now capped at 8 MiB.
- **Device hotplug / loss detection and runtime rebalance.**
  `DeviceRegistry` checks each GPU's sysfs liveness every 100 ms, drops
  vanished PCI functions, reindexes survivors, bumps a topology
  generation counter and re-pools re-appeared functions on a 1 s rescan;
  scheduler selection requires `isAvailable()` so queued work rebalances.
  New ctests: `test_device_registry_hotplug`, `hotplug_e2e` (real `mvgald`
  + IPC + mock backend, 5/5) and `hotplug_real` (real PCI
  remove/rescan via pkexec, SKIP without prerequisites).
  `enumeratePciDevices()` now dedupes by PCI function instead of
  vendor:device id, so identical cards are distinct devices.
- **Measured per-pair DMA-BUF table.** `runtime/daemon/dmabuf_pair_table.hpp`
  is a BDF-keyed, directional PASS/FAIL/SKIP table produced by the new
  `test_dmabuf_pairs` ctest (real Vulkan dma-buf export/import between
  vendor pairs, CPU-validated). The daemon `MemoryManager` loads it at
  startup from `MVGAL_DMABUF_PAIRS_FILE` (default
  `/etc/mvgal/dmabuf_pairs.conf`) and skips direct cross-GPU dma-buf
  attempts the measurement rules out. Covered by
  `test_dmabuf_pair_table`.
- **Real MVGAL-CCL transport and collectives.** The SHM transport
  attaches every rank to one POSIX shared-memory segment with per-pair
  channels, sequence/ack flow control, timeouts, multi-frame payloads
  and reference-counted cleanup. Ring and power-of-two butterfly-tree
  all-reduce, all-gather, broadcast, reduce-scatter, barrier,
  send/recv and the async request API are implemented and exercised by
  the new `test_ccl` ctest. DMA-BUF and NVLink transport identifiers now
  return `MVGAL_CCL_ERR_NOT_SUPPORTED` instead of silently aliasing SHM.
- **CCL topology helpers and utility API.** `mvgal_ccl_ring_init()` /
  `mvgal_ccl_tree_init()` are defined; `mvgal_ccl_datatype_size()` /
  `mvgal_ccl_error_string()` are implemented; `mvgal_ccl_send()` /
  `mvgal_ccl_recv()` are part of the public header.
- **PyTorch backend completion.** `ProcessGroupMVGAL` implements
  `gather()` and `scatter()` and passes the real destination/source rank
  and tag through `send()`/`recv()`.

### Fixed

- **The daemon no longer registers the same physical GPU twice.**
  `DeviceRegistry` discovered devices via both the DRM card-node scan and
  the PCI-bus scan, and the two scans spelled the same PCI function
  differently, so deduplication never matched — on a three-GPU host the
  pool held six devices. PCI paths are now canonicalised to
  `/sys/bus/pci/devices/<BDF>` before comparison. Regression test:
  `test_device_registry_dedupe`.
- **Daemon memory manager no longer fabricates results.**
  `allocateOnGpu()` returns failure instead of a synthetic GPU address,
  DMA-BUF import reports success only when the kernel ioctl succeeded,
  `canUseDmaBuf()` requires an open kernel device, staging copies fail
  honestly when no target mapping exists, `mapToGpu()` records populated
  state after a successful import, and `freeMemory()` sums probed free
  VRAM instead of returning zero.
- **CCL communicator creation no longer leaves `transport == NULL`.**
  Collectives previously ran simulated memcpy loops; they now use the
  real transport or return a transport error.
- **Intel SPIR-V → GEN shader plugin builds and is tested.** The root
  `CMakeLists.txt` never added `cmake/` to `CMAKE_MODULE_PATH`, so
  `find_package(AMDGPU)`/`find_package(IntelIGC)` silently failed and
  neither `libmvgal_amd_llvm.so` nor `libmvgal_intel_igc.so` was ever
  built. With the path fixed, the Intel plugin builds against the
  installed ocloc and ctest `test_shader_backend_intel` compiles an
  embedded OpenCL SPIR-V kernel to a non-empty GEN ELF (dg2). The AMD
  plugin still reports unavailable without `llvm-spirv`.
- **Stale ocloc default target.** The Intel backend defaulted to `skl`
  (Skylake), producing wrong-generation binaries on Arc hosts; the
  default is now `dg2`, overridable via `MVGAL_INTEL_OCLOC_DEVICE`.
- **Use-after-free on rejected shader compiles.**
  `mvgal_intel_compile()` and `mvgal_backend_amd_compile()` validated
  input before zeroing the output struct, leaving garbage pointers for
  `*_output_destroy()` to free; both now zero the output first.
- **AMD shader backend command injection.** The compile path composed
  `system()` command lines interpolating the caller-supplied target
  triple unquoted, and the toolchain probe shelled out to `which`. Both
  llvm-spirv and llc now run via fork/execv argv arrays and the PATH
  probe scans directories directly. Covered by
  `test_shader_backend_amd` (mocked toolchain; not evidence of AMDGPU
  code generation).
- **RPM packaging covers new install-time artefacts.** `mvgal-cli` is
  now listed in `%files`, and the conditional shader plugins
  `libmvgal_amd_llvm.so*` / `libmvgal_intel_igc.so*` are packaged only
  when built — without this, builds with the toolchains (or any host,
  for `mvgal-cli`) failed `rpmbuild` with "installed but unpackaged".

## [0.7.46] - 2026-11-14

### Added

- **Power-curve profiles wired end to end.** `power_curve_profile`
  (`silent|balanced|performance|custom`) under `[power]` is now parsed by
  `daemon.cpp` `applyPowerConfig()` via `profileToPowerCurve()`; an
  explicit `power_curve` list takes precedence. Previously the pkexec
  helper persisted the key but nothing read it — a phantom control.
- **`mvgal` CLI power and diagnostic commands.** New subcommands:
  `set-power-curve`, `set-power-limit`, `psu-config`, `psu-headroom`
  (persist `[power]` keys via the pkexec helper's new generic
  `set-config` action, restricted to keys the daemon parses), plus
  `doctor [--json]`, `verify` (end-to-end self-check with an optional
  Vulkan dispatch smoke test), and `test` (delegates to
  `mvgal-hw-validate`).

### Fixed

- **Phantom power telemetry.** `PowerManager::readTemperature()`,
  `readPowerDraw()`, `readFanSpeed()`, `writePowerLimit()`, and
  `writeFrequency()` no longer return fabricated values (50 C, 100 W,
  0 RPM, unconditional success) when no vendor interface is present;
  callers keep their last known readings. Fixed per-state NVML wattage
  writes (250/150/50/20 W) that ignored the card's actual rating.

## [0.7.45] - 2026-11-14

### Added

- **Real Vulkan compute backend.** `runtime/daemon/vulkan_backend.cpp`
  now creates a `VkDevice` per PCI-BDF-matched `VkPhysicalDevice`,
  compiles an embedded SPIR-V reference kernel (`vulkan_ref_kernel_spv.h`,
  produced by glslc), stages inputs through host-visible
  `VkDeviceMemory`, submits to a compute queue, waits on a `VkFence`,
  and CPU-validates the mapped output — the same contract as the
  OpenCL/CUDA backends. Validated on AMD RADV (RX 6400), NVIDIA
  proprietary (RTX 3050) and Intel Mesa (Arc A380), including
  element-range partitioning across GPUs.
- **Daemon dispatch test.** `src/tests/tests/test_daemon_dispatch.sh`
  starts `mvgald` on an isolated socket and submits the reference
  workload through OpenCL, CUDA and Vulkan via `mvgal-exec`, wired
  into ctest as `daemon_dispatch`. `mvgal-exec --api vulkan` added.
- **Docs.** `docs/GPU_BINARY_FORMATS.md`, `docs/TESTING.md`,
  `docs/FINAL_REPORT.md`.

### Fixed

- **Vulkan ABI safety.** The backend previously hand-declared Vulkan
  structs; undersized declarations (notably `VkPhysicalDeviceProperties`,
  which embeds `VkPhysicalDeviceLimits`) let drivers overflow caller
  storage and crash inside `libvulkan_intel`/`libnvidia-glcore`.
  Structs now come from the system `vulkan/vulkan.h` at compile time;
  entry points are still resolved at runtime via dlopen, so there is
  no link-time dependency. Systems without Vulkan headers get an
  honest "unavailable" stub.
- **PCI matching.** Uses `vkGetPhysicalDeviceProperties2` with
  `VK_KHR_get_physical_device_properties2` for real BDFs; all-zero BDFs
  reported by software rasterizers (llvmpipe) are filtered out.

## [0.7.44] - 2026-11-09

Heterogeneous execution backend and partition planning release.

### Added

- **CUDA backend** (`runtime/daemon/cuda_backend.cpp/.hpp`) submits the reference compute kernel as PTX through the CUDA driver API, loaded at runtime so systems without NVIDIA userspace libraries can still run the daemon.
- **Vulkan backend** (`runtime/daemon/vulkan_backend.cpp/.hpp`) registers a compute path; command submission remains an explicit stub pending per-ICD integration.
- **SYCL backend** (`runtime/daemon/sycl_backend.cpp/.hpp`) adds a backend slot for oneAPI/DPC++ environments.
- **Partition planning** (`runtime/daemon/partition_plan.hpp`) splits workloads across heterogeneous GPUs, with dispatch updates in `scheduler.cpp/.hpp`.
- **Partition planner unit test** in `src/tests/tests/unit/test_partition_plan.cpp`.
- Source documentation adds vendor research, vendor capability matrix, power management design, and research/gap audits under `docs/`.

## [0.7.43] - 2026-11-08

Execution and diagnostics release.

### Added

- **Execution backend interface.** `runtime/daemon/execution_backend.hpp` defines the daemon backend contract, with OpenCL and mock implementations in `opencl_backend.cpp` and `mock_backend.cpp`. The mock allows scheduling paths to be exercised without physical GPUs; it is not evidence of GPU execution.
- **Capability-aware scheduler rework.** `runtime/daemon/scheduler.cpp/.hpp`, IPC, and D-Bus now wire scheduling requests through the updated scheduler path.
- **`mvgal-doctor`.** Reports host, kernel, PCIe, GPU/driver, compute-runtime, topology, IOMMU, resizable BAR, permission, version, and backend information with recommendations.
- **`mvgal-exec`.** Submits workloads through the daemon execution-backend path for exercising and benchmarking that interface.
- **Engineering documentation.** Adds development audit, implementation-gap analysis, architecture, scheduling matrix, and vendor-driver integration material under the source `docs/` tree.

## [0.7.42] - 2026-11-07

### Fixed

- DVFS and thermal delayed work now synchronize re-arming with their stop paths, preventing work from being queued again during teardown.
- Unload checks scan the shared module inventory for wedged modules before and after removal. Unload no longer falls back to unsafe forced module removal, and the polkit call is bounded.
- `mvgal status` and `mvgal-status` provide actionable daemon-down details, honor `MVGAL_RUN_DIR`, and identify wedged modules.

### Added

- `cli_smoke` CTest coverage for the CLI smoke script and shared module-list consumers.
- Troubleshooting guidance for expected hardware-validation skips.

## [0.7.41] - 2026-11-07

### Fixed

- DKMS now installs `mvgal_ntsync` to the same DRM module destination claimed by the RPM, keeping rebuilt modules in place.

### Added

- Development audit, toolchain, usage, configuration, hardware, roadmap, and third-party dependency documentation in the source docs tree.


## [0.7.39] - 2026-11-04

Packaging and build-portability release. No runtime behaviour changes.

### Fixed

- **The Vulkan ICD was compiled on systems whose headers predate Vulkan
  1.3.** `src/userspace/vulkan_icd/CMakeLists.txt` only ran its compile
  check when a Vulkan include directory had been discovered; otherwise it
  treated "Vulkan was found" as "headers are 1.3 or newer". pkg-config
  reports success for a 1.2 SDK, so on openEuler 22.03 the ICD was built
  against 1.2 headers and failed with `unknown type name
  'VkPhysicalDeviceToolProperties'` and a series of `expected expression
  before ')' token` errors around
  `VkPhysicalDeviceShaderDrawParametersFeatures`. The check now always
  runs — letting the compiler search its default include path when no
  directory is reported — and the target is skipped with a warning when 1.3
  headers are absent, so the rest of MVGAL still builds there.

### Changed

- **The ICD artefacts are listed from a generated file list.** The main
  package's `%files` no longer depends on hand-maintained globs for
  `mvgal_vulkan_icd.so` and its manifest; the list is produced during
  `%install`, so a build that places them differently still packages them
  and a build that does not create them cannot fail the file check.

## [0.7.38] - 2026-11-04

Build-portability release. No runtime behaviour changes on a Vulkan 1.3
loader.

### Fixed

- **`mvgal_cmd_dag.c` did not compile against Vulkan 1.2 headers.**
  openEuler 22.03 ships headers without `VkDependencyInfo`,
  `VkImageMemoryBarrier2` or `PFN_vkCmdPipelineBarrier2`, and the command
  buffer DAG used all three unconditionally. The recorded barrier payload
  is now an opaque handle (`mvgal_dependency_info_t`, typedef'd to
  `VkDependencyInfo` only when the headers provide synchronization2), the
  mask-widening and lowering helpers and the `vkCmdPipelineBarrier2` emit
  slot are compiled only for such builds, and a recorded sync2 barrier on
  a build without sync2 reports `VK_ERROR_FEATURE_NOT_PRESENT` with an
  explanatory log instead of being silently dropped. Vulkan 1.3 builds are
  unchanged, including the existing runtime lowering to
  `vkCmdPipelineBarrier`.

## [0.7.37] - 2026-11-04

### Fixed

- **`'VK_API_VERSION_1_3' undeclared` on openEuler 22.03.**
  `vk_layer.c` advertises its spec version and the instance API version it
  exposes with `VK_API_VERSION_1_3`, a constant that only exists in Vulkan
  headers from 1.2.170. A local
  `VK_MAKE_API_VERSION(0, 1, 3, 0)` (falling back to
  `VK_MAKE_VERSION(1, 3, 0)`) is now provided when the headers predate it.
- **openEuler 24.03 configured in-source but the spec built out-of-tree.**
  The chroot's `cmake` wrapper writes `CMakeCache.txt` into the source
  directory while its `cmake_build` macro expects a
  `x86_64-openEuler-linux-gnu` subdirectory that was never created, so the
  build failed with "is not a directory". The spec now builds and installs
  whichever directory actually received the cache and uses the standard
  macros everywhere else.

## [0.7.36] - 2026-11-04

### Fixed

- **Chroots without `cmake-rpm-macros` aborted after a successful
  configure.** On openEuler the `cmake_build` macro was left undefined, so
  the literal token reached the generated shell script and bash read it as
  a job specification, dying with `fg: no job control`. The spec now
  defines `cmake_build`/`cmake_install` fallbacks when the macros are
  absent.

## [0.7.35] - 2026-11-04

### Fixed

- **`runtime/daemon/kernel_ioctl_types.hpp` hard-required `drm/drm.h`.**
  openSUSE Leap 16 and Mageia Cauldron ship the DRM uapi headers in a
  package the build does not otherwise need. The header now probes with
  `__has_include()` and falls back to equivalent `_IOC` definitions for
  `DRM_IOWR` and `DRM_COMMAND_BASE`; the generated ioctl numbers are
  identical either way.
- **`mvgal-config set-strategy` did not reach a running daemon.** It wrote
  the config and exited, leaving the daemon on the old strategy until a
  manual reload. It now reloads the daemon like `mvgal set-strategy` and
  says whether the change is live.

## [0.7.34] - 2026-11-04

### Fixed

- **Module unload could leave `mvgal` wedged in `Unloading` with refcount
  `-1` until reboot.** Root cause: the idle-gate sweep re-queued itself
  unconditionally, so `cancel_delayed_work_sync()` never returned during
  teardown and `module_exit` never completed. The sweep now honours a
  stopping flag that is set before cancellation. The visible symptom was
  `/dev/mvgal0` still present but every `open()` returning `ENXIO`, with
  `modprobe` reporting "Device or resource busy" and `rmmod` refused.
- **Section macros inside spec comments.** RPM expands macros in comments,
  so a comment mentioning the install section was parsed as a real marker
  and the build stopped with a second install section. Section names are no
  longer spelled as macros in prose.
- **Build-time `dkms` dependency removed** from the spec; it broke chroots
  that have no kernel-devel package to build against.

## [0.7.33] - 2026-11-04

Closes the 0.7.32 test report (2 critical, 4 high, 7 medium, 6 low).

### Fixed

- **C1/C2/H1/M6 — the device is now probed, not assumed.** Every tool
  shares `tools/mvgal_device_state.h`, which opens `/dev/mvgal0` and
  reports *not loaded*, *wedged* (stuck in `Unloading`), *loaded but
  unusable* (`ENXIO`/`EPERM`) or *OK*. `mvgal status`, `mvgal-status`,
  `mvgal-info`, `mvgal-probe`, `mvgal-hw-validate` and the daemon all use
  it, so a `stat()` hit is no longer reported as PASS and a wedged module
  is no longer reported as loaded.
- **H4 — unload advice names the real holders.** `unload-module` detects
  the wedged state up front, unloads with a non-blocking rmmod, lists the
  modules that actually appear in `/proc/modules` in dependency order, and
  never suggests rmmod for modules that are not loaded. The pkexec helper
  no longer leaks shell `Killed` notices to the terminal.
- **M5 — `mvgal restart` on a stopped daemon** now says it started the
  daemon rather than claiming it restarted one.
- **L6 — no blank line before the JSON closing brace** in
  `mvgal-bench --json` output.

### Added

- **L2 — shell completions** for bash, zsh and fish.
- **Shader intermediate-format detection and routing** for SPIR-V, PTX,
  cubin, fatbin, hsaco, LLVM IR, LLVM bitcode, assembly and Intel GEN.

### Changed

- **L3 — only user-facing documentation is installed** into
  `/usr/share/doc/mvgal`. Internal engineering notes are kept out unless
  the build sets `MVGAL_INSTALL_INTERNAL_DOCS=ON`.

### 0.7.33-2

- **aarch64 build fix.** `mvgal_ccl_transport.c` used
  `__builtin_ia32_pause()` unconditionally; it now uses a per-architecture
  pause/yield.
- **openSUSE Leap 16 kernel-module build fix.** `kernel/mvgal_modinfo_compat.h`
  emits `MODULE_IMPORT_NS()` so the `.modinfo` dma-buf record is identical
  across kernel releases.
- **RHEL/EPEL 7 spec fix.** `Recommends` is guarded for RPM older than
  4.12.
- **`-Wcomment` warning fixed** in the PCI ID table.

## [0.7.32] - 2026-11-02

Fixes from the 0.7.31 test report.

### Fixed

- **`mvgal unload-module` always failed.** The core `mvgal` module has hard
  dependents (the vendor shims `mvgal_intel`, `mvgal_amd`, `mvgal_nvidia`,
  `mvgal_mtt`, `mvgal_adreno` and `mvgal_ntsync`), but the CLI ran
  `pkexec modprobe -r mvgal` directly, which cannot remove a module with
  dependents. It now routes through the pkexec helper, which unloads in
  reverse dependency order and names the blocker if one holds a reference.
- **`mvgal-bench --json` produced invalid JSON** in the compute and
  memory-bandwidth suites: a missing comma after the `measurement_note`
  field. The field is no longer marked as last.
- **Misleading `--force` advice on `mvgal set-strategy`.** The error
  message suggested `--force`, but `mvgal` did not implement it (only
  `mvgal-config` did). `--force` is now a real flag on `mvgal
  set-strategy`.
- **Shipped config used `round_robin` as the default strategy** on
  single-GPU installs, which the CLI refuses without force. The daemon
  fallback is now `single`, and `%post` normalizes a stale `round_robin`
  to `single` on upgrade.
- **`listen_addr = 0.0.0.0`** contradicted the documented loopback-only
  intent. `%post` normalizes a stale `0.0.0.0` to `127.0.0.1`.
- **`mvgal -c <unreadable> show-config` exited 0.** It now exits 1.
- **`mvgal-probe` reported zeros** for PCIe generation, link width, BAR
  sizes and subsystem ID in the live query path. The kernel query now
  populates those fields and falls back to capability values when the live
  read returns 0.
- **`mvgal-gui` hung forever with no display.** It now calls
  `gtk_init_check()` and fails fast with a clear message.
- **`mvgal-config set-power-curve` is gated behind `--experimental`**
  until the daemon consumes the profile.
- **MTT S30 blacklisted detection** now prints which modprobe file to
  inspect and the consequence of unblacklisting.
- **Documented exit codes** for all `mvgal` subcommands in `--help`.

## [0.7.31] - 2026-10-30

Field-report-driven correctness release addressing the 0.7.30 test report on a
single-GPU Secure Boot host (Fedora 43, kernel 7.2.13-200.fc44.x86_64, Intel
UHD Graphics 770, plus a blacklisted MTT S30). COPR build #11229933 succeeded
on `fedora-43-x86_64`.

### Fixed

- **C1 — Kernel module and userspace disagreed on GPU identity/index.** The
  kernel module enumerated the MTT S30 via PCI and assigned it GPU index 0, but
  userspace (DRM/sysfs) could not see it (driver blacklisted) and assigned index
  0 to the Intel GPU instead. `mvgal_enumerate_gpus()` now includes
  `PCI_CLASS_DISPLAY_OTHER` (0x0380) so Intel integrated GPUs are found
  alongside discrete cards, and skips display-class PCI devices whose native
  driver is not bound — `mvgal_native_driver()` checks `pdev->driver`, which is
  `NULL` when no driver owns the function. The userspace device registry
  (`enumeratePciDevices`) applies the same class filter and warns when a PCI
  GPU has no DRM node. Both sides now agree on which GPUs exist and their
  indices. The Intel PCI ID `0x4680` comment is corrected from "DG2" to
  "UHD Graphics 770 (Alder Lake)".
- **C2 — Contradictory MTT backend messages.** `kernel/vendors/mvgal_mtt.c`
  checked the non-existent `CONFIG_MVGal_MTT` (a typo for `CONFIG_MVGAL_MTT`
  that never appeared in any Kconfig), so `MVGAL_MTT_ENABLED` was always 0 and
  `mvgal_mtt_init()` returned `-ENOTSUPP`, producing the contradictory messages
  "Registered Moore Threads GPU backend" (from `mtt_main.c`) followed by
  "Moore Threads support not compiled in" (from `mtt.c`). The guard is now
  `MVGAL_FULL_STACK`, the real compile-time symbol from `Kbuild` ccflags. The
  `find_module("mtgpu")` / `find_module("mtgpu_drv")` calls — removed from the
  kernel symbol table in 7.x and causing a `modpost` build failure — are
  replaced by a `/proc/modules` read via `filp_open` + `kernel_read`.
- **C3 — Group/permission mismatch locked users out of `/dev/mvgal0`.** The
  udev rules `config/99-mvgal.rules` and `packaging/99-mvgal.rules` set
  `GROUP="video"` and `MODE="0666"`, but the daemon and CLI tools use the
  `mvgal` group. Users in `video` but not `mvgal` were locked out of
  `/dev/mvgal0` despite being members of the video group. Both rules now set
  `GROUP="mvgal"` and `MODE="0660"`. The privileged helper
  (`mvgal-pkexec-helper.sh`) now `chown root:mvgal` (was `root:video`) on
  device nodes after module load.
- **C4 — `listen_addr` already correct.** The `[network]` section default was
  confirmed as `127.0.0.1` from v0.7.30; no code change needed.
- **H1 — Blacklisted GPUs were silently omitted.** The MTT S30 was present on
  PCI but invisible to MVGAL because its driver was blacklisted, with no warning.
  `mvgal-enum` and `mvgal list-gpus` now scan `/sys/bus/pci/devices/` for
  display-class PCI devices (classes 0x0300, 0x0302, 0x0380) with known GPU
  vendor IDs (AMD 0x1002, NVIDIA 0x10de, Intel 0x8086, MTT 0x1ed5), check
  whether each has a DRM card node, and print a warning to stderr when a GPU has
  no DRM node — naming the PCI BDF, vendor, and the likely cause (blacklisted or
  missing driver). The daemon's `DeviceRegistry::enumeratePciDevices()` emits
  the same warning with the bound driver name (or "no driver bound").
- **H2 — `mvgal start` did not report degraded mode.** After launching the
  daemon successfully (both systemd and fork paths), `mvgal start` now checks
  for `/sys/module/mvgal` and prints a degraded-mode warning to stderr if the
  kernel module is absent or failed to load, with remediation steps (enroll
  the MOK, then `pkexec mvgal-load`).

### Added

- **MTT S30 PCI ID in the kernel table.** `{ PCI_DEVICE(0x1ED5, 0x0102) }` is
  now in the `mvgal_gpu_pci_ids[]` table (`kernel/mvgal_core.c`), so the MTT S30
  is recognized when its driver is bound.

### Packaging

- COPR build #11229933 succeeded on `fedora-43-x86_64`.

## [0.7.30] - 2026-10-28

Field-report-driven correctness and packaging release from the 0.7.30 test
campaign on a single-GPU Secure Boot host (Fedora 44, kernel
7.2.12-200.fc44.x86_64, Intel UHD Graphics 770). Multi-GPU aggregation could
not be exercised (single GPU); the kernel module path remains unavailable
under Secure Boot until the MOK is enrolled (see [SECURE_BOOT.md](SECURE_BOOT.md)).
COPR build #11217288 succeeded on all 18 enabled chroots.

### Fixed

- **The Vulkan aggregated ICD opt-in broke every Vulkan app** ([2], [13]) — `mvgal-vulkan-env.sh` set `VK_ICD_FILENAMES`/`VK_DRIVER_FILES` to *only* `/usr/share/vulkan/mvgal/mvgal_icd.json` (with `MVGAL_ICD_ONLY=1`). That ICD deliberately reports zero physical devices when the kernel module is absent, so sourcing the script made `vulkaninfo` and every Vulkan app see no GPU at all. The script now defaults to `MVGAL_ICD_ONLY=0`, preserving the loaded vendor ICDs as fallback; the duplicate `MVGAL_VULKAN_ENABLE` export and the stale `VK_LAYER_PATH` are normalised, and `MVGAL_PREFIX` defaults to `/usr`. Sourcing the script no longer disables the vendor renderer.
- **OpenCL ICD exposed a half-working platform when the kernel module was absent** ([5]) — `libmvgal_opencl.so` now reports 0 platforms (stepping aside) when the kernel module is not loaded/degraded, instead of exposing a platform whose context creation fails.
- **GUI dashboard status cards stayed "Checking…" forever** ([6]) — `MainWindow` now auto-refreshes the status cards on startup via a single-shot `QTimer`, so they resolve to real values instead of never firing.
- **Benchmark caveats were missing from single-suite paths** ([8]) — `mvgal-bench compute` (synthetic) and other single-suite invocations now print the "What is actually measured" caveat block in the same form as `all`, so the host-proxy vs. GPU distinction is unambiguous.
- **Tools disagreed on the usage/error exit code** ([9], [17]) — usage/error paths are standardised to exit `2` across the CLI tools; `mvgal --help`/`--version` exit `0`. The contract is documented in the man pages.
- **Configuration log lines spammed stderr before logging was initialised** ([10]) — the two configuration log lines are now `DEBUG`-only and gated behind `--verbose`, so unstripped CLI output no longer falls through to stderr before `mvgal_log_init`.
- **A stale parked OpenCL ICD could be picked up after upgrade** ([11]) — the RPM `%post` now removes any leftover `/etc/OpenCL/vendors/mvgal.icd.disabled` at install time (the park now lives at `/usr/lib/mvgal/mvgal.icd.parked`).
- **`mvgal-dmabuf-matrix` leaked build-instruction text into its cdoc header** output ([12]) — the stray lines are removed.

### Added

- **Man pages** ([16]) — added `mvgal-gui`, `mvgal-dashboard`, `mvgal-load`, `mvgal-unload`, `mvgal-workload` and `mvgal-probe`.
- **`mvgal-daemon.preset`** ([19]) — a disabled preset documenting that `%post` enables the unit on first install.

### Packaging

- COPR build `#11217288` succeeded on all 18 enabled chroots. The Qt GUI is not built on `amazonlinux-2023` (the spec skips its Qt build-requires there via `%if ! 0%{?amzn}`), but that build still succeeds.

## [0.7.29] - 2026-10-27

Test-report-driven correctness release addressing 15 issues from the v0.7.28
field validation on a single-GPU Secure Boot host (Fedora 44, kernel
7.2.11-200.fc44.x86_64, Intel UHD 770). COPR build #11212845 succeeded on all
enabled chroots.

### Fixed

- **Vulkan layer activation env var was wrong in `--help` and all Steam/compat scripts.** Every user-facing path told users to set `VK_LAYER_MVGAL=1` or `ENABLE_MVGAL=1`, but the layer manifest only enables on `MVGAL_VULKAN_ENABLE=1`. Users following the docs got no Vulkan interception. All references corrected across `mvgal --help`, `mvgal-config`, `mvgal-steam-setup`, `mvgal-vulkan-env.sh`, `mvgal_steam_compat.sh`, and `README.md`.
- **`/etc/mvgal` was group-writable (0775 root:mvgal) with no sticky bit.** Any user in the `mvgal` group could unlink and replace root-owned files there; combined with `strategy = custom` being settable by unprivileged users and reloaded by the root daemon, this was a local privilege-escalation path. The RPM `%post` now explicitly `chmod 0755` + `chown root:root` the directory and forces `custom_strategy.lua` to `0644 root:root`; `%files` declares `%dir %attr(755,root,root)` for `/etc/mvgal`.
- **`mvgal status` always exited 1, even when the daemon was running.** Both `mvgal status` and `mvgal-status` now use a three-tier exit code: `0` = healthy (daemon running + module loaded), `1` = degraded (daemon running, module absent), `2` = daemon down. On a Secure Boot machine with an unenrolled key, the code is `1`, not `0`.
- **Benchmark subcommands printed "No workload data" and exited 0.** `mvgal benchmark`, `bench-synthetic`, `bench-realworld`, and `bench-stress` invoked `mvgal-bench` with `>/dev/null 2>&1`, suppressing all output, and then read zero in-process counters. They now forward `mvgal-bench`'s stdout/stderr directly and propagate its exit code.
- **`mvgal set-strategy` did not validate multi-GPU requirements.** It accepted `afr`, `sfr`, `round_robin`, `hybrid`, `task`, and `compute_offload` on a single-GPU machine, while `mvgal-config set-strategy` already refused them. The CLI now calls `strategy_requires_multiple_gpus()` and `mvgal_gpu_get_count()` before proceeding; `--force` overrides.
- **`mvgal-config show-config` rendered `ENUM`-typed entries as "(unsupported type)".** `log_level` and `scheduler.strategy` (both `MVGAL_CONFIG_ENUM`) now print their integer value. The default view also returns early after showing the effective configuration — `--raw` is required to see the literal file.
- **`-c/--config` path constraint was not enforced.** The CLI accepted any path; only the pkexec helper validated it. The CLI now rejects paths that are not a `*.conf` inside `/etc/mvgal` (after symlink resolution), matching the helper's check.
- **`mvgal start` returned exit 1 when already running** (via both systemd and `pidof`). Now exits 0 with an informational message.
- **`mvgal stop` returned exit 1 when not running** (via both systemd and `pidof`). Now exits 0 with an informational message.
- **OpenCL ICD park file was at `/etc/OpenCL/vendors/mvgal.icd.disabled`.** Because it sat in the loader's scan directory, some distributions picked it up during rescan. The parked manifest now lives at `/usr/lib/mvgal/mvgal.icd.parked`, outside the scan path entirely; the force-unregister action creates `/usr/lib/mvgal/` if missing.
- **`mvgal-workload` counted the MVGAL aggregating ICD platform as a second device.** On a single GPU it reported 2 devices and refused to run. It now skips the platform whose `CL_PLATFORM_VENDOR` is `"Multi-Vendor GPU Aggregation Layer"`, counting each physical GPU once.
- **`mvgal-probe` printed a scary "Failed to open /dev/mvgal0" error on systems without the kernel module.** The message is demoted to a notice: "kernel module not loaded; falling back to DRM".
- **`listen_addr` defaulted to `0.0.0.0`** in `[network]`. Changed to `127.0.0.1` so the listener (when enabled) only accepts local connections.
- **Steam profiles directory (`steam/steam_profiles/`) shipped 3 profile files but no directory listing.** The RPM `%files` now includes the directory as `%{_sysconfdir}/mvgal/steam_profiles/`.
- **`mvgal-steam-setup --help` exited non-zero with no arguments.** Fixed to exit 0.

### Packaging

- COPR build #11212845 succeeded.
- `/etc/mvgal` and `custom_strategy.lua` permissions hardened as described above.
- OpenCL ICD park path updated in `%files` and `mvgal-opencl-icd.sh`.

## [0.7.28] - 2026-10-25

Phase C (documentation gap closure) and Phase D (CUDA shim multi-device
correctness) of the 2026-10-25 full campaign, validated on the physical
three-vendor bench (AMD Navi 24 + NVIDIA RTX 3050 + Intel Arc A380).

### Fixed

- **CUDA device counts pass through natively.** `cuDeviceGetCount` /
  `cudaGetDeviceCount` no longer return the MVGAL GPU count; the fabricated
  override is gone.
- **CUDA ordinal → MVGAL GPU attribution is BDF-based.** A one-time PCI
  BDF probe replaces the modulo mapping that sent CUDA device 0 (RTX 3050)
  to MVGAL GPU 0 (Intel Arc).
- **No more out-of-bounds GPU indexing.** The `-1` sentinel is rejected by
  `>= 0` checks in `cuCtxCreate`, `cuMemAlloc`, `cuLaunchKernel`, and the
  runtime launch path; the old `mvgal_gpu < gpu_count` guard was true for
  `-1`.
- **Kernel launches are restricted to eligible GPUs.**
- **`MVGAL_CUDA_DEBUG=1` actually raises the log level**, so the
  `cuCtxCreate: CUDA device=N -> MVGAL GPU=M` attribution line is visible.

### Added

- **`test_cuda_multidevice`** — LD_PRELOAD integration harness asserting
  ordinal resolution, BDF set equality, and `cuCtxCreate` attribution.
  ctest is now 27/27 (4.73 s) on the bench.
- **Documentation:** Phase D addendum in `HARDWARE_VALIDATION_2026-10-25.md`;
  `POWER_MANAGEMENT.md`, `WINDOWS_COMPAT.md`, `STATUS.md`, and
  `SPEC_COMPLIANCE.md` gap closures (findings 4/5 resolved, 6 partially
  addressed).

## [0.7.27] - 2026-10-24

Fixes three hardware-detection and reporting defects that made valid
hardware look missing or report no stats.

### Fixed

- **AMD ICD detection now matches Fedora's `radeon_icd` manifest.** The
  Vulkan ICD filename check only matched `amd`/`radv`/`intel`/`mtt`
  substrings, but Fedora ships mesa's manifest as `radeon_icd.x86_64.json`,
  which contains none of them, so AMD GPUs were reported as having no
  Vulkan driver. The matcher now also accepts `radeon`/`radv` for AMD.
- **AMD shader-backend library list no longer probes lavapipe.** The list
  pointed at mesa's software rasterizer (`libvulkan_lvp.so`), not an AMD
  driver. It now probes the real RADV paths (`libvulkan_radeon.so` in the
  Fedora/RHEL/Arch and Debian layouts).
- **WoW64 layer detection accepts the `/usr/lib64` install path.** Multilib
  Fedora installs `libmvgal-wow64.so` under `/usr/lib64`, not `/usr/lib`, so
  the WoW64 check reported "not built" on a correctly installed package.
  Both paths are now checked.
- **`mvgal-info` reports NVIDIA temperature and utilization.** The
  proprietary NVIDIA driver exposes no hwmon `temp1_input` and no
  `gpu_busy_percent`, so those fields were left at their `-1` "unavailable"
  sentinel. `mvgal-info` now queries NVML (already linked in) for
  temperature and utilization by PCI bus id, filling only the fields sysfs
  left empty and leaving the sentinel when NVML is unavailable — never
  fabricating a value.

## [0.7.26] - 2026-10-24

Packaging release. No runtime behaviour changes.

### Fixed

- **`mvgal-workload` could be built but not packaged.** The tool is built
  whenever CMake finds OpenCL, while the RPM files list made its
  inclusion conditional, so a Fedora build that found OpenCL failed in
  `%install` with `Installed (but unpackaged) file(s) found:
  /usr/bin/mvgal-workload`. The files list now always includes the
  binary that the build produces.
- **The AppImage dependency self-check failed on a library it had just
  staged.** The `ldd` walk now resolves `soname => not found` entries
  instead of skipping them, and the final check runs with
  `LD_LIBRARY_PATH` pointing at the staged `usr/lib`, so `mvgal-probe`
  and its `libmvgal.so.0` dependency are verified inside the image
  rather than against the host.
- **Icon dimensions broke the Flatpak build.** The application icons
  were 1056×1024; the exported hicolor icons are normalized to
  256×256, which is the size the manifest installs and the size the
  RPM and Flatpak packages ship.

## [0.7.25] - 2026-10-22

Packaging and reporting release. The headline defect made the modules
unloadable, and the documented Secure Boot recovery could not have
repaired it.

### Fixed

- **Signed modules could not be decompressed by the kernel.** The modules
  were compressed with `xz -9e`, producing a CRC64-checked xz stream. The
  kernel's xz decoder rejects any check type above CRC32
  (`lib/xz/xz_dec_stream.c`), and it carries only an internal CRC32
  implementation. The module failed at decompression with `Invalid
  parameters` and `decompression failed with status 6` — before the
  Secure Boot signature was examined, so **enrolling the MOK could not fix
  it**. CRC64 is xz's default check at every compression level, so `xz -9`
  was equally broken. v0.7.25 uses the kernel's own settings from
  `scripts/Makefile.modinst` (`xz --check=crc32 --lzma2=dict=1MiB -f`),
  which is byte-identical to what DKMS builds.
- **A module already signed with the MVGAL key was never repaired.** The
  "already signed" check compares the decompressed image, so a module
  signed by v0.7.21/v0.7.22 was left with its unloadable container intact
  and the upgrade silently fixed nothing.
- **Enrolling the MOK now also makes the modules loadable**:
  `mvgal-enroll-mok` re-signs the installed modules before queueing the
  certificate.
- **`systemctl reload mvgald` failed permanently** (`status=233`): the
  daemon chowned systemd's `RuntimeDirectory=/run/mvgal` to `root:mvgal`,
  and systemd requires `root:root`. The daemon no longer touches the
  directory's ownership.
- **A reload did nothing.** SIGHUP was installed but the handler had no
  case for it, so a reload signalled the daemon and reported success
  while nothing happened. The daemon now re-reads the configuration on
  SIGHUP.
- **"Vulkan aggregated ICD: ACTIVE" was a false positive** — the staging
  copy in the opt-in directory was treated as a registration. The ICD now
  reports registered / available / absent.
- **The OpenCL ICD registration was decided once, from a stale snapshot**,
  so on a host where the vendor runtime was installed after MVGAL it
  stayed parked and every OpenCL application ran without MVGAL in the
  path. The decision moved to `/usr/lib/mvgal/mvgal-opencl-icd.sh` and the
  manifest is registered by default.
- **Module load failures were always blamed on Secure Boot.** The loader
  used `insmod` on a path `modinfo` can legitimately return compressed
  (`.ko.xz`), which `insmod` cannot load, and then printed the MOK
  remedy for a failure enrollment could not fix. It now uses `modprobe`
  first and classifies the failure.
- **The D-Bus API refused every non-root call.** The methods were
  registered without `SD_BUS_VTABLE_UNPRIVILEGED`, so sd-bus applied its
  own default policy and rejected them with `AccessDenied` regardless of
  the bus policy that allows the `mvgal` group.
- **A multi-GPU strategy was accepted on a single-GPU machine.** It is now
  checked against the detected GPU count in three places.
- **`mvgal-config list-gpus` reported shared system RAM as dedicated
  VRAM**, without the caveat `mvgal-info` gave.
- **`mvgal-compat` exited 0 while reporting "Not operational"**, and
  `mvgal-dashboard --check` printed "daemon not running" and then "OK".
  Both now have meaningful exit codes.
- **`mvgal-steam-setup --check` reported two false results** — it checked
  for `libmvgal.so` on disk rather than the runtime, and looked for a
  Steam compatdata directory rather than the `mvgal-compat` binary.
- **Every vendor shader backend was skipped, even for a present GPU**,
  because the check only knew the Debian library layout.
- **The DKMS build and the packaged modules used two different layouts and
  compression conventions**, so `rpm -V` and `dkms status` both reported
  them as mismatched.
- **`mvgal-config show-config` dumped the raw file** rather than the
  effective configuration the daemon runs on. `--raw` now prints the file.
- **`/etc/OpenCL/layers` was missing**, so the loader warned on every run.
- **The pkexec log was world-readable** and recorded configuration
  values.
- **`/var/log/mvgal` was created and never written to.**
- **The key directory was 0700 root**, so the documented
  `mvgal-signing.der` path was unreadable by the group it exists for. It
  is now 0750 root:mvgal, with the public certificate at 0640 and the
  private key still 0600.
- **Stale DKMS build trees accumulated** for every kernel the machine had
  ever had.
- **`[ai_scheduler] enabled = false` was never read**, so a default
  install complained on every start about a feature that was switched off.
- **`mvgal-config --help` demonstrated destructive global mutations**; the
  examples are now read-only.
- **`journalctl -u mvgald` returned nothing** because `journalctl` does not
  resolve unit aliases. The canonical name is `mvgal-daemon.service`.

### Notes

- The kernel's own module compression is
  `xz --check=crc32 --lzma2=dict=1MiB`; matching it exactly is what makes
  the signed module byte-identical to the DKMS-built one.
- The marker terminator in an appended module signature is a NEWLINE, not
  a NUL, and the 4-byte big-endian DER length sits 32 bytes before the end
  of the file.
- `sign-file` has no verify mode and re-signing APPENDS rather than
  replaces, so the signer strips any existing signature first.
- The Mageia 9 COPR chroot was removed from the upstream project: Mageia 9
  is end-of-life and its repository content has been purged from the
  mirrors, so every build failed at bootstrap with a mirrorlist 404 for
  reasons unrelated to the package. Builds now cover 18 chroots.

## [0.7.24] - 2026-10-18

Audit release: eleven defects found by exercising the installed package on a
three-GPU AMD/NVIDIA/Intel host, most of which had been silently disabling
parts of the system rather than failing visibly.

### Fixed
- Daemon: the systemd unit's `DeviceAllow=` used glob paths. systemd does not
  expand them, and their presence flipped the implicit `DevicePolicy` from
  `auto` to `closed`, so mvgald could open neither `/dev/mvgal0` nor any
  `/dev/dri/*` node. It ran permanently in userspace-only fallback while
  reporting only that the kernel device was unavailable. The allowlist is
  removed: the GPU node set depends on topology and udev render-node
  numbering, and GPUs hot-plug at runtime, so no static list can be correct.
- Daemon: surface `KernelDevice::lastError` when the kernel device cannot be
  opened. The errno was discarded, which is why the above went unnoticed --
  ENOENT and EPERM call for completely different investigations.
- Daemon: request the D-Bus name with `DO_NOT_QUEUE` and check the reply code.
  With flags=0 a taken name was queued and returned a positive value, so a
  takeover would have looked like success while every method call went to the
  other instance. Conflicts now name the owning pid instead of advising a
  dbus reload that could not help.
- Kernel: `pcie_gen`/`pcie_lanes` stored raw `enum pci_bus_speed` values, which
  are bus-speed codes rather than generations (`PCIE_SPEED_2_5GT` is 0x14). A
  Gen4 x16 GPU reported as "Gen 23 x16". Both are now decoded from the PCI
  Express capability register; the legacy wrappers also signal failure with
  `PCI_SPEED_UNKNOWN`, so the `>= 0` guard never fired.
- Kernel: `numa_node` used `dev_to_node()` on a PCI device, whose `dev` is never
  NUMA-aware, so it always read unknown. Now uses `pcibus_to_node()`, with a
  single-node fallback for hosts that have no ACPI/SRAT topology.
- Kernel: the `numa_node >= 0` guard was tautological on an unsigned field, so
  two GPUs with unknown nodes compared as same-node and P2P was admitted on
  the strength of a value carrying no information.
- Kernel: `class_code` was declared in the UABI and printed by mvgal-info, but
  no code ever assigned it. Every GPU reported `0x0000` instead of `0x030000`.
- Kernel: `mvgal_sysfs_init()` called `class_create("mvgal")` a second time
  when `mvgal_core.c` had already created it. The -EEXIST was swallowed, so the
  module reported a clean load while the documented per-GPU `capabilities`
  attributes did not exist -- and the stale class made every load after the
  first fail. sysfs_init now parents its per-GPU kobjects to the device kobject
  the core already registered instead of creating a competing class.
- Kernel: `mvgal_device_free()` cancelled the same delayed work twice, via
  `*_stop()` and again via `*_fini()`, tripping `WARN_ON` in `__flush_work` on
  every rmmod -- once per GPU. Both cancels are now guarded, which also makes
  `fini()` safe standalone. The DVFS work item had the same defect.
- Kernel: fix a use-after-free in PCI enumeration. `pci_get_device()` takes a
  reference on what it returns but not on the cursor it is handed, and the skip
  path released a reference on a cursor it did not own, so the next iteration
  walked freed memory. The cursor now owns one reference for the whole scan.
- Kernel: `*_init()` passed NULL as the delayed-work handler, so anything
  queuing the work before `*_start()` would have faulted.
- Tools: mvgal-info pooled an integrated GPU's shared system memory into
  "Aggregate VRAM", claiming a 66 GiB pool on a machine with 10 GiB of real
  VRAM. Dedicated VRAM and shared system RAM are now accumulated and reported
  separately.
- Daemon: `writeFrequency()` returned success without writing a clock, so the
  DVFS controller recorded clocks the GPU was never running at. It now reports
  clock control as unavailable and leaves last-known state intact.
- Daemon: the PSU headroom and power curve controllers both wrote
  `targetClockMhz`, which the DVFS controller rewrites from utilisation every
  tick, making both silently inert. Each now holds its own cap that the DVFS
  controller clamps against.
- Steam: shipped game profiles pinned `primary_gpu_mask = 0x3`, freezing them to
  a two-GPU machine regardless of hardware. Now `0`, which the scheduler already
  defines as "all GPUs".

### Added
- D1-D5 design/docs: narrow end-to-end userspace workload path (OpenCL ICD loader, host-staged, CPU reference validation)
- Tool: mvgal-workload (end-to-end OpenCL workload gate; validates >=2 distinct vendors)

### Changed
- Build: link mvgal-info with nvml_query.c and ${CMAKE_DL_LIBS} (standalone tool needs NVML helper)
- Kernel: PCIe link attributes are read from the capability register (maximum
  supported) rather than the status register, so a powered-down GPU reports its
  real capability instead of a negotiated width of zero.

- packaging: ship `/usr/bin/mvgal-workload`. The tool and its CMake install
  rule arrived in 0.7.23 but were never added to the RPM `%files`, so every
  COPR build since then has failed with "Installed (but unpackaged) file(s)
  found". It is built only when `find_package(OpenCL)` succeeds, so it is
  now listed under the existing `%bcond_without opencl`.

### Known issues
- The PCI enumeration use-after-free is source-verified only. On the host where
  it was found, earlier load/unload cycles had already driven a device refcount
  to zero, and such refcounts are not recoverable without a reboot. It needs a
  clean-boot check; `test_uapi_probe` fails on an affected machine because
  enumeration reports zero GPUs.

## [0.7.23] - 2026-10-18

### Fixed
- DKMS: ensure KERNELDIR is correctly resolved in kernel/Makefile and dkms.conf (fixes module build on kernel 7.2.11-200.fc44.x86_64)
- Userspace: fix NVIDIA VRAM reporting (0 GB) via NVML fallback by PCI BDF; aggregate VRAM correctly labels/excludes shared system memory
- Daemon: eliminate AMD frequency-set log spam by initializing C logger at INFO level (mvgal_log_init) so DEBUG messages are filtered
- Tools: mvgal-info shows full driver names (amdgpu/nvidia/i915); mvgal status displays VRAM with "(shared system memory)" for shared RAM

## [v0.7.22] - 2026-10-14

Fixes a Secure Boot packaging defect that made the documented remediation
impossible to complete, plus five reporting defects found by a black-box audit
of 0.7.21 on a Secure Boot host.

### Fixed

- **Modules were signed with two different keys, so Secure Boot could never be made to work.** `mvgal_ntsync.ko` — a hard dependency of `mvgal.ko` — was signed with DKMS's own key while every other module carried the per-machine MVGAL key, and `mvgal-enroll-mok` enrolled only the MVGAL key. A user could follow the printed instructions exactly and still get `Key was rejected by service`. Three faults combined: the signing loops globbed `"$dir/"*.ko`, which cannot match the `.ko.xz` a compression-enabled distro installs; they looked only in the kernel tree and `.../updates/dkms` when DKMS's real destination is distro-dependent (on Fedora, `.../extra`); and they discarded every failure, so the install reported success. Both loops are replaced by `/usr/lib/mvgal/mvgal-sign-modules.sh`, which searches every location a module can land in, handles `.ko`, `.ko.xz` and `.ko.zst`, decompresses to sign and recompresses, and exits non-zero when a module could not be signed.
- **A scriptlet-ordering bug could leave every module unsigned.** `mvgal-dkms` did not depend on `mvgal`, so on a first install its `%post` could run before the main package's `%post` generated the signing key. It now requires `mvgal` at the same version.
- **Kernel updates re-signed themselves again.** DKMS rebuilds automatically on a new kernel, and that runs no RPM scriptlet, so the rebuilt modules returned with DKMS's key. `dkms.conf` now sets `POST_INSTALL` to re-run the signer, and the signer with no argument covers every installed kernel release rather than only the running one.
- **The Secure Boot check could pass while the key was unusable.** The daemon tested enrollment with `mokutil --list-enrolled | grep -qi MVGAL`, which matches on subject name. Every MVGAL keypair shares one subject, so after a key rotation the old certificate is still listed, the check passes, and the daemon stays silent while modules signed by the new key are rejected. It now uses `mokutil --test-key`.
- **`set-power-curve` accepted a GPU index it discarded.** The helper persists a single global `power.power_curve_profile`, so every index wrote the same key. Its documented example, `set-power-curve 0 gaming`, also failed, because `gaming` is not a valid profile. The argument is removed and the example corrected; the old two-argument form still works with a warning. The help now states that the profile is persisted but not yet consumed, because nothing reads the key.
- **Informational log output still reached stdout.** v0.7.21 redirected `get_default_output()`, but `log_internal()` has a separate fallback for when `mvgal_log_init()` was never called, and that fallback still sent INFO and above to stdout — which is exactly the path the affected tools take. Both paths now write to stderr.
- **`tool | head` killed the producer with SIGPIPE.** The CLI tools now ignore it, so a closed downstream pipe yields exit 0 instead of status 141.
- **"Vulkan registered: yes" implied aggregation was active.** The implicit interception layer ships globally and only intercepts calls; the aggregated ICD, which would expose an MVGAL `VkPhysicalDevice`, is a separate opt-in. `mvgal-info` and `mvgal-compat` now report the two separately and name the opt-in script.
- **`mvgal-compat` advised a command that cannot succeed.** `pkexec modprobe mvgal` fails on a Secure Boot machine whose key is not enrolled, and `mvgal.ko` depends on `mvgal_ntsync.ko`, so modprobe reports only the outermost failure. The hint now points at `mvgal-load`.
- **`mvgal-bench` presented host measurements as GPU figures.** Memory bandwidth is an `mmap`'d host RAM copy and compute is a single-threaded host CPU DAXPY; both were printed under headings that read as GPU performance. Every measurement is now labelled with its hardware path, the run header states when no GPU path is exercised, and `--metadata` gains `hardware_path`, `mvgal_device_present`, `measures_gpu` and `measurement_note`.

### Notes

- Re-signing a module that already carries a signature **appends** a second one rather than replacing it; the signer strips the existing signature first.
- A signed module ends with the DER blob, an 8-byte `struct module_signature`, a 4-byte big-endian DER length, and the marker `"~Module signature appended~\n"` — the terminator is a newline, not a NUL.
- The per-machine key is preserved across upgrades: `%post` regenerates it only when missing and no `%postun` removes it.
- Verified by extracting the built RPMs and executing the shipped binaries, not by reading the source. Upstream COPR build #11118333 is green on all 19 enabled chroots.

## [v0.7.21] - 2026-10-12

Correctness and packaging release driven by a black-box test report against
0.7.20 on a single-GPU Intel host. Most of the report concerned reporting and
packaging rather than device paths, but two findings were genuine defects and
two of the fixes below replaced a first attempt that would not have worked.

### Fixed

- **The daemon's IPC socket was created `root:root`, locking out every user in the `mvgal` group.** All CLI-to-daemon IPC failed: `mvgal show-stats` returned stub zeros, `mvgal status` could not read live state, and `nc -U /run/mvgal/mvgal.sock` returned `Permission denied`, even though the package adds the installing user to `mvgal` and the shipped unit comments say the socket must be `0660 root:mvgal`. The cause was **not** the `chown()` call itself. The unit's `CapabilityBoundingSet` listed `CAP_SYS_ADMIN CAP_DAC_OVERRIDE CAP_SYS_RAWIO CAP_SYS_MODULE` and omitted `CAP_CHOWN`, and a bounding set caps the permitted set a uid-0 process can ever hold. `chown()` only avoids needing `CAP_CHOWN` when the target group is one the caller is already a member of, and root's supplementary groups do not include `mvgal` — so the call failed with `EPERM`, the return value was discarded, and the daemon reported a listener it had in fact left root-only. `CAP_CHOWN` is now in both `CapabilityBoundingSet` and `AmbientCapabilities`; it is needed exactly once, at startup. The unit's comment claiming the daemon "drops capabilities itself after init" was also false and has been corrected — there is no `prctl`/`capset`/`setuid` in `runtime/`. Both daemons now log the failure rather than swallowing it. See [[docs/TROUBLESHOOTING|Troubleshooting]] § Daemon socket permissions.
- **The OpenCL ICD advertised a version it did not implement.** `clGetPlatformInfo` reported `"OpenCL 1.2 MVGAL"` while the library exported only 2 of the 7 entry points that OpenCL 1.2 added to the core API. Because the library is registered as an ICD, ocl-icd and the CUDA loader `dlsym()` them from the shared object, so an application using any 1.2 feature received `NULL` and would fault rather than fail gracefully. Added `clCreateCommandQueueWithProperties`, `clCreateSubDevices`, `clCreateSamplerWithProperties`, `clSetUserEventStatus` and `clGetEventProfilingInfo` as pass-throughs, returning `CL_INVALID_OPERATION` where no vendor implements them — deliberately *not* falling back to the deprecated `clCreateCommandQueue`, which would silently drop queue properties that 1.2 requires to be honoured. The 1.2 ceiling itself is deliberate and is now documented in the source: the layer enumerates and delegates vendor devices rather than virtualising the device API, and 3.0's pipe/sparse/dma-buf behaviours are not emulated, so claiming 3.0 would overstate the aggregation path.
- **Configuration was silently reset on RPM upgrade.** `mvgal.conf` is `%config(noreplace)`, so an upgrade that changes the schema activates the new default file and leaves the user's edits in `.rpmsave` — the only record. A merge now runs in `%post` (`/usr/lib/mvgal/mvgal-merge-config.sh`), restoring the user's values per **section and key**, re-adding keys the new release dropped, and appending sections it dropped entirely. It also preserves the new release's default alongside as `mvgal.conf.mvgal-default`, so nothing is lost either way.
- **`mvgal load-module` hung indefinitely.** The CLI spawned the polkit helper through `system()` with no bound, so a cancelled or ignored authentication dialog left it waiting forever and the user never saw the result. It now runs under a 60-second timeout, distinguishes that case explicitly, and prints the Secure Boot remediation on failure.
- **Two fixes corrected first attempts that would not have worked.** The configuration merge originally keyed on bare key names; `priority` appears in both `[gpu_0]` and `[gpu_1]`, `enabled` in five sections, and `psu_capacity_watts` exists in the new file with a different value — so a user's `psu_capacity_watts = 750` would still have been dropped, which is the exact case reported. The shared-memory flag originally occupied a bit in the kernel-owned UAPI `flags` word; a kernel-set bit 31 would have mislabelled a real GPU's dedicated VRAM as shared system memory. Both were replaced with unambiguous mechanisms.
- **`mvgal-compat` advised adding the user to group 0.** When the socket was inaccessible it printed that `'id -nG'` must list the socket's gid, "gid 0 means the daemon did not chown its socket" — self-contradictory, and it framed a privilege escalation as a fix. It now distinguishes the two cases: gid 0 names the daemon-side chown bug, anything else points at group membership.
- **Exit codes disagreed about the same degraded state.** `mvgal status` exited 0 with the module unloaded while `mvgal-status --once` exited 1; `mvgal reload` printed "configuration not reloaded" and exited 0. Degraded/not-applied now returns non-zero consistently, and `mvgal reload` reports failure when there was no daemon to reload.
- **Informational log output polluted stdout.** `get_default_output()` returned `stdout` for INFO and above, so `Configuration system initialized` and friends interleaved into command output and would break a JSON consumer. All levels now go to stderr.
- **Placeholder values were presented as measurements.** `mvgal-info --json` emitted `"driver": ""`, `"class_code": "0x0000"`, `"pcie_link_gen": 0` and `vram_used_bytes: -1`. Unavailable values now emit `null`, and a new `vram_type` field distinguishes `dedicated`, `shared_system` and `unavailable`. Two sentinels had a genuine ambiguity: `utilization_pct` and `temperature_c` started at 0, so a real 0% busy was indistinguishable from "no such node"; these now use -1, and NUMA node uses `UINT32_MAX` because 0 is a real node.
- **Integrated GPUs reported system RAM as VRAM.** An Intel UHD 770 was shown as `VRAM: 7.43 GB` and `Aggregate VRAM: 7.43 GiB`, the latter being the headline figure of an aggregation layer. Shared memory is now labelled as such in both the per-GPU listing and the aggregate total.
- **Cross-tool disagreement about the same GPU.** `mvgal-info` reported an empty driver while `mvgal-enum` reported `i915`; `mvgal-enum`'s `timestamp_ns` field held epoch *seconds*. The driver is now resolved from the device's bound sysfs symlink, and the field is `timestamp_s`.
- **`-c/--config` accepted only `/etc/mvgal/*.conf`, undocumented.** The restriction exists because the privileged helper edits the path, so an unconstrained value would be a privilege-escalation primitive; it is now stated in the help text. The raw wait-status `256` that masked the real error is now decoded.
- **`--version` was missing on three shipped tools** and `mvgal-info` silently ignored unknown options while also ignoring `--version`. All shipped tools now answer `--version`, and `mvgal-info` rejects unknown arguments.
- **`mvgal-probe` rejected long options**, printing `invalid option -- '-'`. It accepts `--help`, `--rescan`, `--caps`, `--stats`, `--json` and others.
- **The AI scheduler logged a per-boot warning.** No model ships, so `AI scheduler: model ... not found` appeared at info level on every start. Demoted to debug.

### Packaging
- **COPR build #11110014** succeeded on all 19 enabled chroots (Fedora 43/44/45/ELN/Rawhide, RHEL 8/9/10 and +epel, AlmaLinux 9/10, AlmaLinux Kitten 10, AlmaLinux +epel, CentOS Stream 9/10 and +epel-next, Amazon Linux 2023, Mageia 9).
- The Secure Boot banner is now printed by the daemon at startup as well as by `%post`, so an unenrolled key is visible on first run rather than only at install.
- Verified by extracting the published `mvgal-0.7.21-1.fc44.x86_64.rpm` and checking the artefacts in place: the OpenCL shared object exports all seven 1.2 entry points, the configuration-merge script is installed mode 755, and the shipped unit carries `CAP_CHOWN`.

### Notes
- **L7 is not an MVGAL defect.** The report attributed a Vulkan loader warning about missing display entry points to the MVGAL ICD. Both `vkGetPhysicalDeviceDisplayPropertiesKHR` and `...PlanePropertiesKHR` are implemented and resolve through the shipped ICD's negotiated interface version 5, which is the path the loader uses; the library exports only the five spec-mandated `vk_icd*` symbols, as an ICD must. Since 0.7.14 no ICD manifest ships in `vulkan/icd.d` at all (the manifest is opt-in), so the loader cannot be loading MVGAL as an ICD unless a user explicitly opts in. The reporter also noted a second ICD warned in the same run.
- **L8 required no change.** Enumeration selects on PCI vendor ID and resolves the driver from the bound sysfs symlink, never on card index or driver name. Confirmed on a host exposing only `card1` with both `i915` and `xe` loaded.

## [v0.7.20] - 2026-10-10

Build system fix and version consistency across all components. The 0.7.19 release had a version drift: the Cargo workspace and several source headers still reported 0.7.19 while the CMake project and spec file reported 0.7.20. This release aligns every version source and fixes the daemon compilation.

### Fixed
- **Daemon compilation failed** with `testing/mvgal_mock_internal.h: No such file or directory`. The daemon's `gpu_manager.c` includes the mock header, but `src/userspace/CMakeLists.txt` did not expose the `testing/` directory to the daemon target. Added the include path.
- **`build.sh` manual compilation test used the wrong include path.** The test now uses `-Isrc/userspace` so it finds `testing/mvgal_mock_internal.h` through the daemon's include path.

### Changed
- **Version alignment across all sources**: `CMakeLists.txt`, `packaging/rpm/mvgal.spec`, `Cargo.toml` (workspace), `bindings/rust/Cargo.toml`, `Cargo.lock` (via `cargo update --workspace`), `include/mvgal/mvgal_version.h`, `kernel/mvgal_version.h`, `kernel/dkms/dkms.conf`, `tools/libmvgal/CMakeLists.txt` all report 0.7.20.

### Packaging
- **COPR build #11104568** succeeded on Fedora 43/44/45, Rawhide, ELN, RHEL 8/9/10, AlmaLinux 9/10, CentOS Stream 9/10, Amazon Linux 2023, Mageia 9.
- **Jenkins build #18** produced all 13 artifact formats: RPM (SRPM, binary, DKMS, metapackage), DEB (main, daemon, dev, dkms, vulkan), AppImage, tar.zst, Flatpak.
- All 28 unit tests pass (`ctest --output-on-failure`).

## [v0.7.19] - 2026-10-04

Makes a release reproducible from its commit: rebuilding the source tarball and the SRPM from the same tree now yields byte-identical files. Two independent causes had to be removed.

### Fixed
- **The source tarball embedded a second, complete copy of `vendor/`.** `scripts/mksrpm.sh` assumed `vendor/` was gitignored and therefore absent from `git archive`, then copied it in — but `vendor/` is **tracked** (`.gitignore` says so explicitly: the vendored crates have to travel with the source, because `.cargo/config.toml` replaces crates.io with them). `git archive` already emitted all 1109 `vendor/` paths, so the copy nested a duplicate at `vendor/vendor/` and restamped the parent's mtime with the wall clock. That single mtime was the only difference between two builds of an identical tree. The copy is gone; the script now *fails* if `vendor/` is absent from the archive rather than silently duplicating it. The tarball shrank from 11 MB to 8.3 MB and is now reproducible.
- **`BUILDTIME` was the wall clock.** rpm only rewrites `BUILDTIME` from `SOURCE_DATE_EPOCH` when the macro `use_source_date_epoch_as_buildtime` is defined, and it ships undefined on purpose — exporting `SOURCE_DATE_EPOCH` alone changes nothing, which is exactly what the first attempt at this fix demonstrated. Both `scripts/mksrpm.sh` and `packaging/jenkins/build_rpm.sh` now default `SOURCE_DATE_EPOCH` to the commit date (`git log -1 --format=%ct`) and pass the opt-in macro. Verified: two consecutive runs produce the same tarball digest, the same SRPM digest, and the same `BUILDTIME`, equal to the commit date. The Jenkins path was confirmed against a real build — its SRPM is byte-identical to the one `mksrpm.sh` produced locally from the same commit, so the two independent code paths agree.

### Notes
- **Binary RPMs are still not bit-reproducible, and this release does not claim they are.** Two axes remain. Fedora's toolchain links with a bare `--build-id`, so each ELF gets a random `NT_GNU_BUILD_ID` note; and the absolute build path is baked into `DW_AT_comp_dir`, `DW_AT_name` and the generated `mvgalConfig.cmake`, so two different build directories also diverge. Both are addressable — `-Wl,--build-id=sha1` with `-fdebug-prefix-map`/`-ffile-prefix-map` was verified to collapse two builds from different directories to a single digest, and unlike stripping the note it keeps the content-derived build-id that debuginfod depends on. It is not enabled because the spec's `%build` drives `cmake` through `cmake-rpm-macros`, whose `%cmake` macro has already overridden spec-level flag and cache workarounds in five earlier releases. This is recorded as open work in [[docs/STATUS|Project Status]] § Reproducibility limits rather than papered over.

## [v0.7.18] - 2026-10-04

Adds a synthetic GPU topology backend, so the heterogeneous code paths can be exercised and asserted on a single machine instead of only being reachable on a box that happens to have two vendors installed.

### Added
- **`mvgal_mock` — the 30th public header.** `include/mvgal/mvgal_mock.h` publishes a backend that advertises a configurable set of fake GPUs: vendor, VRAM size, PCIe generation and lane count, feature bits and driver identity. The GPU manager's rescan substitutes it for the hardware scan, so the scheduler, the memory manager and the P2P cost model all see synthetic devices **through the normal discovery path** rather than a parallel test-only one. With the backend inactive, `mvgal_mock_is_active()` returns false and discovery is untouched. See [[docs/API|API Reference]] § Synthetic Topology Backend.
- **Seven topology presets** — `NONE`, `SINGLE`, `HETERO_DUAL`, `HETERO_TRI`, `HETERO_QUAD`, `AMD_DUAL` and `INTEGRATED_ONLY` — covering the single-GPU optimisation case, dual-vendor P2P, multi-root-complex host staging, homogeneous AMD peer-to-peer and the integrated-only case with no VRAM. `append_to_hardware` adds synthetic devices alongside the real scan instead of replacing it; it is off by default so a test gets the same device population on any machine.
- **Modelled physics rather than canned values.** Temperature approaches an asymptote between a 35 C ambient and a TDP-scaled peak with a ~15 s time constant; throttling begins 5 C above TDP and is capped at a 60 % utilisation reduction; VRAM carries a 256 MiB baseline before any test allocation; and per-pair link bandwidth is derived from the pair's negotiated PCIe generation and lane count, so two Gen4 x16 peers model about 15.7 GB/s while a pair with no P2P path reports 0. `mvgal_mock_advance()` integrates elapsed time and then refreshes telemetry. Tests assert on *transitions* — a device heating into throttling and cooling back out — rather than on fixed numbers.
- **Per-device control from the test:** `set_load`, `allocate_vram` (0 releases), `kill_device` and `resurrect_device`, and `set_link_bandwidth`.

### Fixed
- **`mvgal_p2p_query_caps()` fabricated a 16 GB/s peer link.** Any pair on the same root complex reported `supported` with `max_bandwidth_mb_s` defaulting to 16000 — including synthetic devices whose peer path was disabled. The cost model reads that number, so it would select `REPLICATE` for a small buffer or `MIGRATE` for a large one between two devices that cannot transfer at all. Synthetic pairs now report the bandwidth the topology actually models, and `supported` requires a path to exist. `same_root_complex` remains pure topology. The real-hardware path is unchanged.
- **`mvgal_p2p_cross_vendor_supported()` ignored device health.** It checked only that both descriptors could be read, so a failed device still advertised itself as shareable and the scheduler would plan work onto it. Both descriptors must now also be `available`.
- **Host state leaked into the simulation.** `finalize_gpu_descriptor()` fills an integrated GPU's zero `vram_total` from `sysinfo()`, which meant a synthetic integrated device reported the *build host's* RAM — so the same topology produced different descriptors on different machines, quietly defeating the point of a deterministic fixture. Synthetic integrated devices now use the new public `MVGAL_MOCK_SYSTEM_RAM_BYTES` (32 GiB). The real-hardware behaviour is deliberately unchanged.
- **`mvgal_mock_init()` rejected its own documented preset.** `MVGAL_MOCK_TOPOLOGY_NONE` — "no synthetic devices, hardware discovery behaves unchanged" — was refused with `MVGAL_ERROR_INVALID_ARGUMENT` by a `preset <= NONE` bounds check, while the header promised `MVGAL_ERROR_NO_GPUS` for an empty preset. The check now rejects only out-of-range values, and `NONE` falls through to the documented result.

### Tests
- `test_mock_gpu` — 193 assertions across the presets, device selection, failure isolation and resurrection, memory pressure, thermal throttling and cooling, configurable health thresholds, transfer-bottleneck topology, cross-vendor sharing, and determinism (two passes over the same topology must agree). Determinism is asserted by reading descriptors back through the public `mvgal_gpu_get_descriptor()` rather than through mock-internal accessors, so the assertion covers the discovery path the rest of the project uses.

## [v0.7.17] - 2026-10-04

Repairs the Rust quality gate. The crates had never been linted at all.

### Fixed
- **The crates were never linted.** `clippy.toml` carried three keys that modern clippy rejects: `panic-in-upgrade`, which is not a clippy configuration field; `large-digit-grouping`, a rust-analyzer setting rather than a clippy one; and `cyclomatic-complexity-threshold`, a deprecated alias that now collides with `cognitive-complexity-threshold`. Clippy aborts on an unreadable configuration file *before* it lints anything, so every one of these turned the entire gate off rather than producing a warning.
- **`disallowed-macros` listed two methods.** `unwrap` and `expect` are methods, not macros, so clippy reported them as unreachable macros on every invocation and `-D warnings` promoted that reporting quirk to a hard failure. The thresholds that are still meaningful are kept.
- **`CrossDeviceFence` could never cross a thread boundary.** It held its signal timestamp in a `Cell` and its external handle in a raw pointer, so `Arc<CrossDeviceFence>` was neither `Send` nor `Sync` — meaning any attempt to share a fence across threads did not compile. The timestamp moved behind a mutex and the handle is now documented as synchronised by the caller.
- **`create_fence()` returned a fence that was not the fence being tracked.** `GpuTimeline::create_fence()` and `FenceManager::create_fence()` each stored a clone in their map and returned a *second*, independent `Arc`, so signalling the returned handle had no effect on the fence the manager held. Both now hand out the same `Arc` they retain.
- **`MvgalError` could not represent its own error.** It relied on the implicit C-like enum representation, which cannot hold `Unknown = 0xFFFFFFFF`. It is now explicitly `#[repr(u32)]`; the `i32` conversion used across the FFI boundary still yields `-1` for `Unknown`.
- **`align_up()` hand-rolled `div_ceil()`.** The ceiling division is now the standard library's.

## [v0.7.16] - 2026-09-30

This release completes the custom splitter API and makes the command DAG translation and emission paths real instead of returning their arguments unchanged. Every item below was found by reading the source rather than from a field report, and each was reproduced before it was changed.

### Fixed
- **`mvgal_unregister_custom_splitter()` could never succeed.** Splitters were stored **by value** on registration but the removal loop compared the caller's pointer against the address of the internal slot, `&splitters[i]`, which is never exposed to any caller. Because the register path had already copied the struct, no caller could ever supply a pointer that matched, so the function reported the splitter as absent on every call. Removal now matches by value across `analyze`, `split`, `merge` and `user_data` together, which is what distinguishes two registrations that share callbacks but differ in their private state.
- **`mvgal_unregister_custom_splitter()` was not declared in any public header.** The definition was reachable inside the library but not from outside it, so a program could register a splitter and had no way to release it. The declaration is now in `include/mvgal/mvgal.h` beside its counterpart.
- **Both custom-splitter entry points discarded their arguments.** `mvgal_register_custom_splitter()` and `mvgal_unregister_custom_splitter()` in `src/userspace/api/mvgal_api.c` cast their context and splitter to `void`, logged that the feature was not yet implemented, and returned `MVGAL_ERROR_NOT_SUPPORTED`. They now validate the context is initialised and the descriptor is non-`NULL`, then forward to the scheduler.
- **`mvgal_translate_dag()` returned its argument unchanged.** The header promised a translated copy, so callers had every reason to mutate the result; instead they were handed a pointer aliasing the original, and any edit silently corrupted the source DAG. It now deep copies, carrying the queue family, command buffer index and primary flag, and rewires every `deps[]` edge onto the copies through an old-to-new pointer map. An edge whose target is not in the map fails the whole translation rather than dropping a synchronization edge. `vendor_data[]` is reset to `NULL` on the copy, because that array is owned per-vendor data whose lifetime the copy does not share; the recorded `args.barrier.info` stays a borrowed pointer and the caller must keep it alive.
- **`mvgal_emit_dag()` always failed.** It returned `VK_ERROR_LAYER_NOT_PRESENT` unconditionally, so a translated DAG could never be replayed. It now resolves `vkCmdDraw`, `vkCmdDrawIndirect`, `vkCmdDispatch`, `vkCmdPipelineBarrier2`, `vkCmdPipelineBarrier`, `vkCmdBlitImage`, `vkCmdClearAttachments` and `vkCmdBindPipeline` through the device dispatch table and replays the nodes in recording order. Node types with no captured arguments return a specific error instead of being skipped, because a silent skip renders the wrong frame. A new `mvgal_cmd_dag_begin_for_device()` records which device a command buffer belongs to; the existing `mvgal_cmd_dag_begin()` still works, and emission on a buffer with no known device reports that rather than pretending to succeed.
- **The command buffer to DAG map leaked on collision.** It was an open-addressed table with no collision handling, so `mvgal_cmd_dag_begin()` overwrote whatever DAG occupied the slot whenever two command buffers hashed alike — losing the live DAG and leaking it. Lookups now probe linearly, `mvgal_cmd_dag_end()` probes instead of hashing once, and beginning a recording for a buffer that already has one destroys the old DAG rather than dropping it.

### Notes
- **Barrier lowering refuses rather than approximates.** A sync2 dependency carrying a queue family transfer or an image layout transition is rejected with `VK_ERROR_FEATURE_NOT_PRESENT` and an explanation, instead of being flattened into a plain memory barrier. `mvgal_cmd_node_t` records no fields for either, so emitting them would silently under-synchronize. The same applies to mask widening: 64-bit sync2 stage and access masks are widened to their 32-bit equivalents, and any bit above 31 becomes `VK_PIPELINE_STAGE_ALL_COMMANDS` or a read-and-write access mask rather than being truncated away.
- **`MVGAL_STRATEGY_CUSTOM` still returns `MVGAL_ERROR_NOT_SUPPORTED`.** Registering a splitter works and the descriptor is validated, but applying one to a dequeued workload needs a task tree contract that is not yet defined: how a splitter's `split()` callback obtains sub-workload handles, who owns them, when `merge()` fires, and how a failed child is reported to the parent. That contract is a design decision, not a defect, so no speculative behaviour was added.

### Tests
- `test_custom_splitter_registration()` registers two splitters whose three callbacks are identical and which differ only in `user_data`, then unregisters them in the order that exposes a matcher ignoring that field: a matcher that compared only the callbacks would release `A` when asked for `B`, and the following release of `A` would then wrongly fail. It also checks that a third release reports `MVGAL_ERROR_NOT_FOUND` rather than success, that a `NULL` argument is rejected by both entry points, that a descriptor missing one callback is rejected outright, and that rejecting it left no stale entry behind — otherwise a stored descriptor with a `NULL` merge pointer would later be dispatched through it. Finally it asserts the three callbacks were never invoked, since no workload has been submitted.
- `test_translate_deep_copy()` asserts the translated DAG is a distinct object, that dependency edges point at the copies rather than the source nodes, and that mutating the copy leaves the original untouched.

## [v0.7.15] - 2026-09-30

A memory-corruption fix in the buffer copy path, found by reading the code rather than from a field report. Every case below was reproduced before it was changed.

### Fixed
- **`mvgal_memory_copy()` applied the region offsets twice.** It passed `region->src_offset` and `region->dst_offset` to `mvgal_memory_map()`, whose documented contract is that the returned pointer already points at the requested offset, and then added the same offsets again at the `memcpy`. A copy from source offset 1024 to destination offset 2048 therefore read and wrote at `base + 2 * 2048`, running past the end of the mapping and corrupting whatever followed it in the allocator. `mvgal_memory_copy_gpu()` builds a single region and delegates, so it inherited the fix. The pre-existing copies all used offset 0, which is exactly the case where a double-applied offset is a no-op, so the suite passed while the path was broken.
- **`mvgal_memory_copy()` unmapped buffers it did not own.** The cleanup was guarded by a test for the `MAPPED` state bit that `mvgal_memory_map()` had already set one line earlier, making it unreachable dead code, and the destination-map failure path tore down a source mapping it had never created. Host-valid buffers carry a `host_ptr` owned by the allocator, so unmapping would have freed memory the buffer still points at.

### Tests
- `test_memory` gained a case that copies 256 bytes from source offset 1024 to destination offset 2048, then checks both that the payload lands at the destination offset and that exactly 256 bytes anywhere in the destination buffer are non-zero, which is what proves nothing outside the destination window was written. It fails against the previous `mvgal_memory_copy()`.

## [v0.7.14] - 2026-09-28

This release is the response to a field report from a Fedora 44 machine with a single Intel UHD 770 and Secure Boot enabled. Every item below was reproduced before it was changed.

### Fixed
- **The MOK enrolment never completed.** `mokutil --import` prompts for the one-time password *twice*, but `mvgal-enroll-mok` fed it one line, so every enrolment ended in `could not read confirmation password`. It now writes the password twice. The script then verified success with `mokutil --list-new | grep -qi "mvgal-signing"`, a string mokutil never emits — it prints `Issuer/Subject: CN=MVGAL Kernel Module Signing Key, O=MVGAL` — so even a successful import was reported as failed. The check now matches the certificate's actual common name. Because the check could never pass, Secure Boot machines were told to reboot and still had no trusted key.
- **`mvgal-enroll-mok -p <password>` silently dropped the password.** The script parsed its options and only *then* re-executed itself through `pkexec` with `"$@"` — which the parse loop had already emptied. The password reached the elevated process as nothing. The script now elevates before parsing, with a non-consuming pre-scan that keeps `--help` working unprivileged, and hands `pkexec` a pristine argument vector (a password containing a space survives).
- **Secure Boot detection could not say "off".** The state was matched with two nested `case` globs that only tested for substrings, so `disabled` and `not enabled` were not both recognised. The state is now lower-cased once and matched against explicit patterns; an unreadable or empty state warns instead of silently proceeding.
- **`mvgald`'s `ExecStartPre` could never load a module.** The unit's `CapabilityBoundingSet` and `AmbientCapabilities` omitted `CAP_SYS_MODULE`, so both `modprobe` lines were guaranteed `EPERM`. The `-` prefix in front of each command discarded the exit status *and* the message, so the unit reported `active (running)` with no kernel module. `CAP_SYS_MODULE` is now granted, the failing status is no longer discarded, and the message names the real fix (`pkexec mvgal-enroll-mok`).
- **`/run/mvgal` did not survive a reboot.** No unit declared `RuntimeDirectory=`, and `/run` is tmpfs, so the daemon's own directory creation was the only thing keeping the socket's parent alive. The unit now declares `RuntimeDirectory=mvgal` with `RuntimeDirectoryPreserve=yes`.
- **The daemon IPC socket was unreachable by ordinary users.** The legacy C daemon created it `root:root` mode `0660` and never changed the group, so no unprivileged process could connect, while the error message (`tools/mvgal-compat.c`) told users to join the `mvgal` group they were already in. Both the legacy C daemon and the C++ runtime daemon now resolve the group (`mvgal`, falling back to `video`) and `chown` the socket before `chmod`. `mvgal-compat` now reports the socket's *actual* owner, mode and the caller's uid, and distinguishes "your supplementary groups have not picked up" from "the daemon did not chown".
- **The pkexec helper's `--config` accepted any path on the filesystem.** It filtered metacharacters but never constrained the target, so any user authorised for the helper could have root `sed`-edit arbitrary files such as `/etc/sudoers.d/x`. It now requires the path to resolve (symlinks followed) to a regular file inside `/etc/mvgal`.
- **GPU indices were interpolated into `sed` addresses unvalidated.** `enable_gpu`, `disable_gpu` and `set_power_state` built an address range from user input, so a crafted index could rewrite lines outside the intended section. A dedicated validator rejects non-digits, over-long input, non-canonical leading zeros and out-of-range values (bounded against the GPUs actually present under sysfs when the module is loaded).
- **GPUs were listed as `Intel GPU 4680`.** `4680` is a device id, not a model, and both GPU managers synthesised that name when no label was read. Both now read the DRM `label` attribute — the pattern the CLI tools already used — and fall back to `Intel [8086:4680]`, which cannot be misread as a model.
- **`mvgal-hw-validate` labelled the first GPU `GPU[1]`** and read a `device_name` attribute that does not exist, so its `Name:` line never printed. The counter is now zero-based and reset per run, the `readdir` loop respects the `MAX_GPUS` bound it declared but never used, and the name comes from `device/label`. Skipped virtual devices are labelled rather than numbered.
- **The four `mvgal benchmark` subcommands exited 1 with no data.** The counters are per-process and only move when a workload runs inside that same invocation, so a plain `mvgal benchmark` always found zero and always reported failure. It now says so plainly and exits 0, matching the documented contract in `mvgal(1)`; a genuine failure to *read* statistics still exits 1. Each branch had also left its `mvgal_stats_t` uninitialised and discarded `mvgal_get_stats()`'s return value, so a read failure produced an indeterminate stack read.
- **The polkit policy was invalid and authorised nothing.** `data/com.mvgal.policy` used `<_description>`/`<_message>` instead of `<description>`/`<message>`, so it failed DTD validation and no description ever rendered. It also declared ten action ids that no executable is annotated with, two of which (`com.mvgal.config.user`, `com.mvgal.monitor`) granted `allow_any=yes` — no authentication at all. It now declares exactly the two actions that exist and are annotated (`com.mvgal.privileged.helper` for the helper, `com.mvgal.daemon.start` for `/usr/sbin/mvgald`), both requiring `auth_admin`. The eight orphans are gone.

### Added
- **One module inventory, shared by all three loaders.** `config/mvgal-modules.sh` (`/usr/lib/mvgal/modules.sh`) is now the single source of truth for load order, and `mvgal-load`, `mvgal-unload` and the pkexec helper all source it; the helper derives its unload order by reversing it. The three had drifted: the helper loaded `mvgal` *before* its own dependency `mvgal_ntsync`, and the unload paths were missing `mvgal_mtt` and `mvgal_adreno` entirely, so a module could never be unloaded once loaded. Overridable with `$MVGAL_MODULE_LIST`; a missing file warns rather than falling back silently.
- **An honest diagnostic for the AI scheduler.** The daemon loaded its model from a hardcoded path that no package ever creates, and `mvgal_ai_model_load()` returned a valid handle for *any* non-empty string without touching the filesystem, so the daemon believed it had an AI model for its entire life and never said otherwise. The loader now validates the path and reports what it found; the daemon reads the configured path (or `$MVGAL_AI_MODEL`) once at startup and logs plainly that inference is a built-in heuristic, not ONNX Runtime.

### Changed
- **Every version surface now reads one place.** Six files carried the version as a literal of their own and every one of them had drifted: `mvgald --version`, the `modinfo` version of `mvgal.ko`, `mvgal-gui --version`, the `version` field of `mvgal-bench --json`, the DKMS registration version, and `Cargo.lock` (still two releases back). They now read `include/mvgal/mvgal_version.h`, so the daemon, the CLI, the module and the package cannot disagree. The generated `mvgal_version.h` also now includes `<stdint.h>` and `<stdbool.h>`, which it uses and never included — it only ever compiled when something else had included them first, so it could not be included early.
- **The generated version header is now safe for the kernel to include.** The kernel build reaches the same header path (`Kbuild` passes `-I$(src)/../include`, and `kernel/mvgal_core.c` includes `<mvgal/mvgal_version.h>` for the three numbers), and that header is macro-only in the source tree on purpose. It stayed macro-only only by accident of *out-of-source* builds: on RHEL 8 `cmake-rpm-macros`' `%cmake` is broken, so the spec invokes `cmake` with no `-B` and the build is in-source, where `configure_file` writes the generated copy straight over the source tree's. There the kernel compiled the user-space half, `<stdint.h>` resolved to GCC's, whose `#include_next` has no libc headers to find — and the resulting error cascade also broke `module_param()` for an unrelated module parameter. Only RHEL 8 was ever affected, which is exactly why a latent header-layout dependency survived every other distro. The user-space half is now fenced with `__KERNEL__`, which kbuild always defines and no user-space build does, so which copy of the header wins no longer decides whether the kernel compiles.
- **`scripts/mksrpm.sh` now checks every one of those.** It verified the six files that *derive* the version and ignored the ones that *copied* it, which is why the copy drifted while the check kept passing. It now also verifies `tools/libmvgal/CMakeLists.txt` and `kernel/dkms/dkms.conf`, checks that `Cargo.lock`'s workspace members are on the built version, and rejects any `MAJOR.MINOR.PATCH` literal appearing in the six source files that report a version — with C comments stripped first, so a version quoted in a comment explaining the check is not itself flagged.
- **The Vulkan ICD is no longer registered globally.** `mvgal_icd.json` was installed into `share/vulkan/icd.d`, so every Vulkan application on the system loaded it — and since v0.7.12 it reports *zero* physical devices by design. With no device handle the loader cannot build a per-device dispatch table, so it printed `Cannot query ICD interface function vkGetPhysicalDeviceDisplayPropertiesKHR, vkGetPhysicalDeviceDisplayPlanePropertiesKHR in ICD N. The ICD is not conformant.` on every startup. The manifest now lives in `share/vulkan/mvgal/` and is applied only on request, via `mvgal-vulkan-env.sh` (which is now installed, unlike before) or `MVGAL_ICD_JSON`. Its `library_path` is absolute rather than relying on the loader's `dlopen` search order. The implicit interception layer stays registered globally, because that is the layer that does the work. Upgrades remove a stale manifest from `icd.d` only when it is recognisably ours.
- **The OpenCL ICD is parked when it has nothing to aggregate.** `libmvgal_opencl.so` is a real aggregating ICD — it scans `/etc/OpenCL/vendors/`, skips itself and delegates to every peer — but with no vendor OpenCL runtime installed it produced zero platforms and no explanation. On first install with no peers present, the manifest is moved aside as `mvgal.icd.disabled` with a message naming the package that provides a peer and the exact command to re-enable it. Erasing the package re-enables it if a peer has since appeared.
- **`packaging/rpm/mvgal.conf` removed.** It was a dead duplicate of `config/mvgal.conf` with a completely different section layout, and the pkexec helper's `sed` edits only ever matched the latter. Leaving two files named `mvgal.conf` with different schemas is a trap; the installed file is now the only one.
- **`scripts/mksrpm.sh` refuses to build from a dirty tree.** It builds the source tarball with `git archive HEAD`, so the SRPM describes `HEAD` and nothing else — an uncommitted change, and in particular an untracked new file, is simply absent from the package. That is not hypothetical: the first 0.7.14 SRPM shipped the pre-fix source tree, because `config/mvgal-modules.sh` had not been added yet, and failed at the far end on four missing files in `%files`. The script now stops with the offending paths listed.
- **Documentation corrected** where it described the socket as `root:root`-only and the helper as living in `/usr/bin`.
- Version bumped 0.7.13 to 0.7.14.


## [v0.7.12] - 2026-09-27

This release removes the fabricated-success paths found by a full audit of the kernel and Vulkan subsystems. MVGAL reported hardware capabilities it could not deliver; where a capability is not obtainable on Linux, it now says so and the caller falls back.

### Removed
- **GPU PCI binding.** `mvgal_pci_driver` and its `MODULE_DEVICE_TABLE` alias table are gone. Registering a PCI driver whose probe calls `pci_enable_device()` and `pci_set_master()` competes with amdgpu, nvidia, i915/xe and mtgpu for a device MVGAL cannot drive. GPUs are still discovered read-only through `pci_get_device()` and the PCI bus notifier, and `mvgal.ko` now publishes no `alias:` at all, so udev cannot autoload it onto a GPU. This also removed a double registration: `mvgal_enumerate_gpus()` added every GPU, then `pci_register_driver()` re-probed the same devices and added them again.
- **Fabricated VRAM allocation, all four vendors.** `alloc_vram` was a bump allocator returning addresses with no backing buffer object: amd seeded `0x100000000`, mtt `0x40000000`, nvidia `0x10000000`, and intel returned the allocation's sequential id as the address, so the first allocation yielded address 0. All now return `-EOPNOTSUPP` and write `*gpu_addr = 0` so no stale address escapes.
- **`submit_cs` that dispatched nothing, all four vendors.** Each validated arguments, logged a debug line and returned 0. Two dispatcher branches in `mvgal_scheduler.c` went further and marked the workload COMPLETE with the comment "No vendor ops - mark complete immediately for testing". All now return `-EOPNOTSUPP`, and the scheduler restores the workload to PENDING instead of stranding it at RUNNING.
- **A synthetic Vulkan physical device.** The ICD reported one device whenever a GPU was present, carrying GPU 0's real `vendorID`/`deviceID`/`deviceType` and the name `"MVGAL Aggregated (<gpu0> + N more)"`. It now reports zero devices. The interception layer already enumerated the real devices truthfully; that is the honest multi-GPU surface.
- **Dead fabrication helpers in `physical_device.c`.** `mvgal_physical_device_create`, `mvgal_physical_device_destroy`, `mvgal_get_physical_device_group_properties` and `mvgal_get_real_gpu_count` had zero callers. The two live functions remain.

### Fixed
- **`pci_dev` reference leak.** Every enumerated GPU held a reference that was never released. `mvgal_gpu_free()` now releases it, and deliberately does not call `pci_disable_device()` or `pci_set_master()`, which belong to the native driver.
- **Double `pci_dev_put()`.** Both error paths of `mvgal_enumerate_gpus()` released a reference that the shared exit path released again.
- **Two crossed power-state enums.** `mvgal_set_power_state()` took `enum mvgal_power_state` (`OFF=0, SUSPEND=1, IDLE=2, ON=3, PERFORMANCE=4`) while every vendor op and the ops-table member take `enum mvgal_device_power_state` (`ACTIVE=0, SUSTAINED=1, IDLE=2, PARK=3, OFF=4`). Values were silently reinterpreted: requesting `ON` reached the driver as `PARK`, `PERFORMANCE` as `OFF`. The redundant enum is deleted and the power manager now speaks the vendor-op vocabulary.
- **`mvgal_set_power_state()` never updated the tracked state.** When a vendor op existed it returned immediately, so `gpu->power_state` diverged from what the driver was doing. With no vendor op it recorded the request and returned success; it now reports that the state was recorded but not applied.
- **`wait_idle` returned success without waiting**, in all four vendors, with no exported idle-wait entry point on any of them. Now `-EOPNOTSUPP`.
- **Unverified capability flags.** `can_export_dmabuf`, `can_import_dmabuf`, `ttm_available` and `dpm_supported` were set to `true` from the vendor family with no test. `dpm_supported` now requires the sysfs node to exist.
- **The memory KUnit suite asserted nothing.** `test_memory_alloc()` returned NULL because no fixture had called `test_memory_manager_init()`, so every `KUNIT_EXPECT_NOT_ERR_OR_NULL` was exercising the NULL path rather than the real one. The suite now registers proper init and exit fixtures.
- **Duplicate module detection in the NVIDIA driver.** `mvgal_nvidia_init` inlined the same `/sys/module` lookup twice; a single `mvgal_nvidia_module_present()` helper now serves both call sites.
- **A dead shader route call.** `vk_layer.c` ran a full SPIR-V optimise and decompile on every `vkCreateShaderModule`, against a hardcoded AMD vendor regardless of the actual GPU, then discarded the result.

### Added
- **Runtime capability probing.** Each GPU carries an `MVGAL_CAP_*` mask built by an actual test: opening the sysfs node, or checking which driver owns the PCI function. Nothing is inferred from the vendor family. `probe_capabilities` is a new vendor op, and a capability that cannot be verified is simply absent. `kernel-submit`, `kernel-vram`, `dmabuf-export` and `wait-idle` are deliberately never set for any vendor, for reasons recorded per vendor. `dma-buf-import` and `bo-query` are set where a driver owns the function, because those paths are real.
- **Callers consult capabilities, not ops pointers.** The scheduler, power manager and memory manager previously tested `ops->foo != NULL`, which an op that logs and returns 0 satisfies just as well as a working one. They now test the probed bit.
- **Per-GPU sysfs attributes** `capabilities` and `native_driver`, both printing `none` when there is nothing to report, so an unprobed device cannot be mistaken for a capable one.
- **Idle gating**, which requires a measurable busy signal and therefore `MVGAL_CAP_BUSY_PERCENT`. A device without one reports idle-gating as unavailable and refuses to arm rather than gating on a guess. Enabling it on such a device returns `-EOPNOTSUPP` to the writer. Exposed as `idle_gate`, `idle_gate_status` and `idle_gate_timeout`.
- **Corrected documentation.** `docs/SPEC_COMPLIANCE.md` findings 1, 2 and 3 are marked resolved with the evidence, and a new section records the probing contract. The README status table no longer claims the PCI binding and fake vendor operations are still present.

### Changed
- Version bumped 0.7.11 to 0.7.12.


## [v0.7.11] — 2026-09-26

### Fixed
- CRITICAL-1: The Vulkan shader compiler no longer overflows the heap when `ftell()` fails. `compile_nvidia_ptx()` and `compile_intel_igc()` (`src/userspace/intercept/vulkan/mvgal_shader_compiler.c`) sized their output buffer from `ftell()` and then read into it without validating the result. On failure the length is `-1`, so the allocation is `malloc(0)` — which glibc satisfies with a *non-NULL unique pointer*, meaning the existing `if (!*out_source)` guard did not catch it, and the following `fread(*out_source, 1, (size_t)-1, f)` then requested `SIZE_MAX` bytes into a zero-byte block. The trailing `(*out_source)[-1] = '\0'` was an out-of-bounds write in the same way. Both functions now reject a non-positive length and verify the short-read case, mirroring the checks the sibling `compile_amd_llc()` already had.
- HIGH-1: The daemon no longer writes out of bounds when the config file length cannot be determined. The `GET_CONFIG` handler (`runtime/daemon/ipc_server.cpp`) sized its response vector from `ftell()` and then wrote the terminator at that offset, but `ftell()` returns `-1` on failure — on the resulting zero-length vector, `configData[fsize]` is `configData[-1]`, a heap write one byte *before* the allocation, reachable by any client that can open the IPC socket. The `fread()` result was also unchecked. Both `fseek()` calls and the `fread()` are now verified, a negative length is rejected with `IpcErrorCode::GNU_ERROR`, and the payload length reported to the client is the number of bytes actually read — which additionally stops a stray NUL terminator from being shipped as payload.
- LOW-1: The discovery message header now documents that `DiscoveryMessageHeader::tcpPort` is a 32-bit wire slot carrying a 16-bit port, and the `htons()`/`ntohs()` call sites narrow explicitly. The field width is deliberately unchanged, so the on-wire layout of the packed struct is byte-for-byte identical; the previous implicit `uint32_t`→`uint16_t` narrowing was self-consistent only because the upper 16 bits happened to stay zero.
- MED-1: The version can no longer drift between the number and the string in `include/mvgal/mvgal_version.h`. The header carried `MVGAL_VERSION_MAJOR`/`_MINOR`/`_PATCH` and a hand-written `MVGAL_VERSION_STRING` independently, and the string is now built from the three numbers by a stringify macro, so a bump that edits only the numbers cannot leave the string behind. The previous in-tree copy had already drifted: `MVGAL_VERSION_STRING` read `0.7.10` while `MVGAL_VERSION_PATCH` read `10` after a bump that only touched the dotted form, and because `mvgal_get_version_numbers()` (`src/userspace/api/mvgal_api.c`) reports the numbers rather than the string, `mvgal --version` printed a patch number one release behind what `mvgald --version` and the generated header reported. Commit `95d0974` had generated an authoritative header from `project()` to prevent the two forms drifting apart, but that generated copy only shadows the in-tree one for some targets, so the in-tree copy remained live for the CLI.

### Added
- `scripts/mksrpm.sh` now verifies that the spec, `CMakeLists.txt`, both `Cargo.toml` manifests and both in-tree version headers agree on one version before it cuts the tarball, and reports every mismatch at once. Nothing previously forced those copies to agree, so a bump that missed one shipped a package whose daemon, CLI and library each reported a different version. This is the check that would have caught MED-1.

### Changed
- Version bumped 0.7.10 → 0.7.11 (bugfix release)

## [v0.7.10] — 2026-09-26

### Fixed
- HIGH-1: The daemon no longer invents a GPU that does not exist. `rescan_gpus_locked()` (`src/userspace/daemon/gpu_manager.c`) called `add_placeholder_gpu_locked()` whenever the DRM and NVIDIA scans both came back empty, registering a synthetic descriptor: `MVGAL_VENDOR_UNKNOWN`, `MVGAL_GPU_TYPE_VIRTUAL`, 4 GiB of VRAM, named "MVGAL Placeholder GPU", with `available = false`. Every consumer of the descriptor list then operated on that fiction — the scheduler would place work on it, VRAM accounting would report 4 GiB that is not there, and `mvgal list-gpus` would show a device no driver backs. On a host with no supported GPU, or with the `mvgal` kernel module not loaded, the daemon now logs the warning and reports zero GPUs.
- HIGH-2: The Vulkan ICD no longer advertises a fictitious physical device. `mvgal_vkEnumeratePhysicalDevices()` (`src/userspace/vulkan_icd/icd_entry.c`) returned a count of 1 and a `g_virtual_physical_device` handle named "MVGAL Virtual GPU (no physical GPUs detected)" whenever `g_daemon_gpu_count == 0`, and `mvgal_vkCreateInstance()` populated the properties struct to match. The loader would then select a device that has no backing, and the failure surfaced much later inside the application's own initialisation, far from the real cause. The ICD now reports 0 devices and leaves `*pPhysicalDeviceCount` at 0 — the contract the loader expects, which lets it fall through to the next real ICD on the system instead of dying here.

### Changed
- Version bumped 0.7.9 → 0.7.10 (bugfix release)
- `sudo` → `pkexec` across all shipped user-facing text (spec `%post` hints, `config/` scripts, docs, wiki, packaging helpers) to match the documented polkit-based privilege model.

## [v0.7.9] — 2026-09-26

### Fixed
- HIGH-1: Stale kernel header cache no longer breaks the build — `kernel/CMakeLists.txt` uses `find_path(KERNEL_HEADERS include/generated/utsrelease.h)`, and CMake never re-validates a cached `find_path` hit. A build directory reused across a kernel upgrade kept pointing at the removed header tree, so the `mvgal-kernel` target failed with `No such file or directory` even though the tree was present for the running kernel. The cache entry is now dropped when the generated headers are missing, so the build self-heals on any future kernel upgrade. This was the only failing target in a full build.
- HIGH-2: `libmvgal_cuda.so` could never be built — `src/userspace/CMakeLists.txt` gated the CUDA wrapper on `WITH_CUDA`, a variable that was never declared via `option()` or `set()` anywhere in the project. Undefined CMake variables are falsy, so the target was unreachable. Now built whenever `MVGAL_BUILD_API=ON`.
- HIGH-3: `libmvgal_cuda.so` is now packaged, and packaging no longer depends on the build host having a CUDA toolkit — `cuda_wrapper.c` is a pure `dlopen`/`dlsym` interposition shim: it includes no CUDA headers and links no CUDA libraries, resolving `libcuda` at load time. Gating the target on `CUDAToolkit_FOUND` therefore only served to make the library unbuildable, and so unshippable, in any environment without `nvcc`. The gate and the dead `${CUDAToolkit_INCLUDE_DIRS}` / `${CUDAToolkit_LIBRARIES}` are gone, and `%files` lists the library, fixing `Installed (but unpackaged) file(s) found: /usr/lib64/libmvgal_cuda.so` in every toolkit-less build root.
- MED-1: `memory.c` no longer fails a strict-warning build — `mvgal_migration_scheduler_dispatch()` declared a `struct timespec ts;` that was never used, left over from an untimed-wait rewrite of the migration condition variable. Removed.
- MED-2: `ai_data_collector.c` no longer fails a strict-warning build — the file used the POSIX timer API (`timer_create`, `struct sigevent`, `SIGEV_THREAD`, `union sigval`) without including `<signal.h>`, producing six cascading `-Werror` diagnostics. The sibling `ai_predictor.c` already included it.
- LOW-1: `cuda_wrapper.c` is clean under `-Wall -Wextra -Werror` — the two cross-GPU copy stubs left their `CUdeviceptr` parameters unused. Annotated with `(void)` casts; no behaviour change.

### Changed
- Version bumped 0.7.8 → 0.7.9 (bugfix release)
- `src/tests/tests/test_all.sh` rewritten against the real tree layout. It referenced roughly nineteen paths that do not exist (`dist/mvgal-0.2.2.tar.gz` from the 0.2.x era, `pkg/debian/`, `pkg/rpm/`, `pkg/arch/`, `pkg/flatpak/`, `pkg/snap/`, and three phantom `benchmarks/{synthetic,real_world,stress}/` binaries) and used `set -e` without `pipefail`. Now 10 sections and 72 checks, all resolving to real files.
- `src/tests/tests/test_cuda_wrapper.sh` rewritten. It was fully broken: a hardcoded stale absolute path (`/home/axogm/Documents/Driver/mvgal`) instead of deriving `BASE_DIR` from `$0`, two tests that printed a verdict without touching the exit status (so a real regression was invisible to CI), and an `nm -D` grep for `cuda_wrapper_init`, which is `static` and could never match. Now 7 real assertions including a `dlopen` harness and the eight interposed CUDA symbols, with real pass/fail counters and a real exit code.
- `test_all.sh`, `test_compile_all.sh` and `test_cuda_wrapper.sh` are clean under `shellcheck --severity=warning`.

## [v0.7.8] — 2026-09-22

### Fixed
- HIGH-1: `mvgal-enroll-mok` no longer reports false success — `mokutil --import` is now fed the password via stdin (the `-p` flag is rejected by mokutil 0.7.2) and the pending MOK list is verified with `mokutil --list-new` before claiming enrollment.
- HIGH-2: Daemon drops capabilities after init — `mvgald` now clears effective/permitted/inheritable sets and prunes the bounding set to `CAP_SYS_ADMIN CAP_DAC_OVERRIDE CAP_SYS_RAWIO`; the systemd unit adds `CapabilityBoundingSet`/`AmbientCapabilities`/`NoNewPrivileges`.
- HIGH-3: `mvgal-status` reports degraded mode — when the `mvgal` kernel module is not loaded it prints `Kernel Module: NOT LOADED (degraded userspace-only mode)` with a MOK enrollment hint, and the hard-coded `Load Balance: 100.00%` is replaced by a real estimate (or `N/A` when fewer than 2 enabled GPUs / no workload data).
- HIGH-4: Vulkan ICD reports a real driver version — `apiVersion`/`driverVersion` are set from the MVGAL version macros in the daemon-GPU path and copied in `mvgal_vkGetPhysicalDeviceProperties` (previously `0.0.0`).
- MED-1: `mvgal-info` DRM fallback reads the `enabled` state from `/etc/mvgal/mvgal.conf` instead of hard-coding every GPU as enabled.
- MED-2: `mvgal-bench` multi-GPU scaling figures are labeled as theoretical estimates, not measured results.
- MED-3: `load-module.sh` resolves module paths via `modinfo -n` instead of a hard-coded `/lib/modules/.../updates/dkms` path.
- MED-4: D-Bus policy for `org.mvgal.MVGAL` is restricted to root and the `mvgal` group (previously open to all users).
- MED-5: `mvgal-hw-validate` attributes device-node failures to "kernel module not loaded" with a load hint instead of a bare FAIL.
- MED-6: `/etc/mvgal/custom_strategy.lua` is now shipped as a no-op stub so the `[custom] script_path` reference in `mvgal.conf` always resolves.

### Changed
- Version bumped 0.7.7 → 0.7.8 (bugfix release)

## [v0.7.7] — 2026-09-21

### Fixed
- CRITICAL-1: Vulkan ICD device dispatch — `vkCreateImage`, `vkGetImageMemoryRequirements` and `vkDestroyImage` were missing from `vk_icdGetDeviceProcAddr`, leaving NULL entries in the loader's device dispatch table. Any app calling `vkCreateImage` (e.g. `vulkaninfo`'s `FillImageTypeSupport`) crashed with SIGSEGV (exit 139). The three image functions are now implemented (tagged allocation records, plausible size/alignment/memoryTypeBits) and registered.
- CRITICAL-2: Vulkan ICD `vkGetPhysicalDeviceQueueFamilyProperties2` wrote past the caller's array — the 1.0 helper writes all queue families starting at element 0's inner struct, overflowing the `VkQueueFamilyProperties2` array and corrupting the pNext chain (heap corruption / SIGABRT under multi-ICD setups). Now fills a temp buffer and copies per element.
- MED-1: Version macros unified — `mvgal-gui --version` now reports 0.7.7 (CMakeLists.txt was stale at 0.7.5 while Cargo.toml and the spec said 0.7.6).

### Changed
- Version bumped 0.7.6 → 0.7.7 (bugfix release)

## [v0.7.6] — 2026-09-17

### Fixed
- CRITICAL-1: Vulkan layer no longer returns `VK_ERROR_LAYER_NOT_PRESENT` from `vkEnumerateDeviceExtensionProperties` for physical devices it did not wrap (e.g. the Mesa dzn ICD). The loader aborted with a `VUID-physicalDevice-parameter` error (SIGABRT, exit 134) in `mvgal_amd_external_mem --scan`; the layer now forwards the call through any registered instance dispatch chain.
- HIGH-1: `mvgal-status` now prints an explicit DEGRADED MODE warning and exits non-zero when the `mvgal` kernel module is not loaded (Secure Boot / MOK rejection previously left the daemon silently running on sysfs/stub data).
- HIGH-2: `mvgal-config -c/--config` now writes to the requested config file — the pkexec helper parsed `--config` but `set_config_value` ignored it and always wrote `/etc/mvgal/mvgal.conf`.
- HIGH-3: Config helper append check is now section-scoped, so a key that also appears in a later section no longer suppresses appending it to the target section.
- MED-1: Daemon `SET_CONFIG` IPC handler validates the payload (printable ASCII + at least one `[section]`) and writes atomically (temp file + rename) instead of truncating the live config with a raw write.
- MED-2: `mvgal-dashboard` with no arguments prints a banner + usage hint instead of exiting silently.
- MED-3: Version macros unified — `mvgal --version` now reports 0.7.6 everywhere (`MVGAL_VERSION_PATCH` was stale at 3 while the string said 0.7.5).

### Changed
- Version bumped 0.7.5 → 0.7.6 (bugfix release)

## [v0.7.5] — 2026-09-15

### Fixed
- CRITICAL-1: DKMS install — `BUILT_MODULE_LOCATION=/kernel` for all modules so DKMS finds the `.ko` files built into the `kernel/` subdirectory. The previous `MAKE[1]` copy approach never ran because DKMS executes only one make command.
- CRITICAL-2: Secure Boot — `%post -n mvgal-dkms` now signs the DKMS-installed modules in `/lib/modules/*/updates/dkms` with the per-machine MVGAL key (previously only the kernel-tree modules were signed, so DKMS modules were rejected under Secure Boot). `mvgal-enroll-mok` now generates a one-time password when `-p` is omitted and always passes it to `mokutil --import`, so enrollment works through pkexec without a TTY.
- CRITICAL-3: Vulkan ICD implements the WSI entry points the loader requires — `vkGetPhysicalDeviceSurfaceSupportKHR`, `SurfaceCapabilitiesKHR`, `SurfaceFormatsKHR`, `SurfacePresentModesKHR`, plus `FormatProperties2`, `ImageFormatProperties2`, `SparseImageFormatProperties2`, `ExternalBuffer/Fence/SemaphoreProperties`, `ToolProperties` — so apps no longer abort with "ICD does not export vkGetPhysicalDeviceSurfaceSupportKHR!".

## [v0.7.4] — 2026-09-07

### Fixed
- CRITICAL-1: DKMS build layout — `dkms.conf` now copies the built `.ko` files from the `kernel/` subdirectory up to the DKMS build root so `dkms install` actually finds and installs `mvgal.ko` / `mvgal_ntsync.ko`; spec `%post` no longer swallows `dkms build`/`dkms install` failures
- CRITICAL-2: Vulkan ICD now exposes a placeholder physical device (instead of 0 devices) when no physical GPU is available or the daemon is not running
- CRITICAL-3: OpenCL CMake propagation fixed — `OpenCL_LIBRARIES`/`OpenCL_INCLUDE_DIRS` are now populated from the pkg-config result so the ICD links the loader correctly
- HIGH-1: `mvgal_amd_external_mem --no-mvgal` now implies `--scan` instead of printing usage
- HIGH-2: `mvgal-dashboard` and `mvgal-gui` gained `--check`/`--self-test` for non-hanging headless verification
- HIGH-3: `mvgal-enroll-mok -p/--password` is now passed to `mokutil --import` so enrollment works without a TTY through pkexec
- MED-1: `mvgal-probe` exits 0 when the DRM sysfs fallback detects GPUs (was 2)
- MED-2: `mvgal-steam-setup` with no arguments prints usage and exits 0
- MED-3: `mvgal-config set-power-profile` help now marks the option AMD-only and the error suggests `mvgal list-gpus`
- MED-4: `mvgal-load`/`mvgal-unload` self-escalate via pkexec using the existing `mvgal-pkexec-helper.sh`

### Changed
- Version bumped 0.7.3 → 0.7.4 (bugfix release)

## [v0.7.3] — 2026-09-02

### Fixed
- CRITICAL-2: `mvgal`/`mvgal-config` config writes now route through the `-c`-specified config file instead of always writing the default path; `mvgal-pkexec-helper.sh` gained a `--config` option
- HIGH-1: D-Bus policy now takes effect immediately after install — spec `%post` reloads the D-Bus daemon
- HIGH-2: `mvgal_amd_external_mem --scan` prints progress before each blocking Vulkan call and gained `--no-mvgal` to enumerate real vendor ICDs only (bypasses the MVGAL ICD)
- HIGH-3: `mvgal-dashboard` prints a startup banner when launched from a terminal so it no longer looks like it hangs with no output
- HIGH-4: `mvgal --version` reported 0.7.1 because `MVGAL_VERSION_PATCH` was stale; version macros unified
- MED-1: `mvgal-bench` accepts `synthetic`/`realworld` suite aliases matching `mvgal --help`
- MED-2: `mvgal-probe` no longer passes a closed fd to UAPI ioctls when the module is absent, and honors `-j` in the DRM sysfs fallback
- MED-4: `mvgal stop` returns non-zero when the daemon is not running
- MED-5: `mvgal start`/`stop`/`restart` detect systemd via `/run/systemd/system` instead of `systemctl is-system-running`, so degraded systems still use the systemd unit
- MED-6: `mvgal-gui` disables xdg-desktop-portal registration in the Application constructor (defense in depth)
- MED-7: `mvgal-compat` no longer shows the "Unknown title" note for applications found in the compatibility database
- MED-8: `--version` added to `mvgal-config`, `mvgal-probe`, `mvgal-enum`, `mvgal-hw-validate`, `mvgal-status`, `mvgal-compat`, and `mvgal-bench`

### Changed
- Version bumped 0.7.2 → 0.7.3 (bugfix release)

## [v0.7.2] — 2026-09-01

### Fixed
- CRITICAL-2: `mvgal-enroll-mok` false positive — verify output contains 'is enrolled'
- CRITICAL-3: daemon reads `[core] default_strategy` from config and maps it to the scheduler mode
- CRITICAL-4: D-Bus policy adds `receive_sender` for signal reception
- HIGH-2/3: `QT_ENABLE_PORTAL=0` set before `QApplication` construction (GUI + dashboard) to prevent portal hangs
- HIGH-4: `mvgal-status` falls back to `pidof` when systemctl is unavailable
- HIGH-5: `mvgal-info` falls back to `pidof` on socket ENOENT
- MED-2/3: `mvgal-config` uses `strtol` with validation instead of `atoi`
- MED-5: `modeToString` handles the `AI_DRIVEN` enum

### Changed
- Version bumped 0.7.1 → 0.7.2 (bugfix release)

## [v0.7.1] — 2026-09-01

### Fixed
- DKMS build failure: `kernel/Makefile` was a CMake-generated file with hardcoded local paths; replaced with a Kbuild wrapper that delegates to the kernel build system
- `mvgal-load` used the wrong module path and was missing `mvgal_mtt` and `mvgal_adreno`; now points at `/updates/dkms` and loads all 7 modules
- Custom strategy was accepted without verifying the script exists; both `mvgal` and `mvgal-config` now require `/etc/mvgal/custom_strategy.lua`
- `mvgal status` always reported "single GPU" because the CLI did not load the default config; now loads `/etc/mvgal/mvgal.conf` by default
- `config/mvgal.conf` enabled `gpu_1` on single-GPU systems; now disabled

### Changed
- Version bumped 0.7.0 → 0.7.1 (bugfix release)

## [v0.7.0] — 2026-08-31

### Added
- Multi-vendor OpenCL ICD aggregation: platforms/devices from all vendor ICDs merged into one logical OpenCL platform
- `-Bsymbolic-functions` link flag to fix re-entrant deadlock in the OpenCL interceptor
- `mvgal` CLI OpenCL platform/device enumeration reporting

### Changed
- Version bumped 0.6.0 → 0.7.0 across spec, CMake, Rust workspace, kernel module, daemon, GUI, dashboard, mvgal-bench, libmvgal, docs, and README

## [v0.4.0] — 2026-06-07

### Added
- GPU power management: NVML-based frequency/thermal control, sysfs power limit fallback, AMD PPL interception wrappers
- Dynamic GPU scoring scheduler with real-time telemetry integration
- NTSYNC kernel module with cross-device synchronization ioctls
- Multi-vendor Vulkan barrier translation and shader backend dispatching
- PCIe P2P DMA support with connectivity matrix in UAPI
- AI-driven scheduler model inference and prediction
- Unified VRAM heap management with DMA-BUF zero-copy
- Real-time Intel GPU VRAM and utilization queries
- NVML loader for NVIDIA power/temperature monitoring
- Proton bridge for Steam/Proton integration
- Full-stack build support via DKMS
- Tool suite: mvgal-info (heap tracking), mvgal-bench, mvgal-compat documentation
- P2P and DMA-BUF telemetry in kernel UAPI
- Cross-platform multi-GPU abstraction layers
- RPM/COPR: vendored Rust deps for offline builds, multi-distro support (Fedora 40-44, Rawhide, RHEL/AlmaLinux/Rocky 9 & 10, CentOS Stream 9 & 10, openSUSE Tumbleweed, Amazon Linux 2023)
- Author metadata updated to 'AxoGM' project-wide

### Changed
- Kernel module: C89 compat fixes, MODULE_IMPORT_NS threshold lowered to 6.12.0
- CMake: improved kernel version detection, LTO gated behind GCC >= 9
- PID files migrated to /run, D-Bus event loop integrated
- Daemon status IPC handling refactored
- Rust crate versions synced to workspace 0.4.0 (fence_manager, memory_safety, capability_model)
- All version references (spec, README, CMake) synced to 0.4.0

### Fixed
- Kernel module struct redefinition and duplicated code in mvgal_device.c
- Missing linux/version.h include in mvgal_device.c
- GCC 15+ RHEL_RELEASE_VERSION preprocessor syntax error
- class_create compat for EL9, libelf for EL8, Tumbleweed build scripts
- SPEC: LTO guard for GCC version, EL8 cmake bypass, glob patterns, Source0 URL
- RHEL 8 LTO linker errors for static archives and tools
- Daemon init order, IPC parsing, socket EACCES cleanup
- Vulkan 1.3 API guard for legacy headers
- Mageia kernel header paths and empty kernel-module.list
- Prometheus and SYCL backend static libs in spec
- Build: all -Werror warnings resolved (26/26 compile tests)

### Removed
- Stale Module.symvers and modules.order generated kernel module files
- Stale GitHub Actions CI/CD workflows (ci.yml, copr.yml)

## [v0.2.2] — 2026-05-16

### Changed
- Bumped active project, runtime, API wrapper, Vulkan ICD, Steam compatibility,
  UI, binding, and packaging metadata from 0.2.1/older stale versions to 0.2.2.
- Added Nix and Gentoo package metadata to the supported distribution set.

### Fixed
- Runtime daemon scheduler queue consumption and wait predicate behavior.
- Runtime daemon memory replication deadlock when populating additional GPUs.

### Added
- Remote GPU network pooling: UDP/TCP peer discovery, heartbeat health tracking,
  RemoteGpu integration with DeviceRegistry, latency-weighted scheduler scoring
- AI-driven scheduler: `mvgal_ai.h` model inference C API (`load_model`, `predict`),
  `[ai_scheduler]` config section, runtime enable/disable toggle
- Cross-crate Rust FFI integration test suite (`safe/ffi_tests/`) — 9 tests
  validating fence, memory, and capability lifecycle across C FFI boundaries

### Changed
- Rust FFI audit: `panic::catch_unwind` wrappers on all 19 `extern "C"` functions
  across `capability_model`, `fence_manager`, `memory_safety`
- Metrics collector expansion with additional GPU telemetry fields

### Fixed
- SDL error handling in benchmarks
- `mvgal_resolve` type mismatch in stress benchmark
- Unused variable warnings in stress benchmark
- Missing CMake include paths for `mvgald` target

### Removed
- Stale GitHub Actions CI/CD workflows (ci.yml, copr.yml)

## [v0.2.1] — 2026-05-01

### Added
- RPM/COPR packaging: spec file fixes for Fedora, conditional OpenCL, debuginfo
- Vulkan ICD with device, memory, command buffer, and sync entry points
- Real GPU querying for Vulkan ICD, stress benchmark cleanup
- Vulkan API interception tests
- Fedora COPR package badge and install instructions
- Configurable GPU selection strategies: AFR, single, all-device modes
- Automatic frame rendering (AFR) support for aggregated Vulkan devices
- Dynamic load balancing with mutex lifecycle fix in Vulkan device group emulator
- GPU driver telemetry integration into load balancer
- Cross-vendor semaphore synchronization and tile assembly logic
- Kernel stub ABI, Vulkan layer updates, pkexec privilege helper
- Steam/Proton compatibility layer

### Changed
- CMake: use GNUInstallDirs for proper lib64 detection, compatibility aliases
- RPM spec: remove non-ASCII chars for RPM 6.x compatibility
- Project homepage URL updated
- Documentation rewritten based on full code analysis

### Fixed
- Vulkan 1.4 header incompatibilities and duplicate declarations
- CMake nesting error in Vulkan detection logic
- Manual Vulkan header search fallback, path syntax
- GCC 15+ implicit-declaration error in `mvgal_rewrite_update_gpu_utilization`
- Missing MVGAL_INCLUDE_DIRS on Vulkan layer target
- Dead `mvgal_rewrite_update_gpu_utilization` call removed
- Forward declaration for `mvgal_get_queue_family_properties` in device_group.c
- Function name mismatch (`mvgal_gpu_` → `mvgal_`) in device_group.c
- Build fixes for openSUSE, Mageia 8 compat

## [0.2.1-5..0.2.1-12] — 2026-04/05

### Added
- Moore Threads Driver Installer with Loginwall Support
- Multi-Vendor Vulkan Device Group Emulation
- Dynamic Workload Rebalancing Engine
- Security Policies (Polkit)
- Weighted dynamic load balancing for SFR
- Moore Threads vendor ID (0x1ED5)

### Fixed
- RPM debuginfo package conflict
- Spec file to match actual build outputs

## [0.2.0-1] — 2026-04-21

### Added
- GPU enumeration and capability discovery
- Device group creation and management
- Basic workload distribution across GPUs
- Initial Vulkan device group emulation
- Compute kernel dispatch infrastructure

## [0.1.0-1] — 2026-04-20

### Added
- Initial project structure and build system
- Multi-vendor GPU abstraction layer design
- Basic memory management for cross-device buffers
- Fence synchronization primitives
- Core API specification

[v0.2.2]: https://github.com/TheCreateGM/mvgal/releases/tag/v0.2.2
[v0.2.1]: https://github.com/TheCreateGM/mvgal/releases/tag/v0.2.1

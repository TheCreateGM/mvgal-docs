---
tags: [mvgal, hardware, compatibility, reference]
aliases: [Hardware Compatibility, Hardware]
mvgal_version: "0.7.53"
mvgal_verified: 2026-12-12
mvgal_role: reference
mvgal_order: 12
---

# MVGAL Hardware Compatibility

> Source metadata is **0.7.53**; the source changelog documents releases through **0.7.53**. This page describes discovery and probed interfaces, not certification of GPU workload execution.

## GPU discovery

The kernel and userspace components recognize PCI vendor IDs for AMD (`0x1002`), NVIDIA (`0x10de`), Intel (`0x8086`), and Moore Threads (`0x1ed5`). The kernel module discovers devices read-only; it does not bind them away from the native vendor driver. The repository also contains an Adreno adapter stub whose operations report unsupported.

The kernel PCI ID table (`kernel/mvgal_core.c`) includes entries for the Moore Threads MTT S30 (`0x1ED5:0x0102`), Intel UHD Graphics 770 (`0x8086:0x4680`), and other supported devices. The kernel matches display-class PCI devices in three classes: VGA (`0x0300`), 3D controllers (`0x0302`), and **Generic Display Controllers** (`0x0380`, `PCI_CLASS_DISPLAY_OTHER`) — the latter being the class Intel integrated GPUs enumerate as. Since v0.7.31, the kernel also **skips** display-class PCI devices whose native driver is not bound (no `pdev->driver`), so a blacklisted GPU like the MTT S30 is invisible to both kernel and userspace enumeration. This fixes the GPU-index mismatch where the kernel assigned an index to a device userspace could never see.

| Vendor | Native driver examples | What to verify |
|--------|-------------------------|----------------|
| AMD | `amdgpu` | Device appears in MVGAL output; inspect reported capability mask |
| NVIDIA | `nvidia` | Device appears in MVGAL output; inspect reported capability mask |
| Intel | `i915`, `xe` | Device appears in MVGAL output; inspect reported capability mask |
| Moore Threads | `mtgpu`, `mtgpu_drv` | Device appears in MVGAL output; inspect reported capability mask |
| Qualcomm Adreno | platform-specific | Adapter is a stub; do not assume operational support |

> [!warning] A GPU with no bound driver is silently skipped
> Since v0.7.31, both the kernel module (`mvgal_enumerate_gpus()`) and the
> userspace daemon (`DeviceRegistry::enumeratePciDevices()`) skip
> display-class PCI devices whose native driver is not bound — `pdev->driver`
> is `NULL` when the device is blacklisted or no driver is loaded. The device
> is still physically present on the PCI bus but is invisible to MVGAL
> enumeration. If a GPU is expected but absent, check for a blacklist entry in
> `/etc/modprobe.d/` and verify the driver is installed and not blocked.
> `mvgal-enum` and `mvgal list-gpus` additionally scan PCI and emit a warning
> naming any display-class GPU with known vendor IDs that has no DRM card
> node, so the omission is no longer silent.

## Runtime capability boundaries

The 0.7.12 source changelog says capabilities are set from runtime probes rather than inferred from vendor family. It explicitly states that `kernel-submit`, `kernel-vram`, `dmabuf-export`, and `wait-idle` are not set for any vendor in the current implementation. DMA-BUF import and buffer-object query capability bits may be reported when the relevant driver owns the PCI function; that does not prove a complete cross-vendor transfer path.

Do not interpret a supported kernel version, recognized PCI ID, compiled vendor adapter, or API declaration as evidence that a GPU combination can run workloads through MVGAL. Record the reported capability bits and test the exact operation.

## Inspect the system

```bash
lspci -nn | grep -Ei 'VGA|3D|Display'
ls -l /sys/class/drm/
lsmod | grep -E 'amdgpu|nvidia|i915|xe|mtgpu'
mvgal-info
mvgal-status --once
```

If a GPU appears in `lspci` but not in `mvgal-info`, its kernel driver may be
blacklisted or not installed. Since v0.7.31, `mvgal-enum` and `mvgal list-gpus`
emit a warning to stderr naming any display-class PCI GPU with a known vendor
ID (AMD, NVIDIA, Intel, Moore Threads) that has no DRM card node — check
`/etc/modprobe.d/` for blacklist entries and confirm the native driver is
installed and loadable.

For reproducible compatibility reports, include the GPU model and PCI ID, native driver and version, kernel version, MVGAL source/package version, reported capability mask, and the test result for discovery, allocation, submission, synchronization, and transfer separately.

## Hardware validation status

The source repository contains test scaffolding and vendor adapters. A build or passing synthetic/unit test is not physical-hardware certification. No blanket “production supported” matrix is claimed here; consult the source changelog, runtime probe output, and hardware-specific validation results.

The source tree's `docs/HARDWARE_VALIDATION_2026-10-25.md` records a bench run on a three-vendor host — AMD Navi 24, NVIDIA RTX 3050 and Intel Arc A380 — with ctest 27/27 (4.73 s) including `uapi_probe`, and 71/71 across the full suite. That is dated evidence for that host, not a blanket support matrix; the same document keeps synthetic, single-vendor and multi-vendor results separate.

The source tree's `docs/HARDWARE_VALIDATION_2026-11-14.md` records a later pass on the same three-vendor host (kernel 7.3.3-300.fc45, Fedora 45): ctest 32/32 (7.94 s) in `build_check` and 30/30 (7.85 s) in `build_output`, a per-GPU × per-API dispatch matrix (OpenCL/CUDA/Vulkan `COMPLETE` on NVIDIA; Vulkan and OpenCL `COMPLETE` on Intel Arc A380 and AMD RX 6400; CUDA on non-NVIDIA GPUs returns an honest `ERROR (error_code=6)`), and `COMPLETE [PARTITIONED across multiple physical GPUs]` for OpenCL and Vulkan. It proves real kernel execution through the daemon IPC → scheduler → `ExecutionBackend` path for the embedded reference kernel only — not arbitrary workloads, graphics paths, DMA-BUF/P2P transfers, hotplug, or MTT hardware.

The source tree's `docs/HARDWARE_VALIDATION_2026-11-21.md` records a later pass on the same three-vendor host (kernel 7.3.4-300.fc45, Fedora 45, NVIDIA driver 620.70.06, Mesa 26.2.7). Two results matter for compatibility planning:

- **Measured cross-vendor DMA-BUF pair matrix** (`test_dmabuf_pairs`, real Vulkan `VK_EXTERNAL_MEMORY_HANDLE_TYPE_DMA_BUF_BIT_EXT` export/import with CPU-validated patterns): only **AMD RADV as exporter** pairs passed — AMD→NVIDIA and AMD→Intel round-tripped GPU-written data through a real dma-buf fd with no host staging. NVIDIA→AMD, NVIDIA→Intel, Intel→AMD and Intel→NVIDIA all failed at import or submission even though `vkGetPhysicalDeviceExternalBufferProperties` advertised EXPORTABLE/IMPORTABLE for every pair. The advertised capability flags therefore overstate what these drivers do; the daemon now consults the measured per-pair table (`/etc/mvgal/dmabuf_pairs.conf`) rather than the flags.
- **First measured pooled-vs-single speedup** (`bench_pooled_vs_single.sh`): the OpenCL backend's partitioned dispatch beat the best single GPU by 1.14x–1.49x at 1M–33M elements (with per-chunk CPU validation inside the pooled time), while the Vulkan backend's partitioned dispatch was 1.5x–2.8x *slower* — the Intel Arc A380 dominates that backend 3–5x and the planner's heuristic weights ran the pool at the slowest chunk's pace. v0.7.47 replaced heuristic weights with measured-throughput EWMA and added projected-time auto-fallback to best-single. One trivially parallel reference kernel; graphics workloads are not represented.

The same pass added `mvgal-caps`, measured on this host: all three devices attributed for Vulkan/OpenCL/VA-API, CUDA available on the NVIDIA device only, `llvmpipe` correctly left unattributed, and the kernel module's virtual render node skipped with a reason. See the source document for the full per-device table, caveats and log references.

The source tree's `docs/AUDIT_2026-11-22.md` and `docs/TEST_REPORT.md` plus `docs/hardware_logs/2026-11-22/` record the 0.7.48 pass on the same three-vendor host (kernel 7.3.4-300.fc45, Fedora 45, NVIDIA driver 620.70.06, Mesa 26.2.7; assessment ctest **55 PASS / 1 SKIP** across 56 entries, `hotplug_real` privilege-gated). Results that matter for compatibility planning:

- **Fan/voltage/parking control is measured, not assumed** (`fan_vf_control.log`, `pci_runtime_pm.log`). AMD Navi 24 exposes `pwm1`/`pwm1_enable` but both are root-only — an unprivileged duty write reports `refused`. NVIDIA GA107 exposes no hwmon fan control (NVML lacks the `pwm1_enable` path) — enabling fan control is refused, not emulated. Intel DG2's `i915` hwmon exports only `temp1_input`/`fan1_input` — `no-hardware-path`. **No GPU on the bench exposes `pp_od_clk_voltage` or `gpu_od/`**, so every voltage-offset request reports `no-hardware-path` and the read-back-verify branch has never run on real hardware. `power/control` read `auto` on AMD and NVIDIA, `on` on Intel (the driver's own choice).
- **Cross-API AUTO dispatch measured** (`auto_dispatch.log`): a multi-form user kernel (`--kernel`/`--spirv`/`--ptx`) resolved chunks to OpenCL (NVIDIA), Vulkan (Intel) and OpenCL (AMD); the pooled result matched the single-GPU reference exactly.
- **Library DMA-BUF P2P label now requires measured evidence** (`p2p_label_xcheck.log`): `mvgal_dmabuf_p2p_is_supported()`/`mvgal_dmabuf_get_copy_method()` consult the same measured pair table as the daemon and report `CPU` for FAIL/SKIP/unknown pairs.
- **Kernel allocation NULL dereference fixed**: `memory_alloc_e2e` drives both IPC protocols and requires the daemon to still be answering — previously any allocation request killed it.

The source tree's `docs/BENCHMARKS.md` records the first real microbenchmark run (`mvgal-microbench`, 2026-11-28, kernel 7.3.6-300.fc45, NVIDIA driver 620.73.04, same three-GPU host): 6 ordered GPU-pair transfers measured PASS with integrity hashes — `cpu-staged` 10.6–12.6 GiB/s, `dmabuf-pair` 4.4–5.3 GiB/s on the two measured-PASS AMD-exporter pairs, 64 B round-trip latency 3.9–8.6 µs, and a 61 ns mean userspace fence round trip. The bench also exposed and now gates a DMA-BUF GPU→GPU copy corruption fix (short splice transfers reporting success). These are **library-path** numbers, not titled-game results; `microbench_matrix` gates integrity only, never throughput.

The source changelog's 0.7.50 entry records the first measured **stencil** runs on the same three-vendor host (`test_stencil_dispatch`, 2026-11-29): 1M elements over 20 steps partitioned across AMD RX 6400, NVIDIA RTX 3050 and Intel Arc A380 verifies against the CPU reference with max absolute error 0 and 120 halo values exchanged; 8M elements over 50 steps likewise. The prefix-scan primitive (`test_prefix_scan`, 1238 assertions) is exact-integer checked but is a userspace library path, not a daemon dispatch. Frame pacing (`test_frame_pacer`, `test_vulkan_present_pacing`) is verified with a real headless swapchain through the layer on this host.

The source tree's `docs/TESTING.md` and `docs/hardware_logs/2026-12-05/` record the 0.7.52 pass on the same three-vendor host (kernel 7.3.6-300.fc45, Fedora 45, GCC 16.2.1): CTest **78 tests: 77 passed, 1 skipped (`hotplug_real`), 0 failed**, and the custom toolchain suite **125 passed / 0 failed / 0 skipped** including compile+run `.mvgt` cases on the real GPUs. Two media/synchronization measurements matter for compatibility planning:

- **VA-API routing is real but narrow** (`test_gst_vaapi_route.sh`, 7/7): a GStreamer `va` H.264 decode under `LD_PRELOAD=libmvgal_vaapi.so` completes when routed to an H.264-capable render node and fails when forced onto the decode-incapable AMD node; auto mode completes. This proves display-placement routing for the tested FFmpeg/GStreamer `va` path only — not OBS, not NVENC, not VA surface transfer between vendors.
- **Cross-vendor timeline semaphores are not portable** (`test_dmabuf_timeline`): AMD→Intel completes 8/8 timeline-ordered rounds with no queue-idle and no host fence wait; every NVIDIA-involving pair fails at semaphore-fd import (`VK_ERROR_INITIALIZATION_FAILED`/`VK_ERROR_UNKNOWN`), and Intel-export dma-buf import fails as the earlier pair matrix recorded. Treat timeline-fd cross-vendor sync as AMD→Intel-only on this bench.

The same pass re-measured stencil projection (`benchmarks/results/2026-12-05-stencil-projection.txt`): projected split 322–325 ms vs 403 ms measured and projected single 234–240 ms vs 296 ms measured at 33,554,432 elements/16 steps — the pool still lost to best-single on this benchmark, and the earlier `bench_stencil.sh` 1.25–1.80x slower split result stands as the honest multi-GPU stencil number.

The source tree's `docs/TESTING.md` records the 0.7.53 pass on the same three-vendor host (2026-12-11/12, `build_agent` Release+LTO): CTest **81 tests: 80 passed, 1 skipped (`hotplug_real`), 0 failed**, with the new `media_plan_ipc` test at **19 pass / 0 fail** — it pins the daemon→`mvgal-media` helper argv mapping on both protocols, relay fidelity, impossible-plan semantics (helper exit 1 = valid answer), missing-helper NOT_FOUND, malformed-output hard error, closed-set validation before any exec, and agreement between the daemon-relayed plan and a direct `mvgal-media plan --json` on the real hardware. The SBOM check confirms the licence boundary held: aggregate `(MIT OR Apache-2.0) AND GPL-2.0-only AND GPL-3.0-only AND MIT`, with the new daemon files MIT and the planner still a separate GPL process.

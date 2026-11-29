---
tags: [mvgal, steam, proton, guide]
aliases: [Steam Integration, Steam, Proton]
mvgal_version: "0.7.50"
mvgal_verified: 2026-11-29
mvgal_role: guide
mvgal_order: 15
---

# MVGAL Steam/Proton Integration

> [!warning] Read this before the sections below
> Two facts about the current tree govern almost everything on this page:
>
> 1. **The Vulkan interception layer is real and installed, and since v0.7.50 the frame pacer is on the presentation path.** The layer intercepts `vkQueuePresentKHR` and, with `MVGAL_FRAME_PACING=1`, holds each present on a refresh-aligned slot before forwarding it to the driver (`mvgal_fp_acquire_slot()`; refresh from `MVGAL_REFRESH_HZ`, else the connected DRM output's mode via libdrm, else 60 Hz). This is still a software interval wait, not a hardware vblank — see [§4](#4-frame-pacer). The daemon's own pacer instance is created at startup but its asynchronous `mvgal_fp_submit_frame()` queue path still has no production caller.
> 2. **`compat/steam/` is not built; `compat/wow64/` and `compat/windows/` are (under `MVGAL_ENABLE_FULL_STACK`).** Since v0.7.49 `compat/CMakeLists.txt` exists but adds only the `wow64` and `windows` subdirectories — `compat/steam/`, `compat/ntsync/`, `compat/ldpreload/`, `compat/vulkan_layer/`, `compat/dxvk_bridge/` and `compat/vkd3d_bridge/` remain unbuilt source. The v0.7.48 wow64/windows builds are unchanged: `libmvgal_wow64_fs_redir.so` (a WoW64 filesystem-redirection path-mapping service with the `mvgal-wow64-redir` tool — explicitly **not** connected to Wine/Proton) and `libmvgal_dll_shim.so` (a DLL hotfix name→handler registry — plumbing only, no export set or Wine loader integration). The Proton plugin and the WoW64 thunk layer remain dormant source. Separately, the v0.7.49 ctest `proton_smoke` builds a Win32 Vulkan compute app (MinGW, 64- and 32-bit) and runs it under Proton Experimental — layer interception, CPU-verified dispatch, NTSYNC coexistence and the WoW64 path all pass on the three-vendor bench.

**Source version:** 0.7.50
**Date:** November 2026

---

## Table of Contents

1. [Overview](#1-overview)
2. [Integration Methods](#2-integration-methods)
3. [Vulkan Layer Integration](#3-vulkan-layer-integration)
4. [Frame Pacer](#4-frame-pacer)
5. [Alternate Frame Rendering (AFR)](#5-alternate-frame-rendering-afr)
6. [NTSYNC](#6-ntsync)
7. [WoW64 Support](#7-wow64-support)
8. [Configuration](#8-configuration)
9. [Troubleshooting](#9-troubleshooting)
10. [Known Limitations](#10-known-limitations)
11. [Performance Tips](#11-performance-tips)
12. [Future Improvements](#12-future-improvements)
13. [Documentation Corrections in This Revision](#13-documentation-corrections-in-this-revision)

---

## 1. Overview

MVGAL's Steam and Proton integration consists of four pieces. Their status differs sharply:

| Component | Location | Status |
|-----------|----------|--------|
| **Vulkan implicit layer** | `src/userspace/intercept/vulkan/`, installed as `/usr/share/vulkan/implicit_layer.d/VK_LAYER_MVGAL.json` | **Working.** Intercepts 38 Vulkan entry points. |
| **Steam launch-option writer** | `tools/mvgal-steam-setup.c`, installed as `/usr/bin/mvgal-steam-setup` | **Working.** Edits Steam's `appinfo.vdf` `LaunchOptions`. |
| **Per-game profiles** | `runtime/daemon/steam_profile_loader.cpp`, reads `/etc/mvgal/steam_profiles/*.conf` | **Working.** Loaded by the daemon. |
| **Frame pacer** | `steam/mvgal_frame_pacer.c` (static lib `mvgal_frame_pacer`) | **Live in the Vulkan layer since v0.7.50** — paces `vkQueuePresentKHR` when `MVGAL_FRAME_PACING=1`; see [§4](#4-frame-pacer). |
| **Proton plugin** | `compat/steam/mvgal_proton.cpp` | **Not built** (`compat/CMakeLists.txt` exists since v0.7.49 but does not add `compat/steam/`). |
| **WoW64 thunk layer** | `compat/wow64/wow64_thunk.c` | **Not built.** A different file, `src/userspace/win32/wow64_thunk.c`, *is* built. |
| **Steam compatibility tool** | `steam/toolmanifest.vdf`, `steam/compatibilitytool.vdf` | **Not installed by any package.** |

---

## 2. Integration Methods

### 2.1 Steam Launch Options

The canonical form is built by `mvgal_execution_prepare_profile()` in `src/userspace/execution/execution.c:879`:

```bash
MVGAL_ENABLED=1 MVGAL_VULKAN_ENABLE=1 MVGAL_STRATEGY=afr MVGAL_GPUS=0x3 MVGAL_LOW_LATENCY=0 %command%
```

For manual use in Steam's *Properties → Launch Options*, the reliable subset is:

```bash
MVGAL_VULKAN_ENABLE=1 MVGAL_STRATEGY=afr %command%
```

> [!note] Not every variable the daemon emits is consumed
> `MVGAL_ENABLED`, `MVGAL_GPUS`, `MVGAL_LOW_LATENCY`, `MVGAL_STEAM_MODE` and `MVGAL_PROTON_MODE` are all written into the child environment by `execution.c:857-881`, but a search for `getenv()` across the tree finds **no reader** for `MVGAL_GPUS`, `MVGAL_LOW_LATENCY`, `MVGAL_STEAM_MODE`, `MVGAL_PROTON_MODE` or `MVGAL_ENABLED`. `MVGAL_STRATEGY` is read by the execution and interception layers. `ENABLE_MVGAL` was listed in earlier revisions as read by `compat/steam/mvgal_proton.cpp:89`, but that file lives in `compat/steam/`, which is **not built** (see §1) — so `ENABLE_MVGAL` has no consumer in the installed tree 0.7.31. Use `MVGAL_VULKAN_ENABLE=1` to activate the Vulkan layer.

### 2.2 Steam Compatibility Tool

> [!danger] Not packaged
> The `steam/` directory ships VDF manifests that would let Steam list MVGAL as a selectable compatibility tool, but **no RPM, deb or flatpak installs them** and nothing copies `mvgal_steam_compat.sh` into place. The only Steam-facing tooling that is actually installed is `mvgal-steam-setup` (see [§8.1](#81-steam-launch-option-writer)).

To register the tool manually, copy the directory into Steam's compatibility-tools location and restart Steam:

```bash
cp -r steam/ ~/.steam/root/compatibilitytools.d/mvgal/
```

The tool manifest is KeyValues, not JSON:

```text
"manifest"
{
    "commandline"    "/mvgal_steam_compat.sh %verb%"
    "use_sessions"   "1"
}
```

`steam/compatibilitytool.vdf` registers the tool and sets the environment Steam injects:

```text
"MVGAL-0.2.2"
{
    "install_path"  "."
    "display_name"  "MVGAL 0.2.2 (Multi-Vendor GPU Aggregation)"
    "from_oslist"   "linux"
    "to_oslist"     "linux"
    "environment"
    {
        "WINEDLLOVERRIDES"  "mvgal_wow64=n,b"
        "PROTON_NO_ESYNC"   "1"
        "PROTON_NO_FSYNC"   "1"
        "WINE_NTSYNC"       "1"
        "MVGAL_NTSYNC_ENABLE" "1"
    }
}
```

> [!warning] Two problems with the shipped VDFs
> - The tool ID and display name still say **0.2.2**, and the source release is 0.7.50.
> - `MVGAL_NTSYNC_ENABLE` is set here but **no code reads it**. The NTSYNC userspace library in `compat/ntsync/ntsync.c` does not consult any environment variable; it opens `/dev/mvgal_ntsync` directly.

### 2.3 Environment Variables

Variables with a real consumer:

| Variable | Values | Consumed by | Mechanism | Description |
|----------|--------|-------------|-----------|-------------|
| `MVGAL_VULKAN_ENABLE` | `1` | **Vulkan loader** | manifest `enable_environment` | Activate the interception layer |
| `MVGAL_VULKAN_DISABLE` | `1` | **Vulkan loader** | manifest `disable_environment` | Force the layer off for a launch |
| `MVGAL_VULKAN_DEBUG` | `0` / `1` | `src/userspace/intercept/vulkan/vk_layer.c:131` | `getenv()` | Layer debug logging |
| `MVGAL_STRATEGY` | see [§5.3](#53-strategy-names) | execution and interception layers | Scheduling strategy |
| `MVGAL_FRAME_PACING` | `1` | `src/userspace/intercept/vulkan/vk_layer.c` | `getenv()` | **Since v0.7.50:** enable refresh-aligned present pacing in the layer |
| `MVGAL_REFRESH_HZ` | Hz | `src/userspace/intercept/vulkan/vk_layer.c` | `getenv()` | **New in v0.7.50:** explicit refresh-rate override; otherwise the connected DRM output's mode (libdrm), otherwise 60 Hz |
| `MVGAL_FRAME_PACING_DEBUG` | any | `steam/mvgal_frame_pacer.c` | `getenv()` | Frame-pacer trace output |
| `MVGAL_DAEMON_SOCK` | path | daemon/IPC | `getenv()` | Override the control socket path |
| `MVGAL_SOCKET_PATH` | path | daemon/IPC | `getenv()` | Override the control socket path |
| `MVGAL_RUN_DIR` | path | daemon | `getenv()` | Override the run directory |
| `MVGAL_NO_DAEMON` | any | daemon | `getenv()` | Run without the privileged daemon |
| `MVGAL_FORCE_AVAILABLE` | any | daemon | `getenv()` | Treat GPUs as present regardless of probe |
| `MVGAL_D3D_ENABLED` | `0` / `1` | Direct3D interop | `getenv()` | Enable the D3D wrapper |
| `MVGAL_ICD_DEBUG` | any | Vulkan ICD | `getenv()` | ICD debug logging |
| `MVGAL_ICD_TIMEOUT_MS` | ms | Vulkan ICD | `getenv()` | ICD probe timeout |
| `MVGAL_AMD_LLVM_PATH` | path | AMD interop | `getenv()` | Override the LLVM path |
| `MVGAL_CUDA_MIGRATE` | any | CUDA interop | `getenv()` | Force migration behaviour |
| `MVGAL_CUDA_DEBUG` | `0` / `1` | CUDA interop | `getenv()` | Since v0.7.28, `=1` raises the wrapper's log level to DEBUG so the BDF attribution line is visible — `mvgal_init()` otherwise initializes the logger at WARN, which would suppress the wrapper's INFO/DEBUG lines |
| `MVGAL_ROOT` | path | build tooling | `getenv()` | Repository root |
| `MVGAL_BUILD_DIR` | path | build tooling | `getenv()` | Build directory |
| `MVGAL_{CUDA,HIP,ROCR,SYCL,NVML,METAL,PPL,VAAPI}_{ENABLED,STRATEGY,DEBUG}` | varies | per-vendor interop | `getenv()` | Per-API-family control |

> [!note] The layer toggle is the loader's, not MVGAL's
> `MVGAL_VULKAN_ENABLE` and `MVGAL_VULKAN_DISABLE` never appear in a `getenv()` call in MVGAL's own code. They are honoured by the **Vulkan loader**, which reads the `enable_environment` and `disable_environment` blocks of the layer manifest (`manifest.json.in:13-18`). `execution.c:858,879` writes them into the child environment; the loader is what acts on them.

> [!warning] Removed in this revision
> The previous version of this page listed `MVGAL_GPU_MASK` and `MVGAL_LOG_PATH`. **Neither is read anywhere.** A `getenv()` search returns zero hits for both. `MVGAL_GPU_MASK` is *exported* by `steam/mvgal_steam_compat.sh` and appears in `steam/README.md`, but nothing consumes it. The GPU list is carried by `MVGAL_GPUS`, which `execution.c` emits but — as noted above — also nothing reads yet. `ENABLE_MVGAL` — previously listed as read by `compat/steam/mvgal_proton.cpp:89` — is also removed: that file lives in `compat/steam/`, which is **not built** (see §1), so the variable has no consumer in the installed tree. Use `MVGAL_VULKAN_ENABLE=1` to activate the layer.

---

## 3. Vulkan Layer Integration

### 3.1 Layer Discovery

MVGAL ships a global implicit layer. The manifest is generated from `src/userspace/intercept/vulkan/manifest.json.in` and installed to `/usr/share/vulkan/implicit_layer.d/VK_LAYER_MVGAL.json`:

```json
{
    "file_format_version": "1.0.0",
    "layer": {
        "name": "VK_LAYER_MVGAL",
        "type": "GLOBAL",
        "library_path": "libVK_LAYER_MVGAL.so",
        "api_version": "1.4.0",
        "implementation_version": 2,
        "description": "MVGAL Vulkan interception layer for multi-vendor GPU aggregation",
        "functions": {
            "vkNegotiateLoaderLayerInterfaceVersion": "..."
        },
        "enable_environment": { "MVGAL_VULKAN_ENABLE": 1 },
        "disable_environment": { "MVGAL_VULKAN_DISABLE": 1 }
    }
}
```

The layer declares `"type": "GLOBAL"` and is nonetheless installed into `implicit_layer.d/`. That is deliberate — `packaging/rpm/mvgal.spec:787-798` explains that the layer only intercepts and never stands in for a `VkPhysicalDevice`, so it does not need to be explicitly requested.

> [!info] The layer is not the ICD
> The Vulkan **ICD** is a separate artifact, installed at `/usr/share/vulkan/mvgal/mvgal_icd.json` and **opt-in**. See *Enable the Vulkan ICD (opt-in)* in [INSTALL.md](INSTALL.md).

### 3.2 Intercepted Functions

The layer defines 39 entry points.

**Instance level**
`vkCreateInstance`, `vkDestroyInstance`, `vkGetInstanceProcAddr`,
`vkEnumerateInstanceExtensionProperties`, `vkEnumerateInstanceLayerProperties`,
`vkEnumerateInstanceVersion`, `vkNegotiateLoaderLayerInterfaceVersion`

**Device level**
`vkCreateDevice`, `vkDestroyDevice`, `vkGetDeviceProcAddr`,
`vkCreateCommandPool`, `vkDestroyCommandPool`,
`vkAllocateCommandBuffers`, `vkFreeCommandBuffers`,
`vkCreateFence`, `vkDestroyFence`,
`vkGetDeviceQueue`,
`vkCreateSemaphore`, `vkDestroySemaphore`,
`vkCreateShaderModule`, `vkDestroyShaderModule`

**Queue level**
`vkQueueSubmit`, `vkQueuePresentKHR` *(added in v0.7.50 — see [§4](#4-frame-pacer))*

**Memory level**
`vkAllocateMemory`, `vkFreeMemory`, `vkMapMemory`, `vkUnmapMemory`,
`vkBindBufferMemory`, `vkBindImageMemory`

**Physical device level**
`vkEnumeratePhysicalDevices`, `vkEnumeratePhysicalDeviceGroups`,
`vkEnumeratePhysicalDeviceGroupsKHX`,
`vkGetPhysicalDeviceProperties`, `vkGetPhysicalDeviceFeatures`,
`vkGetPhysicalDeviceFormatProperties`, `vkGetPhysicalDeviceImageFormatProperties`,
`vkGetPhysicalDeviceMemoryProperties`, `vkGetPhysicalDeviceQueueFamilyProperties`

**Extension / layer enumeration**
`vkEnumerateDeviceExtensionProperties`, `vkEnumerateDeviceLayerProperties`

> [!important] `vkQueueSubmit` and — since v0.7.50 — `vkQueuePresentKHR` are intercepted.
> `vkQueuePresentKHR` was added in v0.7.50: the layer counts every present and, when `MVGAL_FRAME_PACING=1`, holds it on a refresh-aligned slot via `mvgal_fp_acquire_slot()` before forwarding to the driver. `vkAcquireNextImageKHR` and `vkWaitForFences` remain unintercepted, and `vkQueueSubmit2`/`vkQueueSubmit2KHR` are served only on Vulkan ≥ 1.3 header builds. `vkQueueWaitIdle` exists only in the *ICD* (`src/userspace/vulkan_icd/icd_entry.c`), which is a different component.

### 3.3 What the Layer Does at Submit

`vkQueueSubmit` is the layer's real scheduling hook. The previous version of this page showed an implementation calling `mvgal_layer_get_context()`, `mvgal_scheduler_select_gpu()` and `mvgal_ipc_send_submit()` — **none of those symbols exist**. The real handler selects a GPU from the active strategy, records telemetry, and forwards to the next layer in the chain via the loader's dispatch table.

There is no `ctx->next_vkQueueSubmit` member: the layer resolves the next hop through the standard `loaderGetNextLayerProcAddr` mechanism.

---

## 4. Frame Pacer

### 4.1 Purpose

Multi-GPU AFR can cause microstutter if frames are delivered at uneven intervals. The frame pacer holds completed frames and releases them at consistent intervals.

> [!info] Since v0.7.50 the pacer is on the presentation path — in the Vulkan layer
> `src/userspace/intercept/vulkan/vk_layer.c` intercepts `vkQueuePresentKHR`: it
> counts every present (`mvgal_vk_layer_present_count()`) and, when
> `MVGAL_FRAME_PACING=1`, calls `mvgal_fp_acquire_slot()` on a lazily created
> layer-local pacer before forwarding to the driver's real
> `vkQueuePresentKHR` (`mvgal_vk_layer_paced_present_count()` counts paced
> presents). The refresh rate is `MVGAL_REFRESH_HZ` if set and valid, else the
> connected DRM output's mode read through libdrm (`drmModeGetResources` /
> `drmModeGetConnector`), else 60 Hz. Pacing is therefore real for Vulkan
> titles running through the layer — including under Proton, where the layer
> is loaded inside the winevulkan process. It is still a **software**
> interval: the slot deadline is `last + 1e9/refresh_hz` and the wait is a
> clock wait, not a `drmWaitForVBlank` or page-flip fence.
>
> The daemon still creates its own pacer at startup
> (`runtime/daemon/daemon.cpp`, `mvgal_fp_create(60)`) with a metrics
> callback, but the asynchronous queue API `mvgal_fp_submit_frame()` still
> has no production caller — the daemon-side pacer remains statistics-only.
> Since v0.7.50 `steam/mvgal_frame_pacer.c` is a static library
> (`mvgal_frame_pacer`) shared by the daemon and the layer, so both use one
> implementation of the slot logic.

### 4.2 Architecture

```mermaid
flowchart TD
    Present["vkQueuePresentKHR (layer)"] --> COUNT["present_count++"]
    COUNT --> EN{"MVGAL_FRAME_PACING=1?"}
    EN -->|"no"| FWD["forward to driver present"]
    EN -->|"yes"| SLOT["mvgal_fp_acquire_slot(pacer)<br/>blocks until next refresh-aligned deadline;<br/>never delays a late frame"]
    SLOT --> PACED["paced_present_count++"]
    PACED --> FWD
    subgraph Pacer["mvgal_frame_pacer (shared static lib)"]
        S1["synchronous slot API: acquire_slot"]
        S2["asynchronous queue API: submit_frame<br/>(defined; no production caller)"]
    end
```

> [!note] "vsync" here is a software interval, not a hardware signal
> The target presentation time is computed as `last_present_ns + frame_interval_ns`, where `frame_interval_ns = 1000000000ULL / refresh_hz`. There is **no `drmWaitForVBlank()` call, no DRM page-flip wait, and no presentation semaphore** in the wait itself — the refresh *rate* is detected from DRM, the pacing is a monotonic-clock deadline.

### 4.3 Configuration

Pacing is off by default and enabled per launch:

```bash
MVGAL_FRAME_PACING=1 MVGAL_VULKAN_ENABLE=1 %command%
```

`mvgal-steam-setup --frame-pacing` writes `MVGAL_FRAME_PACING=1` into a game's
launch options — and since v0.7.50 that variable has a real consumer (the
layer's `vkQueuePresentKHR` hook). `MVGAL_REFRESH_HZ` overrides the detected
refresh rate; without it the layer reads the connected DRM output's mode and
falls back to 60 Hz.

> [!note] The daemon's pacer is still created at a hardcoded 60 Hz
> `runtime/daemon/daemon.cpp` calls `mvgal_fp_create(60)` for its own
> statistics-only instance; the *layer* detects the real refresh rate. The
> only frame-pacing debug variable is `MVGAL_FRAME_PACING_DEBUG`, read by
> `steam/mvgal_frame_pacer.c`.

### 4.4 Frame Pacer API

This block is correct as published and matches `steam/mvgal_frame_pacer.h` (SPDX MIT) exactly:

```c
/* Initialize frame pacer (0 selects MVGAL_FP_DEFAULT_HZ) */
mvgal_frame_pacer_t *pacer = mvgal_fp_create(144);  /* 144 Hz */

/* Submit a completed frame */
mvgal_fp_submit_frame(pacer, frame_id, gpu_index);

/* Get statistics */
uint64_t frames_paced, frames_dropped;
double avg_jitter_us;
mvgal_fp_get_stats(pacer, &frames_paced, &frames_dropped, &avg_jitter_us);
```

The full surface also includes `mvgal_fp_destroy()`, `mvgal_fp_set_refresh_hz()`, `mvgal_fp_set_stats_callback()`, and — added in v0.7.50 for the present-path hook — the synchronous slot API `mvgal_fp_acquire_slot()` (blocks until the next refresh-aligned slot, never delays a late frame), `mvgal_fp_set_enabled()`, `mvgal_fp_is_enabled()`, `mvgal_fp_get_refresh_hz()` and `mvgal_fp_get_frame_interval_ns()`. `mvgal_fp_submit_frame()` remains the asynchronous queue API; it is unit-tested (`test_frame_pacer`, 43 assertions) but has no production caller — the layer uses the synchronous path. `test_vulkan_present_pacing` drives a real headless swapchain through the layer, including a control run that switches pacing off at run time.

---

## 5. Alternate Frame Rendering (AFR)

### 5.1 How AFR Works with MVGAL

```
Frame 0: GPU 0 renders
Frame 1: GPU 1 renders
Frame 2: GPU 0 renders
Frame 3: GPU 1 renders
...
```

`afr` is strategy value `1` in `mvgal_distribution_strategy_t` (`include/mvgal/mvgal_types.h:70`).

### 5.2 Frame Synchronization

> [!warning] There is no MVGAL AFR coordinator in this tree
> The previous version of this section showed a `struct afr_sync` and an `afr_submit_frame()` function. **Neither exists.** `steam/README.md` lists a file `steam/mvgal_afr.c`; that file is not present. The 38 intercepted Vulkan entry points include `vkQueueSubmit` but no present-path or per-frame-acquire hook, so the layer has no place to sequence alternating frames today.

What the layer *can* do at `vkQueueSubmit` is choose which GPU receives the work, according to the active strategy. That is the whole of the implemented AFR behaviour.

### 5.3 Strategy Names

`afr` is one of **three different strategy vocabularies** in this project, and they do not agree:

| Source | Count | Values |
|--------|-------|--------|
| `include/mvgal/mvgal_types.h:69-84` (C enum) | 13 | `round_robin`, `afr`, `sfr`, `auto`, `compute_offload`, `hybrid`, `single_gpu`, `task`, `ai_driven`, `rld`, `rep`, `ppl`, `custom` |
| `config/mvgal.conf` comment (`[core] default_strategy`) | 9 | a subset of the above |
| `config/mvgal-pkexec-helper.sh:571` | 11 | `single`, `single_gpu`, `hybrid`, `task`, `afr`, `sfr`, `compute`, `compute_offload`, `round_robin`, `auto`, `custom` |

> [!caution] The C enum's `single_gpu` is not accepted by the privileged helper's `single` alias set, and the helper additionally accepts `compute`, which the C enum calls `compute_offload`. Use the **C enum names** in configuration; use the helper only for the operations it implements.

### 5.4 AFR Configuration

`[afr]` in `config/mvgal.conf` has exactly two keys:

```ini
# /etc/mvgal/mvgal.conf
[afr]
enable_sync = true
sync_timeout_ms = 16
```

> [!warning] `max_latency` does not exist
> The previous version of this page listed `max_latency = 3`. A tree-wide search finds zero occurrences. It was removed. The `max_latency_ms` key that appears in `steam/steam_profiles/baldurs_gate3.conf` is read by the daemon-side profile loader, not by `config/mvgal.conf` — see [§8.2](#82-per-game-profiles).

---

## 6. NTSYNC

### 6.1 What NTSYNC Is

NTSYNC is a Wine synchronization mechanism that maps Windows NT kernel objects — events, semaphores, mutexes, timers, fences — onto Linux primitives. Games built for Windows assume it exists, and produce wrong behaviour or refuse to start without it.

### 6.2 MVGAL's NTSYNC Implementation

This is real and it is kernel-side, not the pseudo-code the previous version of this page showed.

**Kernel module** `kernel/mvgal_ntsync.c` registers a character device at **`/dev/mvgal_ntsync`**. It defines 15 ioctls under magic `'N'`:

| Range | Ioctls |
|-------|--------|
| Object lifecycle | `CREATE_EVENT` (1), `OPEN_EVENT` (2), `CREATE_SEMAPHORE` (5), `CREATE_MUTEX` (8), `CREATE_TIMER` (11), `CREATE_FENCE` (13) |
| Waiting | `WAIT_EVENT` (3), `WAIT_SEMAPHORE` (6), `ACQUIRE_MUTEX` (9), `WAIT_FENCE` (14) |
| Signalling | `SIGNAL_EVENT` (4), `RELEASE_SEMAPHORE` (7), `RELEASE_MUTEX` (10), `SET_TIMER` (12), `SIGNAL_FENCE` (15) |
| Multi-wait | `WAIT_MULTI` (16) — backs `ntsync_wait_multi()` |

> [!note] The ring buffer is 8 frames deep
> `MVGAL_FP_MAX_FRAMES` is `8` and `MVGAL_FP_DEFAULT_HZ` is `60` (`steam/mvgal_frame_pacer.c:30-31`). Both are private to the `.c` file, not exported in the header. A submit into a full ring increments `frames_dropped` and returns `-1`.

> [!note] A separate ioctl namespace
> These `'N'`-magic ioctls are distinct from the `'M'`-magic `MVGAL_IOC_*` set on `/dev/mvgal0`. `MVGAL_IOC_NTSYNC_QUERY` (`_IOR('M', 0x20, struct mvgal_uapi_ntsync_info)`) is the capability query that reports whether the NTSYNC module initialised; the object operations live on the dedicated `/dev/mvgal_ntsync` node.

**Userspace library** `compat/ntsync/ntsync.c` (419 lines, MIT) wraps the ioctls. It is compiled into `libmvgal` by `src/userspace/CMakeLists.txt:104` and into the unit-test target by `src/tests/tests/unit/CMakeLists.txt:267`.

```c
/* compat/ntsync/ntsync.h */
int ntsync_init(void);                                    /* opens /dev/mvgal_ntsync */
void ntsync_fini(void);

int ntsync_create_event(int *handle, int initial_state, int auto_reset);
int ntsync_create_semaphore(int *handle, int initial_count, int max_count);
int ntsync_create_mutex(int *handle);
int ntsync_create_timer(int *handle);
int ntsync_set_timer(int handle, uint64_t due_time_ns, uint64_t period_ns);
int ntsync_create_fence(int *handle, uint32_t gpu_index);

int ntsync_wait(int handle, uint64_t timeout_ns);         /* 0 = wait forever */
int ntsync_wait_multi(const int *handles, int count, int wait_all,
                      uint64_t timeout_ns, int *index);   /* max 64 handles */

int ntsync_signal(int handle);
int ntsync_release_semaphore(int handle, int count);
int ntsync_release_mutex(int handle);
int ntsync_close(int handle);
```

`ntsync_wait_multi()` is the `WaitForMultipleObjects`-equivalent Wine expects. `ntsync_set_timer()` takes an absolute `CLOCK_MONOTONIC` due time and an optional period (`0` = one-shot).

> [!warning] The previous kernel structs were fabricated
> The old `struct mvgal_event` / `struct mvgal_semaphore` / `struct mvgal_mutex` blocks, with `wait_queue_head_t` members and a `struct task_struct *owner`, **are not MVGAL's types.** They are illustrations of the Windows concepts. The real kernel objects are `struct mvgal_ntsync_object` and friends in `kernel/mvgal_ntsync.c`. (`struct mvgal_semaphore` does exist, but in `src/userspace/memory/memory_internal.h:72` — it is a userspace interop object, unrelated to NTSYNC.)

### 6.3 Integration Points

1. **Wine / Proton** — Wine's own NTSYNC lives in `dlls/ntsync/`. That is upstream Wine's code, not MVGAL's. `steam/compatibilitytool.vdf` sets `WINE_NTSYNC=1` to enable it.
2. **MVGAL kernel module** — `mvgal_ntsync.ko` provides the `/dev/mvgal_ntsync` object model above, loaded as part of the standard module set (see [SECURE_BOOT.md](SECURE_BOOT.md)).
3. **MVGAL userspace** — `libmvgal`'s NTSYNC library wraps it for MVGAL's own synchronisation.

> [!note] The udev rule
> `config/99-mvgal.rules` sets `MODE="0660", GROUP="mvgal"` on the `mvgal_ntsync` misc node so unprivileged Proton/Wine processes in the `mvgal` group can reach it. Since v0.7.31 the `mvgal` group and mode `0660` match the udev rules for `/dev/mvgal0`; the privileged helper no longer tightens these nodes further. Previously this node was `MODE="0666", GROUP="video"` (v0.7.30 and earlier).

---

## 7. WoW64 Support

### 7.1 WoW64 (Windows-on-Windows 64-bit)

WoW64 allows 32-bit Windows applications to run on a 64-bit host. Under Proton this requires care with pointer widths when GPU API calls cross from 32-bit game code into 64-bit native layers.

### 7.2 What Actually Exists

Two separate things carry the WoW64 name in this tree, and only one is built.

**Built:** `src/userspace/win32/wow64_thunk.c`, compiled by `src/userspace/win32/CMakeLists.txt`.

**Not built:** `compat/wow64/wow64_thunk.c` and its header `compat/wow64/wow64.h`. `compat/` has no `CMakeLists.txt`, so the top-level `add_subdirectory(compat)` at `CMakeLists.txt:393-395` is skipped. The `compat/wow64/` API is nonetheless well-specified:

```c
/* compat/wow64/wow64.h — dormant, not compiled */
void  *wow64_alloc_shared_memory(size_t size);
void   wow64_free_shared_memory(void *ptr, size_t size);
void  *wow64_thunk_pointer(uint32_t ptr32);
uint32_t wow64_unthunk_pointer(const void *ptr);
int    wow64_init(int is_32bit);
void   wow64_fini(void);
uint64_t wow64_call_32bit(uint32_t func32, uint64_t *args, int arg_count);
int    wow64_register_thunk(uint32_t func32, const char *name);
```

`include/mvgal/mvgal_wow64.h` is a public **thunk** header defining the context classification:

```c
/* include/mvgal/mvgal_wow64.h */
MVGAL_WOW64_CONTEXT_UNKNOWN
MVGAL_WOW64_CONTEXT_GAMING
MVGAL_WOW64_CONTEXT_RENDERING
```

> [!warning] The previous code sample was broken
> The old `is_wow64_process(pid_t pid)` example declared `struct task_struct *task;` and then passed it to `is_32bit_task()` without ever assigning it. It was illustrative pseudo-code presented as source. No process-detection function like it exists in the tree.

### 7.3 WoW64 Configuration

> [!danger] These variables are not read
> `MVGAL_WOW64` and `MVGAL_WOW64_DEBUG` are exported by `steam/mvgal_steam_compat.sh` and appear in `steam/README.md`. A `getenv()` search finds **zero readers** for either. There is no supported way to toggle WoW64 handling from the environment; it is compiled in.

---

## 8. Configuration

### 8.1 Steam Launch Option Writer

`mvgal-steam-setup` **is** installed, at `/usr/bin/mvgal-steam-setup` (`packaging/rpm/mvgal.spec:739`).

```bash
mvgal-steam-setup --list                 # or -l: show detected Steam games
mvgal-steam-setup --check                # or -c: verify library discovery
mvgal-steam-setup --add 1091500          # or -a <name|appid>: configure one game
mvgal-steam-setup --add cyberpunk 2077 --strategy afr --frame-pacing
mvgal-steam-setup --add 1091500 --strategy hybrid --gpu-mask 0x3
mvgal-steam-setup --add --all            # configure every detected game
mvgal-steam-setup --auto                 # same as --add --all
mvgal-steam-setup --remove <name|appid>  # or -r
mvgal-steam-setup --help                 # or -h
```

Sub-commands are `--list/-l`, `--add/-a`, `--remove/-r`, `--check/-c`, `--auto`, `--help/-h` (`tools/mvgal-steam-setup.c:553-576`). `--add` takes a mandatory game name or App ID — there is no interactive prompt, and with no argument it errors rather than asking. The optional modifiers are `--strategy <name>`, `--frame-pacing`, `--gpu-mask <mask>` and `--all` (`mvgal-steam-setup.c:540-549`).

It scans Steam's `appmanifest_*.acf` files, and writes a `LaunchOptions` line into Steam's `appinfo.vdf` in the form `"<options> %command%"`.

It ships a built-in profile table. Each entry pairs a game name with a strategy and a note:

| Game | Strategy | Notes |
|------|----------|-------|
| cyberpunk 2077 | `afr` | Ray tracing may not scale; disable for best perf — adds `MVGAL_FRAME_PACING=1` |
| quake | `afr` | Vulkan renderer |
| cs2 | `afr` | Native Vulkan; AFR tested — adds `MVGAL_FRAME_PACING=1` |
| elden ring | `single` | Frame pacing sensitive; single GPU recommended — adds `MVGAL_FRAME_PACING=1` |
| dota 2 | `sfr` | SFR recommended for UI-heavy scenes |
| witcher 3 | `hybrid` | Hybrid works well |

> [!note] `MVGAL_FRAME_PACING=1` now has an effect (v0.7.50)
> The layer's `vkQueuePresentKHR` hook reads it — see [§4.3](#43-configuration).

> [!caution] It does not create a `compat_tools.d` manifest
> The previous version of this page said the tool creates `~/.local/share/Steam/steamapps/common/Proton - MVGAL/` and `~/.local/share/Steam/steamapps/compat_tools.d/mvgal.json`. **It does not.** It edits `appinfo.vdf` launch options only. A search for `compat_tools` and `VersionString` in the C sources returns nothing.

### 8.2 Per-Game Profiles

The daemon loads per-game profiles from **`/etc/mvgal/steam_profiles/`** (`runtime/daemon/steam_profile_loader.cpp:26`). The RPM creates this directory at install time (`mvgal.spec:411`) and it survives as `%dir %attr(755,root,root)` (`mvgal.spec:806`).

Each file is named after the Steam App ID and parsed as INI. Three examples ship in `steam/steam_profiles/`:

```ini
# /etc/mvgal/steam_profiles/1086940.conf
[application]
name = Baldur's Gate 3
app_id = 1086940
vendor = Larian Studios

[strategy]
primary = afr
fallback = sfr
enable_hybrid = true

[frame_pacing]
enabled = true
max_latency_ms = 16
vsync_aligned = true

[power]
profile = gaming
idle_timeout_ms = 5000
throttle_temp = 78

[gpu_selection]
primary_gpu_mask = 0x3
cross_vendor = true
```

The loader reads `app_id` from `[application]` and matches it as the executable name (`steam_profile_loader.cpp:148, 283-284`).

The other two shipped profiles are `cyberpunk2077.conf` and `halflife_alyx.conf`.

### 8.3 Compatibility Tool Manifest

> [!warning] The published JSON manifest does not exist
> The previous version of this page showed a `compat_tools.d` JSON file with `"Name"`, `"Version": "0.7.3"`, `"VersionString": "Proton 9.0 with MVGAL 0.7.3"`, `"Architectures"` and `"Priority"`. **No such file is in the tree, and MVGAL ships no Steam *runtime* manifest.** Steam's custom-runtime `compat_tools.d` format is a different thing from Steam's `compatibilitytools.d` format; MVGAL uses the latter, and its content is the KeyValues shown in [§2.2](#22-steam-compatibility-tool) — currently stamped `0.2.2`.

---

## 9. Troubleshooting

### 9.1 Common Issues

**Issue: Game shows a black screen**

```bash
# Fall back to a single GPU
MVGAL_STRATEGY=single %command%

# Or disable the layer entirely for this launch
MVGAL_VULKAN_DISABLE=1 %command%
```

**Issue: Layer not loaded**

```bash
# Is the manifest installed?
ls -l /usr/share/vulkan/implicit_layer.d/VK_LAYER_MVGAL.json

# Is the library there?
ls -l /usr/lib*/libVK_LAYER_MVGAL.so    # /usr/lib on Fedora, /usr/lib64 on RHEL

# Ask the loader directly — the canonical way to see implicit layers
VK_LOADER_DEBUG=layer,vulkaninfo 2>&1 | grep -i mvgal

# Turn on layer tracing
MVGAL_VULKAN_DEBUG=1 %command%
```

> [!tip] `vulkaninfo` will not list it
> The manifest declares `"type": "GLOBAL"`, so the layer is not enumerated as a *selectable* layer. Use `VK_LOADER_DEBUG=layer` to confirm the loader found and loaded it, rather than grepping `vulkaninfo`'s layer list.

**Issue: Anti-cheat**

```bash
# Fall back to a single GPU and disable the layer
MVGAL_STRATEGY=single MVGAL_VULKAN_DISABLE=1 %command%
```

### 9.2 Debug Commands

```bash
# Layer debug logging
export MVGAL_VULKAN_DEBUG=1

# Frame pacing for Vulkan presents (real since v0.7.50)
export MVGAL_FRAME_PACING=1
export MVGAL_REFRESH_HZ=144   # optional override; else DRM mode, else 60

# Frame-pacer trace
export MVGAL_FRAME_PACING_DEBUG=1

# View current state
mvgal-status              # or --watch / --once / --interval / --version / --help
mvgal-status --watch --interval 2

# Machine-readable GPU state
mvgal-info --json
mvgal-info --count
mvgal-info --vulkan-groups

# Steam integration status
mvgal-compat
mvgal-steam-setup --check
```

> [!warning] `mvgal-status --verbose` does not exist
> `tools/mvgal-status.c` accepts `--watch/-w`, `--once/-1`, `--interval/-i`, `--version/-V` and `--help/-h`. There is no `--verbose`. `mvgal-status` and `mvgal status` share the same three-tier exit code: `0` = healthy, `1` = degraded (module absent), `2` = daemon down. Similarly, `MVGAL_LOG_PATH` is not a real variable and no log file can be redirected with it.

### 9.3 Log Analysis

```bash
# Daemon log — the unit installs as mvgal-daemon.service
journalctl -u mvgal-daemon.service -f

# The unit declares Alias=mvgald.service and Alias=mvgal.service, but those
# only resolve once the unit has been enabled.
systemctl enable mvgal-daemon.service
journalctl -u mvgald.service -f

# The RPM creates /var/log/mvgal at install time (mvgal.spec:475)
ls -la /var/log/mvgal/

# Module load failures, including the Secure Boot hint
journalctl -u mvgal-daemon.service | grep -i "not loaded\|userspace-only"
```

> [!note] `/var/log/mvgal/` is created but not written to by the pacer
> The directory is created by `%install` and shipped as an empty owned directory. Nothing in the current tree writes frame-timing or GPU-assignment logs there, so `grep -i "jitter\|drop" /var/log/mvgal/mvgald.log` will find nothing. Use `journalctl` and the layer's own debug output instead.

---

## 10. Known Limitations

1. **Frame pacing is real but software-only and Vulkan-only.** Since v0.7.50 the layer paces `vkQueuePresentKHR` on a refresh-aligned monotonic-clock interval when `MVGAL_FRAME_PACING=1` — no hardware vblank wait, no DRM page-flip fence. OpenGL and other APIs have no present hook, and the daemon-side pacer's asynchronous `mvgal_fp_submit_frame()` queue still has no production caller.
2. **AFR has no coordinator.** The layer picks a GPU for `vkQueueSubmit` and can now delay presents, but nothing sequences alternating frames per se; there is no per-frame acquire/swapchain-ownership arbitration.
3. **"Vsync" is a software interval.** The pacer computes a target time from `1e9 / refresh_hz` (rate detected from the DRM connector mode or `MVGAL_REFRESH_HZ`) and waits on the monotonic clock. It does not wait on a real display signal.
4. **Five launch variables are emitted but never read.** `MVGAL_ENABLED`, `MVGAL_GPUS`, `MVGAL_LOW_LATENCY`, `MVGAL_STEAM_MODE`, `MVGAL_PROTON_MODE` — set by `execution.c`, consumed by nothing. `ENABLE_MVGAL` (the old manual-launch toggle) is also no longer read — see [§2.1](#21-steam-launch-options) and [§2.3](#23-environment-variables). The layer is activated with `MVGAL_VULKAN_ENABLE=1`, which the Vulkan loader honours directly.
5. **`compat/steam/` and `compat/wow64/` are not built.** The Proton plugin and the WoW64 thunk layer are dormant.
6. **The Steam compatibility tool is not packaged.** No build installs `steam/toolmanifest.vdf` or `compatibilitytool.vdf`, and both still name version `0.2.2`.
7. **Kernel-side VRAM allocation and compute-submission return `-EOPNOTSUPP`.** AF- and compute-strategy wins therefore cannot be backed by device memory today — see [MEMORY.md](MEMORY.md).
8. **Anti-cheat is not officially supported.** EasyAntiCheat and BattlEye have their own layer and overlay policies, and some titles refuse to run with an unexpected global Vulkan layer. MVGAL provides no bypass; `MVGAL_VULKAN_DISABLE=1` plus a single-GPU strategy is the only supported fallback.

---

## 11. Performance Tips

1. **Verify before you tune.** `mvgal-info --json` shows what is actually detected; `mvgal-status --watch` shows live state.
2. **Check PCIe topology.** The userspace copy path chooser picks `COPY_P2P` for same-vendor devices under one PCIe root complex, `COPY_DMA_BUF` for cross-vendor under one root, and `COPY_CPU` across roots (`src/userspace/memory/memory.c:963-996`).
3. **Watch temperatures.** The daemon exposes a `TemperatureWarning` D-Bus signal and a `PowerLimitReached` signal.
4. **Use the daemon's profile loader, not launch options**, for per-game settings — it is the path with a real consumer.

---

## 12. Future Improvements

1. ~~**Wire up the frame pacer**~~ — done in v0.7.50 for the Vulkan present path (`vkQueuePresentKHR` + `MVGAL_FRAME_PACING=1`); remaining work is a hardware vblank/page-flip wait in place of the monotonic-clock interval, pacing for non-Vulkan APIs, and a caller for the asynchronous `mvgal_fp_submit_frame()` queue.
2. **Build the remaining `compat/` components.** `compat/CMakeLists.txt` exists since v0.7.49 but only adds `wow64` and `windows`; extending it to `steam/` would activate the Proton plugin, and `ntsync/`, `ldpreload/`, `vulkan_layer/`, `dxvk_bridge/` and `vkd3d_bridge/` are still unbuilt (the DXVK/VKD3D bridges now fail honestly on `dlopen` failure when built).
3. **Package the compatibility tool.** Install `steam/` into `compatibilitytools.d` and bump the VDF version stamp from 0.2.2.
4. **Reconcile the strategy vocabularies.** Three lists of 13 / 11 / 9 names should become one.
5. **Implement the AFR coordinator.** A present-path or per-frame-acquire hook is needed before alternating frame rendering is real.
6. **Game-specific profiles already exist** as `steam_profiles/`; widening the shipped set is a matter of adding INI files.
7. **AI-based scheduling.** `MVGAL_AI_DRIVEN` is strategy value `8` in the enum, and the scheduler is a built-in heuristic — not a learned model. See *the `ai_scheduler` note* in [INSTALL.md](INSTALL.md).

---

## 13. Documentation Corrections in This Revision

Every claim below was in the 0.7.13 edition of this page. Each was checked against the source tree at commit `5511cf4`.

| Previous claim | Reality |
|----------------|---------|
| Layer name `VK_LAYER_MVGAL_aggregation` | `VK_LAYER_MVGAL` (`manifest.json.in`) |
| Layer `"type": "IMPLICIT"` | `"type": "GLOBAL"`, installed to `implicit_layer.d/` deliberately |
| Manifest `apis` array at API `1.3.0` | `api_version` `1.4.0`; no `apis` array |
| Manifest `chain_as_layer_as_is: true` | Not present. `functions.vkNegotiateLoaderLayerInterfaceVersion`, `enable_environment.MVGAL_VULKAN_ENABLE` and `disable_environment.MVGAL_VULKAN_DISABLE` were all missing |
| `vkQueueSubmit2` intercepted | Not intercepted. 38 real entry points; `vkQueueSubmit` only |
| `vkQueueWaitIdle` intercepted by the layer | It exists only in the ICD |
| `vkGetDeviceQueue2` intercepted | Not intercepted |
| `mvgal_layer_get_context()`, `mvgal_scheduler_select_gpu()`, `mvgal_ipc_send_submit()`, `ctx->next_vkQueueSubmit` | **None exist.** Layer uses the standard loader dispatch chain |
| `vkQueuePresentKHR` → `mvgal_frame_pacer_submit(...)` | Was correct that no such hook existed; **v0.7.50 added it** — the layer intercepts `vkQueuePresentKHR` and calls `mvgal_fp_acquire_slot()` when `MVGAL_FRAME_PACING=1` |
| "Wait for next vsync boundary / Signal presentation semaphore" | Software interval plus `nanosleep()`. No hardware vsync, no presentation semaphore |
| `MVGAL_REFRESH_HZ` | Did not exist at that revision; **added in v0.7.50** — explicit refresh-rate override for the layer's present pacing |
| `MVGAL_FRAME_PACING` toggles pacing | Was never read at that revision; **v0.7.50 gave it a consumer** — the layer's `vkQueuePresentKHR` hook |
| `MVGAL_GPU_MASK` | Never read. `steam/mvgal_steam_compat.sh` exports it; nothing consumes it |
| `ENABLE_MVGAL` | Never read by built code. Its only listed consumer was `compat/steam/mvgal_proton.cpp:89`, which lives in `compat/steam/` — a directory with no `CMakeLists.txt`, so the Proton plugin is never compiled. The layer is enabled instead with `MVGAL_VULKAN_ENABLE=1` via the manifest's `enable_environment` block, which the Vulkan loader honours. |
| `MVGAL_LOG_PATH` | Does not exist |
| `MVGAL_WOW64`, `MVGAL_WOW64_DEBUG` | Never read. `compat/wow64/` is not compiled |
| `struct afr_sync`, `afr_submit_frame()` | Do not exist. No AFR coordinator in the tree |
| `[afr] max_latency = 3` | Does not exist. `[afr]` has `enable_sync` and `sync_timeout_ms` only |
| Kernel `struct mvgal_event` / `mvgal_semaphore` / `mvgal_mutex` for NTSYNC | Not MVGAL's types. Real objects are `struct mvgal_ntsync_object` in `kernel/mvgal_ntsync.c` on `/dev/mvgal_ntsync` |
| "MVGAL Kernel: NTSYNC syscall translation layer" | Replaced with the real 15-ioctl device and its userspace wrapper |
| `is_wow64_process()` with an unassigned `task_struct *` | Broken pseudo-code. No such function exists |
| `mvgal-steam-setup` creates `compat_tools.d/mvgal.json` | It edits Steam `appinfo.vdf` `LaunchOptions` only |
| `compat_tools.d` JSON manifest, version `0.7.3` | No such file. MVGAL ships KeyValues, stamped `0.2.2` |
| `mvgal-status --verbose` | Does not exist. Use `--watch` / `--once` / `--interval` |
| `/var/log/mvgal/mvgald.log` | Directory is created at install time but nothing writes to it |
| "EAC and BattlEye **block** Vulkan layers" | Overstated. Softened to a supported-fallback statement |
| `VK_KHX_multivendor` as a planned extension | Never part of this project |
| Table of Contents listing 9 sections | The document has 12 |
| "Afr is one of 4 strategies" | One of 13 in the C enum; three disagreeing vocabularies exist |

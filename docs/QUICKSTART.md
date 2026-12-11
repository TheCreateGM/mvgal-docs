---
tags: [mvgal, quickstart, guide]
aliases: [Quick Start, Quickstart]
mvgal_version: "0.7.53"
mvgal_verified: 2026-12-12
mvgal_role: guide
mvgal_order: 1
---

# MVGAL Quick Start

> Source metadata is **0.7.53**; the source changelog documents releases through **0.7.53**. GPU discovery and API availability do not imply cross-vendor workload execution. Unsupported kernel submission and VRAM allocation paths return `-EOPNOTSUPP`.

## 1. Inspect the package or build

The documentation workspace contains **0.7.53** package artifacts in RPM, DEB, AppImage, tarball and Flatpak formats. Inspect package metadata and signatures before installation; see [`package/README.md`](../package/README.md) for the current inventory. Package availability through remote repositories varies. For source builds, follow the [Build Guide](BUILD.md). Since v0.7.49, `mvgal-microbench` (built by the source tree's ctest suite) measures real cross-GPU transfer bandwidth, latency and fence round-trip — first measured numbers are in the source's `docs/BENCHMARKS.md`.

> [!note]
> On RPM distributions, check the module package metadata and kernel version before choosing prebuilt modules or DKMS. Secure Boot and kernel-header requirements are covered in [Secure Boot](SECURE_BOOT.md).

## 2. Inspect GPUs

```bash
lspci -nn | grep -Ei 'VGA|3D|Display'
ls /sys/class/drm/
```

If MVGAL is installed, enumerate devices:

```bash
mvgal-info
mvgal-enum --help
```

GPU discovery reports devices and telemetry available from the installed drivers. It does not mean MVGAL owns those GPUs or can submit workloads to them.

## 3. Check installed commands

Use command help from the installed version rather than relying on examples from older docs:

```bash
mvgal --help
mvgal-info --help
mvgal-status --help
mvgal-config --help
mvgal-steam-setup --help
```

Since v0.7.46 `mvgal --help` also lists the diagnostic commands `doctor [--json]`, `verify` (end-to-end self-check) and `test` (hardware validation battery), plus the power commands `set-power-curve`, `set-power-limit`, `psu-config` and `psu-headroom`. Since v0.7.47 `mvgal-caps` reports which PCI device is reachable through Vulkan, OpenCL, CUDA and VA-API — with provenance — and `mvgal-run` submits user-supplied kernels pooled across GPUs (`--verify` compares against a single-GPU reference). Since v0.7.48 `mvgal` adds `power-status`, `set-fan-control`, `set-fan-speed`, `set-fan-curve`, `set-fan-profile`, `fan-status`, `set-voltage-offset`, `voltage-status`, `park`, `unpark`, `park-status` and `set-pci-runtime-pm` (all reporting honest hardware outcomes — see [Power Management](POWER_MANAGEMENT.md)), `mvgal-exec --api auto --partition` and `mvgal-run --auto` exercise cross-API dispatch, and the daemon accepts a JSON control protocol (`'MVGJ'`) alongside the native binary protocol for language bindings. Since v0.7.50 `mvgal restore-power-limits` puts driver-default power limits back on every GPU, `mvgal-exec --op stencil --iterations N --coeff A,B,C --boundary zero|clamp|wrap` runs the cross-GPU stencil contract with halo exchange, and the Vulkan layer paces `vkQueuePresentKHR` when `MVGAL_FRAME_PACING=1`. Since v0.7.51 `mvgalc` compiles `.mvg*` sources/IR/virtual-ISA to vendor inputs and `mvgal-media` lists/plans VA-API media placement; since v0.7.52 `mvgalc run` executes host-side `@host` code and `.mvgt` tests can run `expect = run` assertions; since v0.7.53 `mvgal media-plan --codec C --job dec|enc [--mode split --weights gpu0=3] [--json]` asks the daemon for a media placement (the daemon runs the `mvgal-media` helper for you — see [API](API.md) § Media Placement).

## 4. Start and inspect the daemon

If the package installed the systemd unit:

```bash
pkexec systemctl start mvgald
# or, equivalently:
mvgal start
systemctl status mvgald
journalctl -u mvgald -b --no-pager
```

Since v0.7.31, `mvgal start` checks for `/sys/module/mvgal` after launching the
daemon and prints a degraded-mode warning if the kernel module is absent (e.g.
on a Secure Boot machine where the MOK has not been enrolled).

Then inspect current device status:

```bash
mvgal-info
mvgal-status --once
```

`mvgal-status` uses a three-tier exit code:

| Exit code | Meaning |
|----------|---------|
| `0` | Healthy — daemon running and kernel module loaded |
| `1` | Degraded — daemon running, kernel module not loaded (userspace-only mode) |
| `2` | Down — daemon not running |

A non-zero status from `mvgal-status` is a degraded-mode signal, not proof that the userspace daemon failed. On a Secure Boot machine where the MOK is not yet enrolled, the exit code is `1`, not `0`.

`mvgal-status` defaults to watch mode — it prints a live view and waits for
Ctrl-C. Use `--once` in scripts; since v0.7.33 that path returns the documented
`2` when the daemon is down instead of `0`, matching `mvgal status`. `mvgal
show-stats` behaves the same way: it prints a `Daemon: NOT RUNNING` banner and
exits `2` rather than a table of zeros.

`mvgal --help` closes with an `Also see:` section pointing at the companion
tools (`mvgal-status`, `mvgal-info`, `mvgal-probe`, `mvgal-config` in the
current build), and bash/zsh/fish completions are installed under
`/usr/share/`. The wider tool set — `mvgal-enum`, `mvgal-compat`,
`mvgal-dashboard`, `mvgal-hw-validate`, `mvgal-bench`, `mvgal-workload`,
`mvgal-steam-setup`, `mvgal-doctor`, `mvgal-exec`, `mvgal-caps`,
`mvgal-run`, `mvgalc` and `mvgal-media` — ships as separate binaries; check
`--help` on each.

## 5. Check capability support

Inspect the device capability information exposed by the installed kernel/runtime. In source version 0.7.12, the changelog states that kernel submission, kernel VRAM allocation, DMA-BUF export, and wait-idle are not advertised as supported. Do not interpret a listed strategy, API function, or detected GPU as evidence those operations work.

## Secure Boot

For packages that install signed DKMS modules, follow [Secure Boot](SECURE_BOOT.md). Confirm enrollment with `mokutil --test-key /var/lib/mvgal/keys/mvgal-signing.der` — not by grepping the enrolled list for `MVGAL`, which matches any MVGAL keypair including a stale one (see [SECURE_BOOT.md](SECURE_BOOT.md) § Verifying Enrollment).

## Troubleshooting

See [Troubleshooting](TROUBLESHOOTING.md) for supported diagnostic commands. See [Status](STATUS.md) for implementation boundaries and release provenance.

---
tags: [mvgal, power, reference]
aliases: [Power Management, Power]
mvgal_version: "0.7.50"
mvgal_verified: 2026-11-29
mvgal_role: reference
mvgal_order: 11
---

# MVGAL Power Management

> Source metadata is **0.7.50**; the source changelog documents releases through **0.7.50**. Power operations are vendor- and capability-dependent. Do not assume that a compiled adapter can control clocks, power limits, fans, or idle states. Every control surface added in 0.7.48 reports the outcome the hardware gave — see "Control outcomes" below.

## What the source provides

Power management exists at three layers. As of 0.7.50 the daemon control loops — including fan control, voltage offsets, PCI runtime-PM parking and the PSU power-budget controller — are wired to runtime, CLI, IPC and config; kernel DVFS/thermal periodic work remains armed but not queued:

1. **Kernel module** (`kernel/mvgal_power.c`, `kernel/mvgal_power.h`): per-GPU DVFS policy structures and a frequency-limit control function, thermal state tracking with a continuous throttle calculation, a power budget registry with PSU headroom configuration, and the idle gate. Initialized per GPU from `mvgal_device.c` (dvfs init, thermal init, budget register) and at module load from `mvgal_core.c`; `mvgal_init()` now also initialises the memory manager, scheduler and synchronisation primitives (0.7.48 NULL-dereference fix).
2. **Runtime daemon** (`runtime/daemon/power_manager.cpp`): a four-state idle machine (ACTIVE → SUSTAINED → IDLE → PARK), five-tier thermal classification, fan-curve interpolation and manual fan control, power-curve → clock-ceiling computation, PSU headroom tracking **and** the system-wide PSU power-budget allocator, voltage-offset control, and PCI runtime-PM parking. Runs in the daemon main loop (`daemon.cpp` calls `processEvents()` each iteration).
3. **Userspace power library** (`src/userspace/power/`): `power_manager.c` only — it provides park/unpark, suspend/resume, thermal check, the power monitor thread, the PSU efficiency model, and the `mvgal_power_curve_*`/`mvgal_psu_*` API surface. Until v0.7.49 a second file, `power_curve.c`, duplicated nine of those symbols and wrote sysfs while bypassing the initialized power manager; it was removed, and `mvgal_power_curve_set_profile()` and `mvgal_psu_get_status()` — previously declared but unimplemented — now work (`test_power_api`, 42 assertions).

### Wiring status (read this first)

Honest state of each control path as of 0.7.50:

| Path | Status |
|------|--------|
| Daemon idle/thermal state machines | **Running** — driven by `processEvents()` in the daemon loop |
| Daemon power curve / power limit / PSU APIs | **Running** — `set-power-curve`, `set-power-limit`, `psu-config`, `psu-headroom` persist via the pkexec helper and reload the daemon; `power-status [--json]` (schema `mvgal-power`) and IPC `GET_POWER_STATUS` (53) report the live budget |
| Daemon fan control (curves, manual duty, hand-back) | **Running, per GPU, opt-in** — `enable_fan_control`, `set-fan-control`/`set-fan-speed`/`set-fan-curve`/`set-fan-profile`, `fan-status`, IPC 54–57. Drives hwmon `pwm1`/`pwm1_enable`/`pwm1_policy`; `pwm1_enable` ownership is taken only on explicit opt-in, an explicit duty under a non-direct mode, or hand-back. Measured per vendor below |
| Daemon voltage-offset control | **Implemented and honest** — `voltage_offset_mv`, `set-voltage-offset`, `voltage-status`, IPC 58–59. AMD path: `pp_od_clk_voltage` read-table → `v` edit → `w` commit → re-read-and-compare. **No GPU on the validation bench exposes the interface**, so every request reports `no-hardware-path` and the verify branch is unit-tested only |
| PCI runtime-PM parking | **Implemented, opt-in, measured** — `mvgal park`/`unpark`/`park-status`/`set-pci-runtime-pm`, `allow_d3cold_override`, IPC 64–65. Writes `<pci>/power/control`; "parked" is reported **only** when the kernel's read-only `power_state` reads D3hot/D3cold. `mvgal park` is a one-shot operator request and does **not** enable autonomous parking; `set-pci-runtime-pm on` does |
| System-wide PSU power budget | **Running** — every daemon loop allocates `capacity × (100 − margin) − reserve` across enabled GPUs by weighted water-filling over probed hardware minima, enforces per-GPU caps through NVML/hwmon with read-back verification, slew-limits increases (`psu_budget_slew_percent`, default 10% of GPU max per tick), and restores probed defaults on disable/stop. Falls back to a DVFS ceiling only when no hardware cap write succeeds |
| Kernel DVFS/thermal periodic work handlers | **Armed but never queued** — `mvgal_dvfs_start()` / `mvgal_thermal_start()` have no callers outside tests, so the tick handlers never run |
| Kernel power control entry points (`mvgal_dvfs_set_mode`, `mvgal_set_freq_limit`, `mvgal_thermal_set_thresholds`, `mvgal_set_power_state`, `mvgal_power_budget_distribute`) | **No runtime caller** — no ioctl or sysfs write path reaches them; only KUnit tests call them |
| `[power]` section of `mvgal.conf` | **Wired** — `daemon.cpp` `applyPowerConfig()` parses the section into `PowerManager::setConfig()` / `setPsuConfig()` / `setPowerCurve()` at startup and on SIGHUP |
| D-Bus power interface | **Signal + statistics** — `PowerLimitReached` is emitted; `GetStatistics` includes `psu_enforcing`, `psu_budget_mw`, `psu_allocated_mw`, `psu_current_draw_mw`, `psu_headroom_mw`, `psu_infeasible`, and per-GPU `gpu_N_power_allocated_mw` / `gpu_N_power_applied_mw` / `gpu_N_power_cap_applied`. There are still no power/fan/thermal **setter** methods — those surfaces are daemon IPC (`mvgal` CLI) only |

### Control outcomes (0.7.48)

Every fan/voltage/parking request returns one of six outcomes, printed by the CLI, which exits non-zero unless the hardware confirmed the change:

| Outcome | Meaning |
|---------|---------|
| `verified` | written, and a sensor confirmed the effect |
| `written-unverified` | written, but no sensor can prove the change took effect — a real steady state (e.g. NVIDIA exposes only an aggregate fan sensor) |
| `refused` | the hardware or driver rejected it |
| `no-hardware-path` | MVGAL has no interface that can express the request for this GPU |
| `not-managed` | MVGAL does not own this device (opt-in closed) and wrote nothing |
| `bad-argument` | rejected before the request was made |

### Telemetry and control return values

Since v0.7.46 the daemon reports what it actually has. When a GPU exposes neither an NVML handle nor a readable hwmon node, `readTemperature()`, `readPowerDraw()`, and `readFanSpeed()` report failure instead of a substitute value (they previously returned fabricated 50 °C, 100 W, and 0 RPM), and the caller keeps its last known reading. `writePowerLimit()`, `writeFanSpeed()`, and `writeFrequency()` return false when no vendor interface accepted the request, so callers no longer record a value the GPU never received. No fixed wattage is written on a power state change: NVML exposes no per-state power mode and no per-GPU TDP is probed, so the idle state machine records the transition without applying an invented power limit.

Since v0.7.49 the scheduler's power awareness is real on both sides: the C library's `power_aware` flag now applies an actual power-headroom penalty (it was previously inert), gated by `MVGAL_POWER_AWARE` which — like `MVGAL_THERMAL_AWARE` — overrides the config file after parsing. The daemon's `scoreGpu` gates its thermal penalty on `MVGAL_THERMAL_AWARE` and applies a power factor backed by `GpuCapabilities.tdpWatts`, populated from hwmon `power1_max` (or NVML) with µW/mW units normalised per driver convention — so a card that reports no TDP contributes no power penalty rather than a fabricated one.

In 0.7.12 the changelog notes that DPM capability is no longer inferred from vendor family and requires the relevant sysfs node to exist. Operations without a verified backend report unsupported or record state without claiming that hardware changed.

### Power curves

- Kernel default curve: exactly three points (0% util → 30% limit / 40 °C, 50% → 70% / 70 °C, 100% → 100% / 85 °C), linear interpolation, no voltage column.
- Shipped `config/mvgal.conf` `[power] power_curve=`: five points, `0:30, 25:50, 50:70, 75:90, 100:100`.
- Named profiles: `[power] power_curve_profile = silent | balanced | performance | custom` (commented out in the shipped file). `daemon.cpp` `profileToPowerCurve()` maps a name to a preset point list — `silent`: 0:15, 25:25, 50:40, 75:55, 100:70; `balanced`: 0:30, 25:50, 50:70, 75:90, 100:100; `performance`: 0:50, 25:75, 50:90, 75:100, 100:100; `custom`: no preset, the explicit `power_curve` list applies. An explicit `power_curve` list wins over a profile; an unknown name warns and changes nothing. The curve only has an effect when power capping is enabled (`enable_power_capping = true` with `power_limit_watts > 0`) or PSU headroom tracking is active — see `PowerManager::applyPowerCurves()`.
- The public header defines an eight-value profile enum (`PERFORMANCE`, `BALANCED`, `POWERSAVER`, `AUTO`, `CUSTOM`, `ADAPTIVE`, `RENDERING`, `GAMING`). There is no `turbo` profile and no fixed "%TDP per profile" table — profile behavior is curve-driven.
- Since v0.7.50 a requested cap below the driver's published minimum is **clamped** into the `power1_cap_min`/`power1_cap_max` (DRM) or NVML constraint range instead of being silently rejected — previously a 9 W request against a 20 W floor left the GPU at 70 W while config claimed it was capped. Disabling capping (`enable_power_capping = false` / `set-power-limit 0`) now also restores the driver default, not only the PSU-budget controller's path.
- PSU capacity is a **user-provided** value (`psu_capacity_watts`, default 0 = unknown). MVGAL does not discover PSU capacity from hardware.

## Inspect power and device status

Use the tools present in your installed package:

```bash
mvgal-info --help
mvgal-status --help
mvgal-config --help
mvgal-info
mvgal-status --once
```

`mvgal-config --help` lists configured power commands in builds that include them. Since v0.7.46 the `mvgal` CLI itself exposes the power/PSU surface; valid options and hardware applicability are shown by `mvgal --help`. There is no separate `mvgal-powercurve` target in the current tools CMake file.

### Power and PSU CLI commands (v0.7.46)

| Command | Effect |
|---------|--------|
| `mvgal set-power-curve <profile>` | Persists `power.power_curve_profile` (`silent\|balanced\|performance\|custom`); reloads the daemon |
| `mvgal set-power-limit <watts>` | Persists `power.power_limit_watts` and sets `enable_power_capping` (0 disables capping); reloads the daemon |
| `mvgal psu-config <watts> <margin%> [reserve]` | Persists `psu_capacity_watts`, `psu_safety_margin_percent`, and optionally `psu_system_reserve_watts` |
| `mvgal psu-headroom <on\|off>` | Persists `enable_psu_headroom` |
| `mvgal power-status [--json]` | Reads the live PSU budget, per-GPU demand/allocation/applied cap and enforcement verdict (schema `mvgal-power`) |
| `mvgal set-fan-control <on\|off> [gpu\|all]` | Opts MVGAL in/out of fan ownership; on hand-back restores the observed BIOS mode, else driver automatic |
| `mvgal set-fan-speed <percent> [gpu\|all]` | Writes a manual duty via `pwm1`; reports the six outcomes above |
| `mvgal set-fan-curve <temp:duty,...> [gpu\|all]` | Sets a per-GPU temperature→duty curve with hysteresis |
| `mvgal set-fan-profile <silent\|balanced\|performance\|custom>` | Applies a named fan profile |
| `mvgal fan-status [--json]` | Reports per-GPU fan state including `hw-mode` — the `pwm1_enable` value as the *board* sees it (1 manual, 2 firmware, 3 driver-automatic, 4 on-demand) — distinct from MVGAL's `managed` flag |
| `mvgal set-voltage-offset <mV> [gpu\|all]` | AMD `pp_od_clk_voltage`: read table → per-level `v` edit → `w` commit → re-read verify |
| `mvgal voltage-status [--json]` | Reports per-GPU offset state; `applied` reflects hardware read-back, never the request |
| `mvgal park [gpu]` / `mvgal unpark [gpu]` | One-shot park/unpark via `<pci>/power/control`; `unpark` is never gated |
| `mvgal park-status [--json]` | Reports per-GPU parking state; `parked` requires kernel `power_state` = D3hot/D3cold; `parked_measured` is a separate field from the requested transition |
| `mvgal set-pci-runtime-pm <on\|off>` | Grants/withdraws standing permission for autonomous parking on the idle machine's PARK transition |
| `mvgal restore-power-limits` | Puts the driver's default power limit back on every GPU (IPC `RESTORE_POWER_LIMITS` = 66, v0.7.50) — needed because a cap outlives the daemon that wrote it |

The config-writing commands go through `pkexec /usr/lib/mvgal/mvgal-pkexec-helper.sh` — the helper's generic `set-config` action is restricted to keys `applyPowerConfig()` actually parses, and `set_config_value` rejects shell metacharacters — then signal the daemon to reload. The status commands (`power-status`, `fan-status`, `voltage-status`, `park-status`) are read-only and unprivileged. Writes the hardware refuses are reported honestly by the daemon (see "Control outcomes" above). The ctest `power_profile` covers profile parsing, explicit-curve precedence, `custom`, and bogus-name handling.

`mvgal-config set-power-curve balanced` remains available and takes **no GPU index** (v0.7.22). It used to accept one, print it, and then discard it: the value is persisted once as `power.power_curve_profile`, so every index wrote the same key. The old two-argument form is still accepted, but warns that the index is ignored.

### Multi-GPU strategies need two GPUs

`afr`, `sfr`, `round_robin`, `hybrid`, `task` and `compute_offload`
distribute work across GPUs, so they need at least two. Since v0.7.25 that
is checked, in three places:

- `mvgal-config set-strategy afr` on a one-GPU machine **refuses**, and
  says so. `--force` overrides it.
- The daemon falls back to `single` at startup and says why, leaving your
  configuration file untouched so it takes effect if you add a GPU.
- `mvgal-compat` names the active strategy when it cannot be used.

The shipped configuration says "Use afr/sfr/hybrid only after mvgal-compat
reports COMPAT_SUPPORTED", but that guidance was enforced nowhere before
v0.7.25 — the daemon would announce
`Scheduler mode from config default_strategy='afr'` on a single-GPU host.

**The profile is acted on, but only as a curve — not as a hardware guarantee.**
Since v0.7.46 `applyPowerConfig()` parses `power_curve_profile` at startup and
on SIGHUP, so the command changes the curve the daemon applies. Whether that
curve moves any hardware depends on the probed capability mask and on power
capping or PSU headroom tracking being enabled; on a GPU with no writable power
interface the write is now reported as refused rather than recorded as applied.
`set-power-profile`, which drives AMD hardware through sysfs, is the command
that takes effect at the driver level.

System telemetry can also be inspected through the native driver's interfaces and tools. For NVIDIA, use the installed `nvidia-smi`; for AMD and Intel, consult the relevant DRM, hwmon, and sysfs nodes. Availability differs by driver and GPU.

## Idle gating

The kernel gates idle control on a measurable busy signal
(`MVGAL_CAP_BUSY_PERCENT`). `mvgal_idle_gate_init()` arms the gate only when
the GPU reports that capability; a GPU without it logs "reports no busy
signal; idle gating is unavailable and will stay disabled", and
`mvgal_idle_gate_set_enabled()` then refuses with `-EOPNOTSUPP`. This
avoids changing device state based on guessed utilization. The gate is
exposed per GPU in sysfs as `idle_gate` (write-only enable),
`idle_gate_status` (distinguishes `unavailable` from `disabled`), and
`idle_gate_timeout`. Armed-but-off is the default — the user must enable it.

## What does not exist

Documented explicitly so readers do not go looking for these:

| Claim | Reality |
|-------|---------|
| `mvgal-powercurve` CLI tool | Does not exist as a separate binary; all power control is exposed through `mvgal` subcommands (v0.7.46+; fan/voltage/parking added v0.7.48) |
| Power/fan/thermal **setter** methods on D-Bus | Still none — `GetStatistics` reports budget/enforcement state; control is daemon IPC (`mvgal` CLI) only |
| `mvgal-info --dvfs / --power / --temperature / --history` | Flags do not exist (`mvgal-info` accepts only `--json`, `--count`, `--vulkan-groups`, `--version`, `--help`) |
| Gamemode integration (`/etc/mvgal/gamemode.conf`) | No gamemode reference anywhere in `src/`, `runtime/`, or `tools/` |
| Custom curve file `/etc/mvgal/powercurve.json` | No code reads it |
| Moore Threads MTGX power API | No MTGX reference in the tree |
| PCI D-state mapping (D0/D3hot/D3cold) | **Partially implemented (v0.7.48)**: `<pci>/power_state` is read and reported as a measurement; the daemon writes only `<pci>/power/control`. See "PCI runtime-PM parking" below |
| Fixed per-state TDP tables and wake-latency numbers | Not implemented |
| 3-level throttle ladder with hysteresis | The kernel uses one continuous formula: `level = (temp − 75) × 100 / (95 − 75)`, clamped to 100, power-off at 95 °C |
| NVIDIA fan control via NVML | **Refused, not emulated** — NVML has no `pwm1_enable` path, so `enable_fan_control` on an NVIDIA GPU reports `refused`/`no-hardware-path` rather than writing an unverifiable duty |

## Fan control surface (v0.7.48)

Fan control is per-GPU, opt-in, and honest about outcomes. The six outcomes (`verified`, `written-unverified`, `refused`, `no-hardware-path`, `not-managed`, `bad-argument`) are defined in "Control outcomes" above.

- **Ownership.** `pwm1_enable` (off / 1 / 2 / 4) decides who owns the fan. MVGAL writes it only on three explicit paths: the operator turned `set-fan-control` on, the operator asked for a duty while a non-direct mode is in force, or a hand-back was requested. Hand-back restores a previously *observed* BIOS mode (`2`) when there is one and the driver's automatic mode (`3`) when there is not — it never assumes the BIOS default is sane when it was never observed.
- **Hysteresis.** An applied curve is held until the new curve value differs by more than `fan_hysteresis_percent` (default 5), so a GPU hovering near a curve knee does not re-write the fan every poll.
- **Persistence.** Configured curves live in `[power]` (`fan_profile`, `fan_curve`, `fan_poll_interval_ms`, `fan_hysteresis_percent`) and are deliberately **not** written to `pwm1_auto_transactions` — that file is hardware owned by the firmware.
- **Measured on the validation bench (2026-11-22):** AMD Navi 24 exposes `pwm1` (0–255) and `pwm1_enable` (mode 1, manual) but both are 0644 root:root, so an unprivileged duty write reports `refused`; NVIDIA GA107 exposes no hwmon fan control under the function (NVML has no `pwm1_enable`), so enabling fan control is refused rather than emulated; Intel DG2's `i915` hwmon exports only `temp1_input`/`fan1_input`, so it reports `no-hardware-path`. Full log: `docs/hardware_logs/2026-11-22/fan_vf_control.log` in the source tree. `fan-status` also reports `hw-mode` — the `pwm1_enable` value as the board sees it — which is a different claim from MVGAL's `managed` flag; the AMD card reports `manual` with nobody driving it.
- Tests: `test_fan_vf_control`, `test_fan_vf_e2e`.

## Voltage offsets (v0.7.48)

`mvgal set-voltage-offset <mV> [gpu|all]` and `mvgal voltage-status` (IPC 58–59, config `voltage_offset_mv`). On AMD the implementation reads the `pp_od_clk_voltage` table, issues `v <level> <millivolts>` for **every** level the table lists (a partial edit would zero the levels not resent), commits with `w`, then re-reads and compares — a `w` that silently resets reports `written-unverified`, not success. The interface is write-only by design, which is why the read-modify-write exists. The CLI warns when a nonzero offset is requested for a GPU that concurrent compute is running on.

**Measured on the validation bench (2026-11-22): none of the three GPUs exposes a voltage-offset interface.** AMD Navi 24 is RDNA2 with neither `pp_od_clk_voltage` nor `gpu_od/` exported by this kernel/driver build; NVIDIA GA107 and Intel DG2 have no offset attribute. All three report `no-hardware-path`; the apply-and-verify branch has never executed on real hardware and is exercised only against fabricated sysfs trees. `voltage-status` answers `applied: no offset in effect` rather than echoing a request as hardware state. The previous implementation returned `true` for every request while writing nothing — the interface behind it was never bound.

## PCI runtime-PM parking (v0.7.48)

The only power action that can take a device away from something still using it, so it is opt-in and its state is measured rather than remembered.

- **Two authorisations, deliberately separate.** `enable_pci_runtime_pm` (`mvgal set-pci-runtime-pm on`) grants standing permission to park a GPU when the idle machine reaches `PARK`. `mvgal park [gpu]` is a single operator request and does **not** grant that standing permission. `mvgal unpark` is never gated — refusing to resume a device on request is the failure mode that leaves a GPU unreachable.
- **"Parked" is a kernel measurement.** MVGAL writes only `<pci>/power/control`; `power_state` is read-only and belongs to the kernel. A function is `parked` when `power_state` reads D3hot/D3cold; if the `auto` write landed but the kernel kept the device in D0 the result is `written-unverified` (another driver holds a PM reference). `park-status --json` carries `parked_measured` separately from the requested transition.
- **Waking is verified too** against `power_state`, not the `runtime_resume` write return value. `d3cold_allowed = 1` refusals are reported, not silently dropped.
- **Autonomous parking fires** only via `enable_aggressive_power_down` reaching the `PARK` transition with `enable_pci_runtime_pm` set; an `ACTIVE` transition will not overwrite a `power/control` value MVGAL did not set.
- Tests: `test_pci_parking`, `test_pci_parking_e2e`. Log: `docs/hardware_logs/2026-11-22/pci_runtime_pm.log`.

## System-wide PSU power budget (v0.7.48)

MVGAL implements a real total-wattage ceiling across all GPUs. The usable budget is `capacity × (100 − margin) / 100 − reserve` (`psu_capacity_watts`, `psu_safety_margin_percent` default 20, `psu_system_reserve_watts` default 0, `psu_budget_slew_percent` default 10).

- **Hardware probing.** Each GPU's range comes from NVML `nvmlDeviceGetPowerManagementLimitConstraints`/`...DefaultLimit` (milliwatts), hwmon `power1_cap_min`/`max`/`default` (microwatts), or Intel-style `power1_max` treated as a fixed cap. A GPU whose range cannot be probed is not fabricated into the plan — its measured draw is reserved as unmanaged load.
- **Allocation.** Every participating GPU first receives its hardware minimum; remaining budget is distributed by weighted water-filling (weight = the GPU's own max cap). A `THROTTLING`/`CRITICAL` GPU asks only for its minimum, releasing share to the pool. If the sum of hardware minima exceeds the budget the plan is marked **infeasible** and minima are returned — MVGAL does not write below a limit the GPU says it cannot accept.
- **Enforcement and honesty.** Caps are written through NVML/hwmon and read back; a silently clamped or permission-denied write is reported as not applied. Reductions are immediate; increases are slew-limited. The DVFS clock-ceiling fallback is used only when no hardware cap write succeeded, and the status still says `cap_applied=false`. Disabling enforcement or stopping the daemon restores probed default limits.
- **Observing.** `mvgal power-status [--json]` (schema `mvgal-power`), IPC `GET_POWER_STATUS` (53), and D-Bus `GetStatistics` keys distinguish **demand**, **allocated** and **applied** per GPU. Since v0.7.50 the JSON status also reports `curve_requested_mw`, `curve_applied_mw`, `curve_clamped` and `curve_unsupported` per GPU, so a capped GPU the driver refuses to constrain is reported as unconstrained rather than as capped.
- **Restore.** `mvgal restore-power-limits` (v0.7.50, IPC 66) puts the driver's default power limit back on every GPU — a cap written by the daemon or PSU-budget controller outlives the process that set it, so this is the explicit way to hand control back without a daemon restart.
- Tests: `test_psu_budget`, `test_power_budget_runtime`.

## Limitations

MVGAL does not claim universal dynamic voltage/frequency scaling, thermal policy, or power-curve support. Fan control, voltage offsets and PCI parking exist only where the probed hardware exposes a writable path — on the validation bench that meant `refused` or `no-hardware-path` for every GPU — and every such request reports its real outcome. Native drivers retain ownership of the hardware. Check the probed capability mask and the native driver's documentation before changing power settings.

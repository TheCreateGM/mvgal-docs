---
tags: [mvgal, build, guide]
aliases: [Build Guide, Building, Compile]
mvgal_version: "0.7.53"
mvgal_verified: 2026-12-12
mvgal_role: guide
mvgal_order: 14
---

# MVGAL Build Guide

> Source metadata is **0.7.53**; the source changelog documents releases through **0.7.53**. This guide reflects the checked-in CMake, Meson, Bazel, Conan, and Cargo manifests. A successful build does not mean all hardware operations are supported.

## Requirements

The top-level CMake configuration requires CMake 3.16+, a C and C++ compiler, pkg-config, libdrm, and pciaccess. Additional components are conditional on dependencies. Install the development packages matching your distribution; inspect CMake output for disabled optional targets.

Rust crates use the workspace manifest in `Cargo.toml` (edition 2021, Rust 1.75 minimum). Kernel module compilation additionally requires headers for the target kernel and the kernel build system.

## CMake build

From the source repository root:

```bash
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel
```

The top-level options include:

| Option | Default | Purpose |
|--------|---------|---------|
| `MVGAL_BUILD_KERNEL` | ON | Kernel module target |
| `MVGAL_BUILD_RUNTIME` | ON | Runtime daemon and libraries |
| `MVGAL_BUILD_API` | ON | API components |
| `MVGAL_BUILD_GAMING` | ON | Gaming integration components |
| `MVGAL_BUILD_TOOLS` | ON | Tools |
| `MVGAL_ENABLE_RUST` | ON | Rust safety components |
| `MVGAL_ENABLE_ZIG` | OFF | Zig components |
| `MVGAL_BUILD_TESTS` | ON | Test targets |
| `MVGAL_BUILD_UI` | OFF | UI dashboard |
| `MVGAL_ENABLE_SPIRV_OPT` | OFF | SPIR-V optimization dependencies |

Optional Vulkan, OpenCL, Qt, and other targets depend on development headers and libraries. Read configure output to confirm which targets were enabled. The top-level project also defines `MVGAL_ENABLE_FULL_STACK` and `MVGAL_BUILD_FULL_STACK`; these options do not certify the backends' hardware capabilities. `WITH_VULKAN` now defaults to the detected Vulkan support (v0.7.49) — previously it was tested but never declared, so a default configure silently omitted three Vulkan integration tests; an explicit `-DWITH_VULKAN=OFF` still disables them.

`mvgal_core` is installed as an exported CMake package: consumers can use `find_package(MVGAL)` and link `MVGAL::mvgal_core` (config files generated from `cmake/MVGALConfig.cmake.in`; verified with a downstream project in v0.7.49).

A 32-bit library build is verified: `cmake -DCMAKE_C_FLAGS=-m32` builds `libmvgal_core.a` and a 32-bit consumer links and runs. `mvgal_core` is not gated behind `MVGAL_BUILD_API`, so daemon-less and 32-bit builds exist; `coherency.c` uses a CPUID-gated `clflush` with a barrier fallback instead of an unconditional `__builtin_ia32_clflush`.

## Bazel and Conan

The repository is a Bazel bzlmod module (`MODULE.bazel`, `BUILD.bazel`, `.bazelrc`): `bazel build //:mvgal` builds the C library through `rules_foreign_cc` (verified with bazel 9.3.3 in v0.7.49).

`conanfile.py` is a Conan 2 recipe; `conan create` was verified end-to-end including a CMakeDeps consumer project. Hunter consumers use the same exported CMake config; no fake ports were added.

## Meson build

The checked-in `meson_options.txt` defines these options: `with_vulkan`, `with_opencl`, `with_cuda` (experimental, defaults off), `with_daemon`, `with_tests`, `with_benchmarks`, and `with_kernel_module` (defaults off).

```bash
meson setup builddir -Dwith_daemon=true -Dwith_tests=true -Dbuildtype=release
ninja -C builddir
```

## Rust crates

```bash
cargo test --workspace
```

The workspace includes `safe/fence_manager`, `safe/memory_safety`, `safe/capability_model`, `safe/ffi_tests`, and `runtime/safe`.

## mvgalc toolchain and media placement

`mvgalc` is the custom `.mvg*` compiler in `src/toolchain/`. The root CMake build adds it when `MVGAL_BUILD_TOOLS=ON` and `std::filesystem` is usable; it produces the `mvgalc` executable, the `mvgal_toolchain` static library and the installed `mvgal/toolchain.hpp` header. It has no runtime-daemon dependency, so it also builds in minimal tool configurations. The toolchain test entry is `toolchain` (`src/tests/tests/test_toolchain.sh`), which drives parser/sema/IR/VISA/backend checks plus the checked-in `.mvgt` project.

The media placement stack is `src/userspace/media/` (`mvgal_media`, `libmvgal_media`) plus the `mvgal-media` CLI in `tools/`. It is added before its consumers whenever API, runtime or tools are enabled, so tools-only configurations no longer try to link a missing in-tree target. Meson parity covers `libmvgal_media`, `mvgal-media` and `test_media_plan`. Since v0.7.53 the daemon reaches the same planner through `runtime/daemon/media_plan.{hpp,cpp}`, which execs the installed `mvgal-media` helper as a subprocess (the MIT daemon does not link the GPL planner); `mvgal media-plan` and the JSON `plan_media` method are the clients, covered by `test_media_plan_ipc`. See the source `docs/MVGALC.md`, `MVGAL_LANGUAGE.md`, `MVGAL_CONFIG.md`, `MVGAL_PIPELINE.md`, `MVGAL_BACKENDS.md` and `MVGAL_EXTENDING.md` for the toolchain contract.

## Kernel module

The kernel module is built through the CMake/Kbuild integration and requires headers for the target kernel. DKMS packaging definitions are under `kernel/dkms/` and distribution package directories. Loading the module requires appropriate privileges and, when Secure Boot is enabled, a trusted signing key. See [Secure Boot](SECURE_BOOT.md).

## Install

Use the build's configured install prefix and inspect generated install rules before installing:

```bash
cmake --install build --prefix /usr/local
```

Distribution packaging definitions are under `packaging/`; artifact names and install paths depend on the selected package recipe. Do not rely on old hard-coded paths or version numbers in generated examples.

## Packaging

> [!info]
> Historical build record: the earlier v0.7.20 source RPM and package pipeline were exercised in October 2026. That record does not describe the current 0.7.48 release or establish its publication state. See [`package/README.md`](../package/README.md) for files present in this docs checkout.

### Source RPM

`scripts/mksrpm.sh` builds the SRPM. It is deliberately strict, and the strictness is the feature:

```bash
./scripts/mksrpm.sh            # uses packaging/rpm/mvgal.spec
./scripts/mksrpm.sh path/to/other.spec
```

- **Version cross-check.** The version in the spec is compared against eight other sources — `CMakeLists.txt`, `Cargo.toml`, `bindings/rust/Cargo.toml`, `kernel/mvgal_version.h`, `include/mvgal/mvgal_version.h`, `tools/libmvgal/CMakeLists.txt`, `kernel/dkms/dkms.conf` and `Cargo.lock` — and against any hard-coded `N.N.N` left in six C/C++ sources after comment stripping. A mismatch aborts the build. This is why a release bump touches eleven files.
- **Dirty-tree guard.** The script refuses to run against a working tree with uncommitted changes, because a tarball built from `git archive` would not correspond to the checkout you are looking at. Note that `vendor/` and `build*` are tracked/ignored asymmetrically; a stray `*.spec` in the repository root will block the script.
- **Output.** Both `v<version>.tar.gz` and `mvgal-<version>-1.<dist>.src.rpm` are written to the repository root. Both are gitignored.

### Fedora COPR

```bash
copr-cli build mvgal mvgal-<version>-1.fc45.src.rpm
copr-cli watch-build <build_id>
```

Build logs are only reachable from the download host, because the web UI sits
behind bot protection and `copr-cli build-log` is not a valid command:

```bash
curl -sL https://download.copr.fedorainfracloud.org/results/axogm/mvgal/\
<chroot>/<build_id>-mvgal/builder-live.log.gz | gunzip -c | less
```

In that directory `build.log.gz` is the SRPM stage, `builder-live.log.gz` is the
real binary build, `state.log.gz` is the phase timeline and `root.log.gz` is only
the chroot probe.

### Distribution matrix

COPR build **#11261576** (0.7.39) is green on **all 60 chroots** in the
project. Release **0.7.47** was built the same way
(`scripts/mksrpm.sh` verified all version sources agree; the SRPM
`mvgal-0.7.47-1.fc45.src.rpm` built clean) and COPR build **11371436**
succeeded (the 0.7.46 SRPM built cleanly as well, with COPR build
**11324792** green on all 60 enabled chroots). A later `mvgal-packages`
Jenkins run produced the multi-format artifacts for **0.7.53**, and the
`package/` directory in this checkout now holds that artifact set (RPM,
DEB, AppImage, tar.zst, Flatpak — see
[`package/README.md`](../package/README.md)). The chroot list
covers `fedora-43`, `fedora-44`, `fedora-45`, `fedora-eln` and
`fedora-rawhide`; `rhel-8/9/10` and `rhel+epel-8/9/10`; `almalinux-9/10`,
`almalinux-kitten-10` and `alma+epel-9/10`; `centos-stream-8/9/10` and
`centos-stream+epel-next-9`; `epel-8/9/10`; `amazonlinux-2023` and
`amazonlinux-2027`; `opensuse-leap-16.0` and `opensuse-tumbleweed`;
`mageia-9` and `mageia-10`; `openeuler-22.03` and `openeuler-24.03` — each
on x86_64 and aarch64 where the chroot exists for that architecture.

Chroots that cannot be built for reasons outside the source tree were removed
from the project rather than left permanently red:

| Removed chroot | Reason |
|----------------|--------|
| `openeuler-20.03-*` | needs CMake ≥ 3.20; the 2020 LTS ships 3.17 and GCC 7.3 |
| `mageia-8-*` | end-of-life; repository content was purged from the mirrors |
| `mageia-cauldron-*` | mirror download failures for current Cauldron packages |
| `epel-7-x86_64`, `rhel-7-x86_64` | the EPEL 7 archive no longer serves content |
| `centos-stream+epel-next-8-*` | the `epel-next` repository metadata is unreachable |
| `custom-1-x86_64` | empty chroot |

Four source-level portability accommodations exist because of that matrix, and
they are worth knowing before changing the affected files:

- `runtime/daemon/kernel_ioctl_types.hpp` uses `__has_include(<drm/drm.h>)` and
  falls back to equivalent `_IOC` definitions for `DRM_IOWR`/`DRM_COMMAND_BASE`.
  openSUSE Leap 16 ships no `drm/drm.h` in the build chroot. The generated
  ioctl numbers are identical either way.
- `packaging/rpm/mvgal.spec` defines `%{!?cmake_build:...}` and
  `%{!?cmake_install:...}` fallbacks and then builds whichever directory
  actually received the CMake cache. Chroots without `cmake-rpm-macros` left the
  macro undefined, so bash read the literal token as a job spec and died with
  `fg: no job control`; openEuler configures in-source while its macro expects an
  out-of-tree `x86_64-openEuler-linux-gnu/` directory.
- `include/mvgal/mvgal_cmd_dag.h` derives `MVGAL_HAVE_SYNC2` from
  `VK_VERSION_1_3`/`VK_KHR_synchronization2`. On Vulkan 1.2 headers
  (openEuler 22.03) the barrier payload becomes an opaque handle, the lowering
  helpers and the `vkCmdPipelineBarrier2` slot are compiled out, and a recorded
  sync2 barrier reports `VK_ERROR_FEATURE_NOT_PRESENT` rather than being dropped.
- `src/userspace/vulkan_icd/CMakeLists.txt` always compiles its Vulkan 1.3
  probe — letting the compiler use its default include path when pkg-config
  reports no directory — and skips only the ICD target with a warning when the
  headers are older, so a 1.2 SDK no longer fails the whole build.
- Since v0.7.47 the root `CMakeLists.txt` adds the in-tree `cmake/` directory
  to `CMAKE_MODULE_PATH`, so `find_package(AMDGPU)`/`find_package(IntelIGC)`
  actually run — previously the Intel SPIR-V→GEN shader plugin
  (`libmvgal_intel_igc.so`, built against ocloc, default target `dg2`) could
  never be produced even with the toolchain installed. The AMD plugin builds
  only when `llvm-spirv` is present.

The SRPM embeds the source tarball, so no build chroot fetches anything from the forge. This matters: the spec's `Source0` points at a `github.com/.../archive/refs/tags/v<version>.tar.gz` URL, and if a build ever did resolve it, the tag must exist first. Bumping the version without pushing the tag yields a build that fails in every chroot with a 404.

> [!warning]
> `copr build` prints nothing while uploading, and an SRPM is several megabytes. A short command timeout can kill the client after the upload has already succeeded server-side — check `copr list-builds` before assuming it failed.

Build state is authoritative at `https://copr.fedorainfracloud.org/api_3/build/<build_id>`. Note that `api.copr.fedorainfracloud.org` does not resolve, and a bare `/api_3/` returns 404; only the per-build path works.

### Reproducibility

Rebuilding the tarball and SRPM from one commit is **byte-identical**. Rebuilding a binary RPM is not, for two independent reasons:

| Artefact | Reproducible | Why |
|----------|--------------|-----|
| `v<version>.tar.gz` | yes | `git archive` plus a guard that refuses a missing `vendor/` |
| `.src.rpm` | yes | `BUILDTIME` pinned to the commit date |
| binary `.rpm` | no | random ELF build-id; build path baked into DWARF |

The `BUILDTIME` pin is the non-obvious one. Exporting `SOURCE_DATE_EPOCH` alone changes nothing on rpm 6.0.2 — rpm only honours it when the opt-in macro `use_source_date_epoch_as_buildtime` is also defined, which it ships without on purpose. Both `scripts/mksrpm.sh` and `packaging/jenkins/build_rpm.sh` set both, which is why the SRPM the Jenkins RPM stage rebuilds is byte-identical to the one built locally.

The remaining binary-RPM variance is **left in place deliberately**. `-Wl,--build-id=sha1` combined with `-fdebug-prefix-map` would fix both axes and was verified to work, but stripping or replacing build-ids degrades debuginfo and debuginfod correlation for a shipped `-debuginfo` subpackage. See [[docs/STATUS|Project Status]] § Reproducibility limits.

### Release tarball and SBOM (v0.7.50)

`scripts/mvgal-dist.sh` builds the release source tarball that the
distribution packages consume:

```bash
scripts/mvgal-dist.sh                 # writes dist/mvgal-<version>.tar.gz{,.sha256}
scripts/mvgal-dist.sh --update-pkgbuild   # also rewrites packaging/arch/PKGBUILD's source/checksum
```

The tarball is deterministic (sorted names, fixed ownership and mtime — two
runs on the same tree hash identically), complete (tracked files **plus**
untracked non-ignored files, so a tree with uncommitted work still produces a
tarball that matches itself), and self-checking (the extracted tarball
configures, builds and passes the stencil test). The version comes from
`include/mvgal/mvgal_version.h`.

`scripts/mvgal_sbom.py` produces the software bill of materials: it audits the
per-file SPDX identifiers against a per-tree policy and emits CycloneDX 1.5 and
SPDX 2.3 documents; `test_sbom` verifies both documents, the sha256 of every
listed file, that generated files (kbuild's `*.mod.c`, CMake and cargo output)
are not audited as sources, and that a header-less hand-written file still
fails. Packages ship the CycloneDX document at `share/mvgal/sbom/mvgal.cdx.json`.

Packaging fixes in the same release: the RPM spec's `%setup -n` now matches the
`mvgal-<version>` directory that GitHub tag archives and the release tarball
actually produce (previously `%prep` failed before compiling anything), and the
Arch `PKGBUILD`'s `package()` installs through `cmake --install` instead of
paths CMake does not create. The RPM `%post` also removes a stale
`mvgal_icd.json` from `/usr/local/share/vulkan/icd.d` and `/etc/vulkan/icd.d` in
addition to `/usr/share/vulkan/icd.d`.

### Jenkins

The `mvgal-packages` job builds every distributable format — deb, rpm, tar.zst, AppImage and Flatpak — and verifies a `SHA256SUMS` over the results. It has no webhook and is triggered manually. `BUILD_FLATPAK` is a boolean parameter and defaults to true; the Flatpak stage needs a ~2 GB SDK cache under `$JENKINS_HOME/.flatpak-user`, which is why the job preserves that directory between runs.

## CI and diagnostics driver

`scripts/mvgal_ci.py` (Python 3, stdlib only) drives CI and field diagnostics: `report` collects host, kernel-module, daemon and GPU facts to JSON; `test` configures, builds and runs ctest, then serially retries load-flaky tests so a `proton_smoke` timeout under `-j$(nproc)` is distinguished from a real regression. See the source `docs/BUILDING.md`.

## Source references

- Top-level options and targets: source `CMakeLists.txt`
- Exported CMake package config: source `cmake/MVGALConfig.cmake.in`
- Bazel module: source `MODULE.bazel`, `BUILD.bazel`, `.bazelrc`
- Conan recipe: source `conanfile.py`
- CI driver: source `scripts/mvgal_ci.py`
- Release tarball builder and SBOM audit: source `scripts/mvgal-dist.sh`, `scripts/mvgal_sbom.py`
- Meson options and targets: source `meson_options.txt` and `meson.build`
- Rust workspace: source `Cargo.toml`
- Package recipes: source `packaging/`
- SRPM recipe and its version/dirty-tree guards: source `scripts/mksrpm.sh`
- Multi-format packaging used by CI: source `packaging/jenkins/`
- Custom toolchain: source `src/toolchain/CMakeLists.txt`, `docs/MVGALC.md`
- Media placement: source `src/userspace/media/CMakeLists.txt`, `tools/CMakeLists.txt`, `tools/mvgal-media.c`, `runtime/daemon/media_plan.cpp`, `docs/TESTING.md`

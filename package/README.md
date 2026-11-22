# MVGAL Package Artifacts

This directory currently contains package files named for MVGAL **0.7.47**, produced by the `mvgal-packages` Jenkins job (build #36). The current source release is **0.7.48**; the 0.7.47 artifacts predate it and do not include the 0.7.48 control surfaces, PSU budget or JSON protocol. The 0.7.47 SRPM was built cleanly and COPR build 11371436 succeeded. Package file presence does not establish remote publication or hardware validation. No `SHA256SUMS` or `BUILD-INFO.txt` manifest is present in this checkout — verify package metadata and signatures before installing.

## Files present

| File | Format |
|---|---|
| `mvgal-0.7.47-1.fc45.src.rpm` | Fedora source RPM |
| `mvgal-0.7.47-1.fc45.x86_64.rpm` | Fedora binary RPM |
| `mvgal-dkms-0.7.47-1.fc45.x86_64.rpm` | Fedora DKMS RPM |
| `mvgal-user-space-0.7.47-1.fc45.x86_64.rpm` | Fedora userspace metapackage |
| `mvgal_0.7.47_amd64.deb` | Debian-family main package |
| `mvgal-daemon_0.7.47_amd64.deb` | Debian-family daemon package |
| `mvgal-dev_0.7.47_amd64.deb` | Debian-family development package |
| `mvgal-dkms_0.7.47_amd64.deb` | Debian-family DKMS package |
| `mvgal-vulkan_0.7.47_amd64.deb` | Debian-family Vulkan package |
| `mvgal-0.7.47-x86_64.AppImage` | AppImage |
| `mvgal-0.7.47-x86_64.tar.zst` | Compressed tar archive |
| `org.axogm.MVGAL-0.7.47-x86_64.flatpak` | Flatpak bundle |

## Inspect before installing

```sh
rpm -qp --queryformat '%{NAME}-%{VERSION}-%{RELEASE}.%{ARCH}\n' ./*.rpm
rpm -K ./*.rpm
dpkg-deb -f ./mvgal_0.7.47_amd64.deb Package Version Architecture
```

`rpm -K` may report `NOKEY` when the signing key is not imported locally. Confirm the key and source of each package through the channel that supplied it. The Fedora RPMs are also built on COPR (`axogm/mvgal`); installation through that repository is described in the [Install guide](../docs/INSTALL.md). A package file's presence here does not mean it is current in a remote repository or tested on your GPU/kernel combination.

For module signing and kernel compatibility, see [Secure Boot](../docs/SECURE_BOOT.md). For supported build paths and options, see [Build Guide](../docs/BUILD.md). The project's [status page](../docs/STATUS.md) distinguishes packaging evidence from runtime and hardware validation.

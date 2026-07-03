# KernelSU mod

<img src="https://kernelsu.org/logo.png" style="width: 96px;" alt="logo">

A kernel-based root solution for Android devices.
Additional support for blu_spark kernels.

[![](https://img.shields.io/github/v/release/engstk/KernelSU?display_name=tag&label=Release&color=blue)](https://github.com/engstk/KernelSU/releases/latest)
[![](https://img.shields.io/github/release-date/engstk/KernelSU?label=Date&color=blue)](https://github.com/engstk/KernelSU/releases/latest)
[![](https://img.shields.io/github/downloads/engstk/KernelSU/latest/total?label=Downloads&color=blue)](https://github.com/engstk/KernelSU/releases/latest)
[![](https://img.shields.io/github/downloads/engstk/KernelSU/total?label=Total%20Downloads&color=blue)](https://github.com/engstk/KernelSU/releases)

## Features

1. Kernel-based `su` and root access management.
2. Module system based on [metamodules](https://kernelsu.org/guide/metamodule.html): Pluggable infrastructure for systemless modifications.
3. [App Profile](https://kernelsu.org/guide/app-profile.html): Lock up the root power in a cage.

## Security

For information on reporting security vulnerabilities in KernelSU, see [SECURITY.md](/SECURITY.md).

## License

- Files under the `kernel` and `uapi` directories are [GPL-2.0-only](https://www.gnu.org/licenses/old-licenses/gpl-2.0.en.html). The `uapi` headers additionally carry the [Linux-syscall-note](https://spdx.org/licenses/Linux-syscall-note.html), so userspace programs may include them.
- All other parts except the `kernel` and `uapi` directories are [GPL-3.0-or-later](https://www.gnu.org/licenses/gpl-3.0.html).

## Credits

- [Kernel-Assisted Superuser](https://git.zx2c4.com/kernel-assisted-superuser/about/): The KernelSU idea.
- [Magisk](https://github.com/topjohnwu/Magisk): The powerful root tool.
- [genuine](https://github.com/brevent/genuine/): APK v2 signature validation.
- [Diamorphine](https://github.com/m0nad/Diamorphine): Some rootkit skills.

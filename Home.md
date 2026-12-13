# Welcome to the Perfix Wiki

**Perfix** is an experimental operating system written primarily in Rust. It is built around a lightweight kernel, a graphical desktop environment, and a unified software ecosystem.

Perfix currently targets three architectures:

- **i386** — the original architecture and the primary target for older x86 hardware.
- **amd64** — 64-bit x86 support.
- **aarch64** — an experimental ARM 64-bit port, primarily tested in QEMU.

The project aims to provide a consistent experience across supported architectures while keeping the system small, fast, and adaptable to different hardware.

## Project Overview

Perfix is developed as a bare-metal operating system. It does not rely on a conventional Linux distribution or an existing general-purpose operating system kernel.

The project includes:

- A custom kernel written primarily in Rust.
- **PDesk**, the graphical desktop environment.
- **PFPak**, the package management system.
- **PLibc**, a C library for applications running on Perfix.
- A networking stack with support for selected Ethernet adapters.
- A collection of built-in desktop and command-line applications.

Perfix is free and open-source software distributed under the **GNU General Public License v3.0 (GPL-3.0)**.

- [GitHub Repository](https://github.com/SypherOne-WAIC/perfix)
- [Source Code](https://github.com/SypherOne-WAIC/perfix)
- [License](https://github.com/SypherOne-WAIC/perfix/blob/main/LICENSE)
- [Contributing Guide](https://github.com/SypherOne-WAIC/perfix/blob/main/CONTRIBUTING.md)
- [Report a Bug](https://github.com/SypherOne-WAIC/perfix/issues)

## Main Components

### Kernel

The Perfix kernel provides the low-level functionality required to run the operating system, including:

- Memory management.
- Interrupt and exception handling.
- Task and process execution.
- Hardware and device management.
- Filesystem access.
- Networking support.
- Architecture-specific initialization and functionality.

The kernel is primarily written in Rust, with low-level assembly and C code used where needed.

Perfix has architecture-specific implementations for i386, amd64, and aarch64. Not every driver or feature is available on every architecture.

### PDesk

**PDesk** is the graphical desktop environment of Perfix.

It provides the desktop session and a graphical interface for built-in applications. PDesk is designed to work within the resource constraints of the system and supports different framebuffer resolutions and color depths.

Applications included with Perfix have included:

- **PTerm** — terminal emulator.
- **PerfBrowse** — web browser.
- **FMgr** — file manager.
- **PView** — image viewer.
- **Paint** — simple drawing application.
- **TEdit** — text editor.
- **PerfSet** — desktop and system settings.
- **pIRC** — IRC client.
- **Music player** — audio playback.

The exact set of applications may change between releases.

### PFPak

**PFPak** is the package management system used to install and manage Perfix applications and system packages.

Packages are built for specific Perfix architectures. The package ecosystem is shared across the project, but individual packages may only be available for selected architectures.

The project maintains separate package repository tracks:

- **Fatcat** — used by Perfix releases 0.2.8–0.3.9.
- **Archupd** — used by Perfix 0.4.0 and newer.

A graphical PFPak Store is planned for a future release; it should not be considered an existing standard component unless it is available in the release being used.

### PLibc

**PLibc** is a C library intended for applications running on Perfix.

It provides a compatibility layer for C programs and supports building applications for the Perfix environment. The project also includes a PDesk SDK for developing third-party desktop applications.

### Networking

Perfix includes its own networking functionality and supports selected Ethernet hardware.

Supported network adapters have included:

- Realtek RTL8139.
- Intel E1000.

Network functionality and driver availability depend on the architecture and hardware configuration. Modern Wi-Fi adapters and many newer network controllers may not be supported.

The system includes TCP/IP functionality and supports secure connections using TLS 1.3 in supported configurations.

## Filesystems and Storage

Perfix supports disk and filesystem functionality intended for its target hardware and installation workflow.

Current and historical filesystem support includes:

- **ext4** — supported as a Perfix filesystem, with limitations.
- **exFAT** — supported for compatible storage devices.
- **ext2/ext3** — read support for classic block-map layouts has been implemented; write support is not yet available.

Filesystem capabilities are not identical across all architectures and releases.

In particular, ext4 journal handling is incomplete. Do not assume that every ext4 feature or every storage configuration is fully supported. Back up important data before testing Perfix with real disks.

The installer and partitioning workflow have historically focused on MBR-partitioned disks. Check the documentation and release notes for the exact limitations of the version you are using.

## Hardware Support

Perfix is an experimental operating system. Hardware support varies significantly between architectures, machines, and releases.

### i386

i386 is the original Perfix architecture and has been tested on older x86 hardware as well as in QEMU.

The project has focused particularly on machines from the late 1990s and early 2000s. Actual compatibility depends on the specific chipset, graphics adapter, storage controller, and peripherals.

### amd64

The amd64 port adds 64-bit x86 support while retaining compatibility with selected legacy Perfix applications.

It has been tested in QEMU and on some physical x86-64 systems. Available functionality includes long mode, architecture-specific power management support, and input support for selected USB controller configurations.

A successful boot does not guarantee that every device in a machine will work. In particular, do not assume that xHCI USB controllers or all modern laptop peripherals are supported.

### aarch64

The aarch64 port is experimental and is primarily tested using QEMU's `virt` machine with UEFI firmware.

The QEMU configuration supports selected virtual devices, including virtio block, network, and input devices, as well as architecture-specific interrupt and power-management functionality.

General support for physical ARM64 computers is not yet available. Real devices may require additional display, firmware, storage, USB, and platform-specific drivers.

### Testing Environments

QEMU is the preferred environment for development and testing because it provides reproducible virtual hardware configurations.

Physical hardware testing is useful, but results from one machine should not be treated as proof of compatibility with all systems.

## Development and Building

Perfix is developed primarily using Rust nightly, together with assembly and some C code.

The repository contains build scripts for the supported architectures. Typical development tools include:

- Rust nightly and `rust-src`.
- Cargo.
- NASM.
- GNU linker.
- GRUB utilities.
- Xorriso.
- Mtools and DOS filesystem utilities.
- QEMU.

Build commands and dependency instructions may change. Always check the current [`BUILD.md`](https://github.com/SypherOne-WAIC/perfix/blob/main/BUILD.md) before building.

The repository includes scripts such as:

```bash
bash tools/build-iso.sh
bash tools/build-iso-amd64.sh
bash tools/build-iso-aarch64.sh
bash tools/test-all-arch.sh
```

Not every build or test script is necessarily applicable to every development environment.

### Contributing

Contributions are welcome, including bug fixes, drivers, applications, documentation, and testing.

Please read the **[Contributing Guide](https://github.com/SypherOne-WAIC/perfix/blob/main/CONTRIBUTING.md)** before submitting changes. It describes the development workflow, coding guidelines, testing expectations, and pull request process.

## Project Status

Perfix is actively developed and should be considered experimental software.

Features, hardware support, and system interfaces may change between releases. Some components may be incomplete or available only on selected architectures.

For the latest changes and release-specific information, see:

- [Latest Releases](https://github.com/SypherOne-WAIC/perfix/releases)
- [GitHub Issues](https://github.com/SypherOne-WAIC/perfix/issues)
- [Source Code](https://github.com/SypherOne-WAIC/perfix)

## Explore the Wiki

Suggested pages for this Wiki include:

- **Installation** — installing Perfix on a virtual machine or supported hardware.
- **Building Perfix** — setting up the development environment and building ISO images.
- **PDesk** — desktop environment overview and customization.
- **PDesk SDK** — developing third-party desktop applications.
- **PFPak** — package management and package creation.
- **Networking** — network configuration and supported adapters.
- **Hardware Compatibility** — known working hardware and limitations.
- **Bug Reports** — how to report bugs and provide useful diagnostic information.
- **Contributing** — how to contribute code, documentation, drivers, and tests.

---

Perfix is a community-driven experimental project. Contributions, testing, and clear bug reports help make it better.


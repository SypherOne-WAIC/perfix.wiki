<h1><span>Welcome to the Perfix Wiki</span></h1><p><strong><span>Perfix</span></strong><span> is an experimental operating system written primarily in Rust. It is designed around a lightweight kernel, a graphical desktop environment, and a unified software ecosystem.</span></p><p><span>The project targets three architectures: </span><strong><span>i386</span></strong><span>, </span><strong><span>amd64</span></strong><span>, and </span><strong><span>aarch64</span></strong><span>. All three ports share the same general user experience, including the Perfix shell, PDesk desktop environment, and PFPak package manager.</span></p><p><span>Perfix is free and open-source software distributed under the </span><strong><span>GNU General Public License v3.0 (GPL-3.0)</span></strong><span>.</span></p><ul><li><p><strong><span>Source code:</span></strong><span> </span><a href="https://github.com/SypherOne-WAIC/perfix"><span>GitHub Repository</span></a></p></li><li><p><strong><span>License:</span></strong><span> </span><a href="https://github.com/SypherOne-WAIC/perfix/blob/main/LICENSE"><span>GNU GPL v3.0</span></a></p></li><li><p><strong><span>Build instructions:</span></strong><span> </span><a href="https://github.com/SypherOne-WAIC/perfix/blob/main/BUILD.md"><span>BUILD.md</span></a></p></li><li><p><strong><span>Current development version:</span></strong><span> 0.4.1</span></p></li></ul><div><hr></div><h2><span>Project Overview</span></h2><p><span>Perfix is built with a focus on lightweight operation, architectural portability, and a consistent user experience.</span></p><p><span>The system uses Rust without the standard library (</span><code><span>no_std</span></code><span>) for its kernel and includes low-level assembly code for architecture-specific operations and bootstrapping.</span></p><p><span>The project currently supports three architectures:</span></p>
Architecture | Description | Status
-- | -- | --
i386 | 32-bit x86 systems, with a focus on older PCs | Main supported port
amd64 | 64-bit x86 systems | Supported
aarch64 | 64-bit ARM systems | Experimental

<p><span>The i386 port is intended to work on older hardware, while amd64 targets modern x86-64 computers. The aarch64 port primarily targets the QEMU </span><code><span>virt</span></code><span> machine and is not yet intended for general real-hardware use.</span></p><h2><span>Main Components</span></h2><h3><span>Perfix Kernel</span></h3><p><span>The kernel provides the fundamental functionality of the operating system, including:</span></p><ul><li><p><span>Memory management and paging.</span></p></li><li><p><span>CPU and interrupt handling.</span></p></li><li><p><span>Hardware detection through PCI.</span></p></li><li><p><span>Storage and filesystem support.</span></p></li><li><p><span>USB, audio, and network drivers.</span></p></li><li><p><span>TCP/IP networking and DNS.</span></p></li><li><p><span>HTTP and TLS 1.3 support.</span></p></li><li><p><span>ELF executable loading.</span></p></li><li><p><span>System calls and user account management.</span></p></li></ul><p><span>The kernel is implemented in Rust, with assembly used where necessary.</span></p><h3><span>PDesk</span></h3><p><strong><span>PDesk</span></strong><span> is the graphical desktop environment included with Perfix.</span></p><p><span>It provides a window-based interface with a desktop, application launcher, dock, and multiple built-in applications.</span></p><p><span>Included applications include:</span></p><ul><li><p><strong><span>pterm</span></strong><span> — graphical terminal.</span></p></li><li><p><strong><span>Perfbrowse</span></strong><span> — graphical web browser.</span></p></li><li><p><strong><span>fmgr</span></strong><span> — file manager.</span></p></li><li><p><strong><span>pview</span></strong><span> — image viewer.</span></p></li><li><p><strong><span>Paint</span></strong><span> — bitmap drawing application.</span></p></li><li><p><strong><span>tedit</span></strong><span> — text editor.</span></p></li><li><p><strong><span>pIRC</span></strong><span> — IRC client.</span></p></li><li><p><strong><span>PMusic</span></strong><span> — music player.</span></p></li><li><p><strong><span>Preferences</span></strong><span> — desktop and system settings.</span></p></li><li><p><strong><span>PFPak Store</span></strong><span> — graphical package manager interface.</span></p></li></ul><p><span>PDesk also supports third-party applications through the PDesk SDK.</span></p><h3><span>PFPak</span></h3><p><strong><span>PFPak</span></strong><span> is the native package manager of Perfix.</span></p><p><span>It handles package installation, removal, updates, dependencies, and repository management.</span></p><p><span>Packages use manifests describing their metadata, dependencies, and installed files. Repository layouts support architecture-specific packages.</span></p><p><span>The graphical PFPak Store provides a visual interface for browsing and managing available applications.</span></p><h3><span>PLibc</span></h3><p><strong><span>PLibc</span></strong><span> is the Perfix Standard C Library.</span></p><p><span>It provides C headers and library functionality for applications targeting Perfix. It is used alongside the Rust-based kernel and supports native C application development.</span></p><h3><span>Networking</span></h3><p><span>Perfix includes a networking stack with support for:</span></p><ul><li><p><span>Ethernet through RTL8139 and Intel E1000 drivers.</span></p></li><li><p><span>DHCP and DNS.</span></p></li><li><p><span>TCP and UDP.</span></p></li><li><p><span>HTTP and HTTPS.</span></p></li><li><p><span>TLS 1.3 with certificate validation.</span></p></li></ul><p><span>The networking stack is also used by applications such as Perfbrowse and PFPak.</span></p><div><hr></div><h2><span>Filesystems and Storage</span></h2><p><span>Perfix includes support for multiple storage devices and filesystems.</span></p><p><span>Current components include:</span></p><ul><li><p><span>IDE/ATA storage.</span></p></li><li><p><span>SATA through AHCI.</span></p></li><li><p><span>Virtio block devices on the AArch64 port.</span></p></li><li><p><span>MBR partition tables.</span></p></li><li><p><span>ext4.</span></p></li><li><p><span>exFAT.</span></p></li></ul><p><span>Filesystem capabilities and write support depend on the implementation and architecture. In particular, ext4 write operations have feature restrictions; not every ext4 configuration is safe for read-write mounting.</span></p><p><span>The installer currently targets MBR-partitioned disks and ext4 installations. Formatting a partition destroys its existing contents.</span></p><div><hr></div><h2><span>Hardware Support</span></h2><p><span>Perfix contains drivers for a range of hardware interfaces:</span></p><ul><li><p><span>PS/2 keyboards and mice.</span></p></li><li><p><span>USB keyboards and mice through UHCI, OHCI, EHCI, and xHCI.</span></p></li><li><p><span>USB mass-storage devices.</span></p></li><li><p><span>RTL8139 and Intel E1000 Ethernet controllers.</span></p></li><li><p><span>Intel AC'97 audio devices.</span></p></li><li><p><span>IDE and AHCI storage controllers.</span></p></li><li><p><span>Virtio devices on supported virtual platforms.</span></p></li></ul><p><span>Hardware compatibility is not guaranteed. Some devices may be detected without having a functional driver.</span></p><p><span>The QEMU emulator is the primary recommended environment for testing Perfix. Real hardware compatibility should be verified separately.</span></p><div><hr></div><h2><span>Development and Building</span></h2><p><span>Perfix is developed using Rust nightly and architecture-specific build configurations.</span></p><p><span>The repository includes scripts for building each architecture:</span></p><pre><code><span>bash tools/build-iso.sh
bash tools/build-iso-amd64.sh
bash tools/build-iso-aarch64.sh</span></code></pre><p><span>The project also provides an all-architecture build and smoke-test script:</span></p><pre><code><span>bash tools/test-all-arch.sh</span></code></pre><p><span>For detailed dependencies, configuration, and build instructions, see </span><a href="https://github.com/SypherOne-WAIC/perfix/blob/main/BUILD.md"><span>BUILD.md</span></a><span>.</span></p><div><hr></div><h2><span>Project Status</span></h2><p><span>Perfix is an experimental operating system under active development. Features, hardware support, and internal interfaces may change between versions.</span></p><p><span>It is not currently intended as a fully compatible replacement for mainstream desktop operating systems.</span></p><p><span>Before installing Perfix on physical hardware, test it in QEMU or on a machine that does not contain important data. Always keep backups when experimenting with disks and filesystems.</span></p><div><hr></div><h2><span>Explore the Wiki</span></h2><p><span>Suggested documentation sections:</span></p><ul><li><p><strong><span>Getting Started</span></strong><span> — downloading, booting, and installing Perfix.</span></p></li><li><p><strong><span>Architecture Overview</span></strong><span> — differences between i386, amd64, and aarch64.</span></p></li><li><p><strong><span>PDesk</span></strong><span> — desktop environment and built-in applications.</span></p></li><li><p><strong><span>PFPak</span></strong><span> — package management and repositories.</span></p></li><li><p><strong><span>PDesk SDK</span></strong><span> — creating third-party desktop applications.</span></p></li><li><p><strong><span>Kernel Development</span></strong><span> — kernel structure, system calls, and drivers.</span></p></li><li><p><strong><span>Filesystem Support</span></strong><span> — supported filesystems and storage devices.</span></p></li><li><p><strong><span>Building from Source</span></strong><span> — development environment and build scripts.</span></p></li><li><p><strong><span>Troubleshooting</span></strong><span> — known limitations and common problems.</span></p></li></ul><p><span>For the latest source code and development updates, visit the </span><a href="https://github.com/SypherOne-WAIC/perfix"><span>Perfix GitHub repository</span></a><span>.</span></p># Welcome to the Perfix Wiki

**Perfix** is an experimental operating system written primarily in Rust. It is designed around a lightweight kernel, a graphical desktop environment, and a unified software ecosystem.

The project targets three architectures: **i386**, **amd64**, and **aarch64**. All three ports share the same general user experience, including the Perfix shell, PDesk desktop environment, and PFPak package manager.

Perfix is free and open-source software distributed under the **GNU General Public License v3.0 (GPL-3.0)**.

- **Source code:** [[GitHub Repository](https://github.com/SypherOne-WAIC/perfix)](https://github.com/SypherOne-WAIC/perfix)
- **License:** [[GNU GPL v3.0](https://github.com/SypherOne-WAIC/perfix/blob/main/LICENSE)](https://github.com/SypherOne-WAIC/perfix/blob/main/LICENSE)
- **Build instructions:** [[BUILD.md](https://github.com/SypherOne-WAIC/perfix/blob/main/BUILD.md)](https://github.com/SypherOne-WAIC/perfix/blob/main/BUILD.md)
- **Current development version:** 0.4.1

---

## Project Overview

Perfix is built with a focus on lightweight operation, architectural portability, and a consistent user experience.

The system uses Rust without the standard library (`no_std`) for its kernel and includes low-level assembly code for architecture-specific operations and bootstrapping.

The project currently supports three architectures:

| Architecture | Description | Status |
|---|---|---|
| i386 | 32-bit x86 systems, with a focus on older PCs | Main supported port |
| amd64 | 64-bit x86 systems | Supported |
| aarch64 | 64-bit ARM systems | Experimental |

The i386 port is intended to work on older hardware, while amd64 targets modern x86-64 computers. The aarch64 port primarily targets the QEMU `virt` machine and is not yet intended for general real-hardware use.

## Main Components

### Perfix Kernel

The kernel provides the fundamental functionality of the operating system, including:

- Memory management and paging.
- CPU and interrupt handling.
- Hardware detection through PCI.
- Storage and filesystem support.
- USB, audio, and network drivers.
- TCP/IP networking and DNS.
- HTTP and TLS 1.3 support.
- ELF executable loading.
- System calls and user account management.

The kernel is implemented in Rust, with assembly used where necessary.

### PDesk

**PDesk** is the graphical desktop environment included with Perfix.

It provides a window-based interface with a desktop, application launcher, dock, and multiple built-in applications.

Included applications include:

- **pterm** — graphical terminal.
- **Perfbrowse** — graphical web browser.
- **fmgr** — file manager.
- **pview** — image viewer.
- **Paint** — bitmap drawing application.
- **tedit** — text editor.
- **pIRC** — IRC client.
- **PMusic** — music player.
- **Preferences** — desktop and system settings.
- **PFPak Store** — graphical package manager interface.

PDesk also supports third-party applications through the PDesk SDK.

### PFPak

**PFPak** is the native package manager of Perfix.

It handles package installation, removal, updates, dependencies, and repository management.

Packages use manifests describing their metadata, dependencies, and installed files. Repository layouts support architecture-specific packages.

The graphical PFPak Store provides a visual interface for browsing and managing available applications.

### PLibc

**PLibc** is the Perfix Standard C Library.

It provides C headers and library functionality for applications targeting Perfix. It is used alongside the Rust-based kernel and supports native C application development.

### Networking

Perfix includes a networking stack with support for:

- Ethernet through RTL8139 and Intel E1000 drivers.
- DHCP and DNS.
- TCP and UDP.
- HTTP and HTTPS.
- TLS 1.3 with certificate validation.

The networking stack is also used by applications such as Perfbrowse and PFPak.

---

## Filesystems and Storage

Perfix includes support for multiple storage devices and filesystems.

Current components include:

- IDE/ATA storage.
- SATA through AHCI.
- Virtio block devices on the AArch64 port.
- MBR partition tables.
- ext4.
- exFAT.

Filesystem capabilities and write support depend on the implementation and architecture. In particular, ext4 write operations have feature restrictions; not every ext4 configuration is safe for read-write mounting.

The installer currently targets MBR-partitioned disks and ext4 installations. Formatting a partition destroys its existing contents.

---

## Hardware Support

Perfix contains drivers for a range of hardware interfaces:

- PS/2 keyboards and mice.
- USB keyboards and mice through UHCI, OHCI, EHCI, and xHCI.
- USB mass-storage devices.
- RTL8139 and Intel E1000 Ethernet controllers.
- Intel AC'97 audio devices.
- IDE and AHCI storage controllers.
- Virtio devices on supported virtual platforms.

Hardware compatibility is not guaranteed. Some devices may be detected without having a functional driver.

The QEMU emulator is the primary recommended environment for testing Perfix. Real hardware compatibility should be verified separately.

---

## Development and Building

Perfix is developed using Rust nightly and architecture-specific build configurations.

The repository includes scripts for building each architecture:

```bash
bash tools/build-iso.sh
bash tools/build-iso-amd64.sh
bash tools/build-iso-aarch64.sh
```

The project also provides an all-architecture build and smoke-test script:

```bash
bash tools/test-all-arch.sh
```

For detailed dependencies, configuration, and build instructions, see [[BUILD.md](https://github.com/SypherOne-WAIC/perfix/blob/main/BUILD.md)](https://github.com/SypherOne-WAIC/perfix/blob/main/BUILD.md).

---

## Project Status

Perfix is an experimental operating system under active development. Features, hardware support, and internal interfaces may change between versions.

It is not currently intended as a fully compatible replacement for mainstream desktop operating systems.

Before installing Perfix on physical hardware, test it in QEMU or on a machine that does not contain important data. Always keep backups when experimenting with disks and filesystems.

---

## Explore the Wiki

Suggested documentation sections:

- **Getting Started** — downloading, booting, and installing Perfix.
- **Architecture Overview** — differences between i386, amd64, and aarch64.
- **PDesk** — desktop environment and built-in applications.
- **PFPak** — package management and repositories.
- **PDesk SDK** — creating third-party desktop applications.
- **Kernel Development** — kernel structure, system calls, and drivers.
- **Filesystem Support** — supported filesystems and storage devices.
- **Building from Source** — development environment and build scripts.
- **Troubleshooting** — known limitations and common problems.

For the latest source code and development updates, visit the [[Perfix GitHub repository](https://github.com/SypherOne-WAIC/perfix)](https://github.com/SypherOne-WAIC/perfix).
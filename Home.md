
# ATL2S SQUARE

**The 32-bit, legacy-BIOS edition of the ATL2S operating-system family.**

ATL2S SQUARE is a freestanding operating system targeting classic x86 PCs and the i386 architecture. It is built around a custom BIOS boot chain, a 32-bit protected-mode kernel, a command shell, keyboard and ATA storage support, and the shared ATL2S system formats.

SQUARE is the classic-PC counterpart to [ATL2S HYPER](https://github.com/painispainyeah/ATL2S-HYPER), the 64-bit UEFI edition.

**Development status:** `0.2.0-dev`

Experimental and actively under development.

---

## Wiki Documentation

| Section | Description |
|---|---|
| [System Architecture](https://github.com/painispainyeah/ATL2S-SQUARE/wiki/Kernel) | Kernel architecture, protected mode, and system structure. |
| [BIOS Bootloader](https://github.com/painispainyeah/ATL2S-SQUARE/wiki/Bootloader) | The two-stage BIOS boot process and kernel loading. |
| [Storage and Shell](https://github.com/painispainyeah/ATL2S-SQUARE/wiki/Storage-and-Shell) | A2FS integration, ATA storage, and shell commands. |
| [Development](https://github.com/painispainyeah/ATL2S-SQUARE/wiki/Development) | Building, testing, and contributing to SQUARE. |

---

## Technical Specifications

| Component | Specification |
|---|---|
| Architecture | 32-bit x86 (i386) |
| Boot environment | Legacy BIOS |
| Kernel | Freestanding C++ and NASM Assembly |
| Executable format | A2EX planned |
| Filesystem | A2FS 1.0 |
| Storage interface | ATA PIO |
| Input | PS/2 Keyboard |
| Display | VGA Text Mode |
| Boot protocol | A2BP |
| License | GNU GPL-3.0 |

---

## Core Components

### BIOS Bootloader

SQUARE uses a custom two-stage BIOS bootloader.

The first stage loads the second stage through BIOS disk services. The second stage loads the flat kernel image, enables the A20 line, configures the Global Descriptor Table, enters 32-bit protected mode, and transfers control to the kernel.

### Kernel

The SQUARE kernel is a freestanding 32-bit C++ kernel with an Assembly entry point.

Current functionality includes:
- Protected-mode execution.
- Kernel stack initialization.
- VGA text-mode output.
- Boot information handoff through A2BP.
- Initial ATA PIO storage support.
- PS/2 keyboard input.

### A2FS

A2FS is the native filesystem format designed for the ATL2S family.

SQUARE contains A2FS on-disk code, host-side utilities, and an in-progress kernel filesystem driver.

Version 1.0 uses 4096-byte blocks, inode-based files and directories, hybrid extent allocation, and CRC32C superblock checksums.

[Read the A2FS 1.0 specification](https://github.com/painispainyeah/ATL2S-SQUARE/blob/main/formats/A2FS/A2FS-1.0-DRAFT.md).

### A2EX

A2EX is the executable format intended for native ATL2S applications.

SQUARE does not yet implement an A2EX userspace loader. Its current bootloader loads the kernel as a flat binary.

### A2BP

The ATL2S Boot Protocol defines the information passed from an ATL2S bootloader to its kernel.

SQUARE uses A2BP to provide platform and boot-mode information to the kernel.

[Read the A2BP specification](https://github.com/painispainyeah/ATL2S-SQUARE/blob/main/documentation/A2BP-BOOT-PROTOCOL.md).

---

## The ATL2S Family

ATL2S is designed as a family of operating-system editions sharing common concepts and system formats.

| Edition | Architecture | Boot Environment |
|---|---|---|
| [ATL2S HYPER](https://github.com/painispainyeah/ATL2S-HYPER) | x86-64 | UEFI |
| ATL2S SQUARE | i386 | Legacy BIOS |
| [ATL2S Shared Tools](https://github.com/painispainyeah/ATL2S-Shared-Tools) | Host-side utilities | Cross-platform |

Although the editions share formats and design principles, their bootloaders and architecture-specific kernel implementations are independent.

---

## Source Code and Development

- [ATL2S-SQUARE Repository](https://github.com/painispainyeah/ATL2S-SQUARE)
- [Issue Tracker](https://github.com/painispainyeah/ATL2S-SQUARE/issues)
- [ATL2S HYPER](https://github.com/painispainyeah/ATL2S-HYPER)
- [ATL2S Shared Tools](https://github.com/painispainyeah/ATL2S-Shared-Tools)

---

**ATL2S SQUARE · i386 · Legacy BIOS · C++ / NASM Assembly · 0.2.0-dev**

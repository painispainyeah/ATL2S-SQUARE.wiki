# ATL2S SQUARE

**The 32-bit i386, legacy-BIOS edition of the ATL2S operating-system family.**

SQUARE is a freestanding operating system for classic x86 PCs. It boots through a custom two-stage BIOS loader, enters 32-bit protected mode, and starts an i386 kernel with a VGA text console, PS/2 keyboard input, ATA PIO storage, a kernel shell, and an initial Ring 3 application environment.

> **Status:** 0.2.0-dev · Experimental development system. Not production-ready.

## What is implemented

- Two-stage BIOS boot chain using BIOS INT 13h CHS reads.
- Flat 32-bit kernel linked at physical address `0x10000`.
- VGA text console and PS/2 keyboard input.
- GDT, IDT, exception stubs, paging, and Ring 3 transition.
- Initial ELF32/i386 `ET_EXEC` loader.
- A2EX 1.0 package validation for architecture ID 1 (i386).
- `int 0x80` syscall interface.
- ATA PIO block-device support and an A2FS kernel driver.
- Interactive shell with filesystem operations and A2EX launching.
- Host-side A2FS formatter and inspector.

SQUARE does **not** use HYPER's UEFI bootloader, GOP framebuffer, x86-64 kernel, or x86-64 syscall ABI.

## Start here

1. Read [Build and Boot](Build-and-Boot).
2. Read [Bootloader and Kernel](Bootloader-and-Kernel) for the boot contract.
3. Read [Shell and Commands](Shell-and-Commands) for the interactive environment.
4. Read [Ring 3 and A2EX](Ring-3-and-A2EX) before building applications.
5. Read [Storage and A2FS](Storage-and-A2FS) before modifying disk images.

## ATL2S editions

| Edition | Architecture | Firmware | Display |
|---|---|---|---|
| SQUARE | i386, 32-bit | Legacy BIOS | VGA text mode |
| [HYPER](https://github.com/painispainyeah/ATL2S-HYPER) | x86-64, 64-bit | UEFI | GOP framebuffer |

The editions share ATL2S format conventions, including A2BP, A2FS, and A2EX. Their bootloaders, kernel architecture code, userspace ABIs, and application binaries are separate.

## Source of truth

The current implementation is in the [ATL2S-SQUARE repository](https://github.com/painispainyeah/ATL2S-SQUARE). The Makefile determines which source files are actually linked into the kernel. A source file existing in the tree does not automatically make it part of the build.

Key implementation files:

- `bootloader/boot1.asm`, `bootloader/stage2.asm`
- `kernel/arch/i386/`
- `kernel/arch/i386/elf32.cpp`
- `kernel/drivers/storage/`
- `system/shell/shell.cpp`
- `formats/A2FS/`

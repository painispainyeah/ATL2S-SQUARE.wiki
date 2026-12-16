# Bootloader and Kernel

## Disk layout

The Makefile builds a 1.44 MiB raw floppy-style image:

| Image location | Contents |
|---|---|
| Sector 0 | 512-byte first-stage boot sector |
| Sectors 1–8 | 4096-byte second-stage loader |
| Sector 9 onward | Flat kernel image |

The maximum kernel size is 448 KiB (896 sectors).

## Stage one

`bootloader/boot1.asm` is a 16-bit boot sector loaded by BIOS at `0x7C00`.

It initializes real-mode segments and stack, saves the BIOS boot drive number, and uses INT 13h CHS reads to load the second stage at physical address `0x8000`. The boot sector ends with signature `0xAA55`.

## Stage two

`bootloader/stage2.asm`:

1. Queries BIOS disk geometry.
2. Reads the kernel sector-by-sector using CHS, starting at image LBA 9.
3. Loads the flat kernel at physical address `0x10000`.
4. Enables A20 through port `0x92`.
5. Loads a GDT and enables protected mode.
6. Installs flat data selectors and a kernel stack.
7. Passes the A2BP signature in `EAX`, the boot-info pointer in `EBX`, and jumps to `0x10000`.

The loader relies on BIOS CHS geometry. It is not an LBA-extension loader or a general-purpose boot manager.

## Kernel entry

`kernel/arch/entry.asm` is the 32-bit assembly entry point. The kernel is linked as a flat binary at physical address `0x10000`.

At entry:

- `EAX` contains `0x54423241` (`A2BT`).
- `EBX` points to the packed A2BP boot-information block.
- The CPU is already in 32-bit protected mode.
- VGA text memory is available at `0xB8000`.

The entry code disables interrupts, establishes the kernel stack, preserves the boot-info pointer, initializes storage, and calls `kernel_main`.

Unlike HYPER's entry code, SQUARE's current entry path does not perform the same A2BP field validation before subsystem initialization.

## Architecture components

| Component | Responsibility |
|---|---|
| `kernel/arch/i386/gdt.cpp`, `gdt.S` | Kernel/user descriptors and TSS |
| `kernel/arch/i386/idt.cpp` | Interrupt descriptor table and exception dispatch |
| `kernel/arch/i386/interrupts.S` | Exception and syscall entry stubs |
| `kernel/arch/i386/paging.cpp` | Initial page directory and user mappings |
| `kernel/arch/i386/syscall.cpp` | Ring 3 syscall dispatcher |
| `kernel/arch/i386/elf32.cpp` | ELF32 and A2EX loader |
| `kernel/core/` | Kernel main routine and VGA console |

## A2BP handoff

The packed A2BP v1 structure is 72 bytes. SQUARE identifies itself as platform 1 and boot mode 0 (BIOS). It reports the VGA text framebuffer at `0xB8000`, 80 columns, 25 rows, and a 160-byte row pitch. It does not currently provide a firmware memory map.

See the A2BP structure in `kernel/include/atl2s/boot_info.hpp` and the shared boot-protocol notes in the repository documentation.

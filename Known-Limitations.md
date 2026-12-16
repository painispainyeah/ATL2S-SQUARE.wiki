# Known Limitations

This page records boundaries visible in the current source. It is not a promise that every listed item is the only limitation.

## Boot and platform

- Legacy BIOS only; no UEFI boot path.
- BIOS CHS reads are used by the second stage.
- The flat kernel image is limited to 448 KiB.
- No firmware memory map is handed to the kernel.
- The documented target is QEMU/classic i386-compatible hardware; broad physical compatibility is not established.

## Kernel and userspace

- No scheduler or complete process model.
- Initial Ring 3 environment uses a fixed 2 MiB user image and 64 KiB stack.
- No independent per-process virtual address spaces are documented.
- Syscall ABI is experimental.
- Applications must be static ELF32/i386 executables packaged as A2EX architecture 1.
- No dynamic linker, external ELF interpreter, libc, or hosted C++ runtime.

## Storage

- ATA PIO target is the primary IDE master.
- No general partition discovery.
- No FAT32 driver.
- A2FS 1.0 is a draft and has no journal.
- Kernel A2FS support is narrower than the full format design, particularly for multiple extents and extent trees.
- No general-purpose filesystem checker/recovery tool is provided.

## Documentation/code discrepancies to keep in mind

- SQUARE does have an i386 A2EX loader and Ring 3 path. Older README/documentation statements saying it cannot execute A2EX are stale.
- `system/shell/program_loader.cpp` is an obsolete HYPER/ELF64-oriented source file and is not in the current SQUARE Makefile. The active SQUARE loader is `kernel/arch/i386/elf32.cpp`.
- The shell help text says `cpy` supports 64 KiB, while the current shell allocates a 256 KiB copy buffer. Verify the exact implementation before relying on the help text.

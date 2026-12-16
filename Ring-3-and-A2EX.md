# Ring 3 and A2EX

SQUARE includes an initial 32-bit userspace environment. The implementation is real code, not merely a roadmap item.

## Memory layout

The current paging implementation creates:

| Region | Virtual address | Size |
|---|---:|---:|
| User executable image | `0x40000000` | 2 MiB |
| User stack | `0x40200000` | 64 KiB |

The initial kernel mapping identity-maps the first 4 MiB as supervisor-only. User image and stack pages are mapped separately with user permissions.

The current implementation is a single initial user address-space setup, not a complete process manager with independent address spaces, scheduling, or process isolation guarantees.

## ELF loader

`kernel/arch/i386/elf32.cpp` accepts a restricted executable:

- ELF32
- Little-endian
- `ET_EXEC`
- `EM_386`
- Valid program-header table
- Loadable `PT_LOAD` segments that fit in the 2 MiB user image
- Entry point inside an executable segment
- No `PT_DYNAMIC` or `PT_INTERP`

The loader clears the user image and stack, copies supported loadable segments, and enters Ring 3 through an iret-based transition.

## A2EX package

SQUARE uses A2EX architecture ID **1** (`I386`), ABI version 1, and the 64-byte A2EX 1.0 header. The package contains an ELF32 payload immediately after the header. Header and payload CRC32C values are checked by the kernel loader.

Build/package applications using the [Shared Tools SQUARE SDK](https://github.com/painispainyeah/ATL2S-Shared-Tools/tree/main/SDK/examples/SQUARE) and the shared `a2ex-pack` utility:

```bash
make -C formats/A2EX
formats/A2EX/build/a2ex-pack --arch square app.elf app.a2ex
```

The SQUARE shell's application buffer is 256 KiB. The executable's loadable segments must also fit in the 2 MiB user image.

## Syscall ABI

SQUARE uses `int $0x80`.

| Number | Operation | Arguments | Return |
|---:|---|---|---|
| 0 | Exit | `EBX = exit code` | Returns to shell |
| 1 | Write terminal | `EBX = buffer`, `ECX = byte length` | Bytes written |
| 2 | Read key | None | Key value |
| 3 | Read A2FS file | `EBX = path`, `ECX = output buffer`, `EDX = capacity` | Bytes read or negative error |
| 4 | Write A2FS file | `EBX = path`, `ECX = input buffer`, `EDX = byte length` | 0 or negative error |
| 5 | Clear console | None | 0 |

Pointers must remain within the current user mapping. The syscall implementation performs range checks for user buffers and paths.

Unlike HYPER's current keyboard syscall, SQUARE's key-read syscall does not implement a Ctrl+C process-abort shortcut.

## SDK

The Shared Tools repository contains SQUARE `hello` and `editor` examples plus a host-side `a2cc-square.sh` compilation driver. The driver invokes the host GNU compiler/linker in freestanding i386 mode; it is **not** a self-hosted i386 port of the original HYPER A2CC compiler.

See the [SQUARE SDK guide](https://github.com/painispainyeah/ATL2S-Shared-Tools/blob/main/documentation/SQUARE-SDK.md).

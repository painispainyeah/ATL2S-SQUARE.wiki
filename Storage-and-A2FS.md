# Storage and A2FS

## Storage path

The current storage stack is:

1. ATA PIO driver.
2. Block-device abstraction.
3. A2FS kernel driver.
4. Shell filesystem commands.

`initialize_storage()` attempts to initialize the primary IDE master. It does not perform partition discovery or automatically mount a filesystem. The shell's `a2fs mount` command obtains the available ATA block device and attempts to mount A2FS from it.

Do not assume support for AHCI, NVMe, USB storage, arbitrary SATA controllers, or general partition-table discovery.

## A2FS format

A2FS is the native ATL2S filesystem, not FAT32. The current 1.0 draft specifies:

- 4096-byte blocks.
- Little-endian on-disk integers.
- 64-bit physical block addresses.
- 128-byte inode records.
- Two inline extents per inode, with a proposed external extent-tree design.
- UTF-8, case-preserving names up to 255 bytes.
- Primary and backup superblocks with CRC32C.
- No journal in version 1.0.

## Current implementation limits

The on-disk format draft describes more than the current kernel driver fully supports. The present kernel file read/write paths reject files with multiple extents; directory handling is also constrained to a single inline extent/block in important operations. The external extent-tree design is not a claim of fully implemented kernel support.

CRC32C is implemented for the superblock copies in the prototype. Do not assume every metadata block currently has its own checksum.

The driver marks a writable volume dirty on mount and marks it clean on successful unmount. This is not transactional crash safety. There is no journal, and a power loss or forced reset during a metadata update can leave the volume inconsistent.

## Shell operations

- `ls`, `cd`, `pwd`
- `mkdir`, `rmdir`, `rmfil`
- `read`, `write`, `cpy`
- `a2fs mount`, `a2fs unmount`

Filesystem operations require a mounted volume.

## Host utilities

Build SQUARE's host-side tools from the SQUARE checkout:

```bash
make -C formats/A2FS
```

The formatter and inspector are useful for disposable test images. Always keep a backup before using mutating utilities or testing kernel writes.

## FAT32

FAT32 is a separate planned filesystem driver. It is not the A2FS on-disk format and is not implemented by the current SQUARE storage stack.

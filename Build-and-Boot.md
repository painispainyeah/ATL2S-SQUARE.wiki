# Build and Boot

## Build environment

The SQUARE Makefile targets a Linux host with:

- GNU Make
- GCC/G++ with 32-bit compilation support
- GNU Binutils with i386 ELF support
- NASM
- QEMU system emulator for i386

Debian/Ubuntu packages:

```bash
sudo apt update
sudo apt install build-essential gcc-multilib g++-multilib \
  binutils nasm qemu-system-x86
```

## Clone and compile

```bash
git clone https://github.com/painispainyeah/ATL2S-SQUARE.git
cd ATL2S-SQUARE

make clean
make -j"$(nproc)"
```

The default build creates the boot image and builds the A2FS host utilities.

Main image outputs:

```text
build/
├── boot1.bin
├── stage2.bin
├── kernel.bin
└── SQUARE.img
```

The raw boot image is 1.44 MiB. The kernel is limited to 448 KiB by the current loader/build contract.

## A2FS test disk

The kernel's storage initialization targets the primary IDE master. The `make run` recipe attaches an A2FS data image as IDE unit 0 and the SQUARE boot image as unit 1.

Build the host utilities:

```bash
make -C formats/A2FS
```

Use the formatter's own help/output to confirm its current invocation and create a disposable test image at:

```text
build/A2FS.img
```

Do not use an important disk image for early filesystem testing.

## Run

```bash
make run
```

The current QEMU recipe expects `build/A2FS.img` to exist. It attaches that image as the primary IDE master and `build/SQUARE.img` as the boot disk on the same IDE channel.

## Clean

```bash
make clean
```

This removes the SQUARE build directory and the A2FS host-tool build directory. Back up any test image stored under `build/` first.

## Build assumptions

The kernel is compiled freestanding for `-m32 -march=i386`. Exceptions, RTTI, stack protector, PIC/PIE, compiler builtins, and the hosted standard library are disabled. Kernel code must not assume a normal hosted C/C++ runtime.

# Shell and Commands

The SQUARE shell is compiled into the kernel. It is not a separate Ring 3 process. It reads keyboard input and calls the console, A2FS, copy, deletion, and application-loading routines directly.

## Limits

- Input line buffer: 256 bytes.
- File read buffer: 4096 bytes.
- Application buffer: 256 KiB.
- Copy buffer: 256 KiB in the current shell source.
- Paths are bounded by fixed-size buffers.

The compiled help text still describes `cpy` as limited to 64 KiB, while the current shell allocates a 256 KiB copy buffer. Treat this as a help-text discrepancy and verify behavior against the exact revision.

## Commands

| Command | Purpose |
|---|---|
| `help` | Show commands |
| `about` | Show edition information |
| `version` | Show version |
| `clear` | Clear the VGA console |
| `echo TEXT` | Print text |
| `pwd` | Show current directory |
| `ls [PATH]` | List a directory |
| `cd [PATH]` | Change directory; no argument returns to `/` |
| `mkdir PATH` | Create a directory |
| `rmdir PATH` | Remove a directory; the implementation supports a confirmation flow for non-empty trees |
| `rmfil PATH` | Remove a file |
| `read PATH` | Read and print a file, up to the shell's 4096-byte buffer |
| `write PATH TEXT` | Create or overwrite a file with the remaining command text |
| `cpy SOURCE DEST` | Copy a file |
| `a2fs` | Show filesystem status |
| `a2fs mount` | Mount A2FS from the available ATA block device |
| `a2fs unmount` | Unmount A2FS |
| `./PROGRAM.a2ex` | Run an i386 A2EX application |
| `halt` | Halt the system |
| `reboot` | Request a reboot through the edition callback |

Filesystem commands require A2FS to be mounted.

## Application lookup

The shell supports explicit application paths and a named-application convention. The current source resolves a simple application name to:

```text
/src/NAME/NAME.a2ex
```

An explicit path can be supplied as `./program.a2ex`, an absolute path, or a filename ending in `.a2ex`.

The executable must be an i386 A2EX package. HYPER x86-64 packages are incompatible.

## Parser behavior

The shell uses a small whitespace-based parser. It does not provide shell quoting, pipes, environment variables, command chaining, or a general scripting language. `write` treats the remainder of the command line as text, so it is not a binary-file editor.

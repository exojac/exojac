---
description: exojac cc and c++, the C and C++ compilers exojac carries, and the other tools (clang, ar, the LLD linkers, objcopy) - compiling for any target from any machine, the targets and their C libraries, and using them from build systems.
keywords: exojac cc, C toolchain, C compiler, C++ compiler, clang, libc++, glibc, musl, mingw-w64, -target
---
# C and C++

`exojac cc` and `exojac c++` compile and link C and C++ for any of exojac's targets, from any
machine exojac runs on, with nothing else installed. Clang and LLD are inside exojac, and so
are each target's C library headers and a prebuilt C and C++ runtime (the toolchain's `lib/`,
which the one file carries). The command line is Clang's.

```sh
exojac cc hello.c -o hello                                  # this machine
exojac cc -target x86_64-linux-musl hello.c -o hello        # a static Linux program
exojac cc -target aarch64-linux-gnu.2.28 hello.c -o hello   # Linux, glibc 2.28 and later
exojac c++ -target x86_64-windows-gnu app.cpp -o app.exe    # Windows
exojac c++ -target aarch64-macos.15.0 app.cpp -o app        # macOS 15 and later
exojac cc -target wasm32-wasi hello.c -o hello.wasm         # WebAssembly, for WASI
```

These are the same compiler and linker `exojac build` uses for a program's [C modules](c-modules.md)
and its link. A program built with them is an ordinary native program for its target.

## Targets

| Target | C library | Notes |
|---|---|---|
| `x86_64-linux-musl`, `aarch64-linux-musl` | musl | Static executables |
| `x86_64-linux-gnu[.2.N]`, `aarch64-linux-gnu[.2.N]` | glibc | Dynamic, for glibc 2.N and later; 2.N from 2.17 (the default) to 2.44 |
| `x86_64-windows-gnu` | mingw-w64 with the Universal CRT | `-mwindows` for a GUI program, `-municode` for `wmain`, `-shared` for a DLL |
| `aarch64-macos[.N.M]`, `x86_64-macos[.N.M]` | libSystem | For macOS N.M and later; 14.0 is the default and the oldest |
| `wasm32-wasi` | wasi-libc | A WASI command module (preview 1), which any WASI runtime runs. C++ is compiled without exceptions |

- `-target` also takes LLVM triples (`x86_64-unknown-linux-gnu`, `x86_64-w64-mingw32`,
  `arm64-apple-macosx14.0`, `wasm32-wasip1`) and exojac's platform names (`linux-x86_64`).
- Without `-target`, `cc` compiles for this machine; on Linux that is glibc 2.17.
- A glibc version selects that release's headers and its link stubs: a function newer than the
  version asked for is not declared, and a program built for 2.17 references no symbol version
  newer than 2.17. It runs on that glibc and every later one.
- C++ uses LLVM's libc++, linked statically: the program needs no C++ runtime on the machine it
  runs on. `-std=c++23` with `<format>` and `<filesystem>` works on every target.
- C++ for `wasm32-wasi` is compiled with `-fno-exceptions`: a `throw` or a `try` is an error
  where it is written, and what the standard library would throw ends the program. Threads are
  not available there, so `std::thread` cannot start one.
- WebAssembly has no shared libraries. C for a module that something else links, a
  [wasm space](../apps/hosts.md#wasm) among them, is compiled with `-c` and archived with
  `exojac ar`: `exojac cc -target wasm32-wasi -c tally.c -o tally.o`, then
  `exojac ar rcs libtally.a tally.o`. What wasi-libc emulates and WASI lacks (signals, `mmap`,
  `getpid`, process clocks) is declared once the source asks for it, as wasi-libc's headers say:
  `-D_WASI_EMULATED_SIGNAL`, `-D_WASI_EMULATED_MMAN`, `-D_WASI_EMULATED_GETPID`,
  `-D_WASI_EMULATED_PROCESS_CLOCKS`.
- On macOS the toolchain carries stubs of libSystem and of the CoreFoundation, Foundation, Security
  and SystemConfiguration frameworks. For other frameworks, name an SDK to compile and link
  against: `-isysroot <sdk>`, or the `SDKROOT` environment variable. `SDKROOT` is taken by a
  [C module](c-modules.md)'s build and by the reading of its files too, so a module that uses
  another framework (`IOKit`) builds, and is read for its wires, where the variable is set.
  The linker reads macOS 27 SDK stubs containing both `arm64e` and `arm64e.x1` slices.
  Use `aarch64-macos` for an Apple silicon build.

| Message | Cause |
|---|---|
| `unsupported target '<t>': the architecture is x86_64, aarch64 or wasm32` | Another architecture |
| `unsupported target '<t>': the OS is linux, windows, macos or wasi` | Another system |
| `unsupported target '<t>': wasm32 is wasm32-wasi, and WASI is wasm32` | `wasm32` with another system, or WASI with another architecture |
| `WASI has no shared libraries; link a module, or archive the objects` | `-shared` for `wasm32-wasi` |
| `cannot use 'throw' with exceptions disabled` | C++ that throws, for `wasm32-wasi` |
| `the oldest glibc exojac cc targets is 2.17` | A glibc version before 2.17 |
| `glibc 2.N is not a glibc release exojac cc knows (2.17 to 2.44)` | A version past the newest |
| `the oldest macOS exojac cc targets is 14.0` | A macOS version before 14.0 |

## What links

- A program links its target's C library, start files and compiler runtime, which exojac carries, and libc++
  and its ABI library for C++ (with libunwind, except on macOS).
- `-l` naming a part of that runtime (`-lc`, `-lm`, `-lpthread`, `-lgcc`, `-lgcc_s`, `-lunwind`,
  `-lSystem`, `-lmingw32`, `-lmsvcrt`, ...) links the toolchain's piece of it, so a link with
  `-nodefaultlibs` that names its runtime libraries, as a Rust program's link does, works on every
  target.
- `--unwindlib=libunwind` links libunwind for a C program as well, and `--unwindlib=none` leaves it out
  of a C++ one.
- On Linux targets, `-gz=zlib` and `-Wl,--compress-debug-sections=zstd` compress the debug
  information.
- `-print-file-name=<file>` prints the path of that file of the target's runtime
  (`exojac cc -target x86_64-windows-gnu -print-file-name=crt2.o`), or the bare name when the
  runtime has none, as Clang does.

A shared library is built as Clang builds one: `-shared -fPIC` for Linux, `-shared` (or `-bundle`)
for macOS, `-shared` for a Windows DLL. That is how a CPython extension module or a Node addon is
built for exojac's own interpreters; see [Python](python.md) and [npm and Node](npm.md).

## The other tools

| Command | Runs |
|---|---|
| `exojac clang`, `exojac clang++` | Clang's driver, as it is, without exojac's target setup |
| `exojac ar`, `ranlib`, `dlltool`, `lib` | llvm-ar's tools |
| `exojac ld.lld`, `ld64.lld`, `lld-link`, `wasm-ld` | LLD, for each object format |
| `exojac objcopy --strip-debug\|--discard-all\|--strip-all <file>` | Strips one file in place |

Each takes its tool's own command line, `--help` included. They are there for build systems that
want them by name:

```sh
make CC="exojac cc" CXX="exojac c++" AR="exojac ar"
```

```sh
exojac cc -target aarch64-linux-gnu -O2 -c counter.c -o counter.o
exojac ar rcs libcounter.a counter.o
exojac ar t libcounter.a
exojac cc -target aarch64-linux-gnu main.c -L. -lcounter -o main
```

The headers and runtimes come from inside exojac: Clang reads the headers out of it as it
compiles, and the linker reads a target's runtime where exojac wrote it out in its store the first
time that target was linked. See [Building programs](../toolchain/build.md#how-the-runtime-is-found)
(`exojac docs build`).

## Recording what a build ran

A build system that is given exojac's tools can be asked what it ran. Where `EXOJAC_RECORD_TO`
names a file, each run of `exojac cc`, `c++`, `clang`, `ar` and the other tools above, and each
run of [`exojac cargo`](rust.md), appends one line to it, a JSON object:

```sh
EXOJAC_RECORD_TO=$PWD/runs.jsonl make CC="exojac cc" AR="exojac ar"
```

```text
{"tool": "cc", "cwd": "/work/counter", "args": ["-O2", "-c", "counter.c", "-o", "counter.o"], "inputs": ["counter.c"], "output": "counter.o"}
{"tool": "ar", "cwd": "/work/counter", "args": ["rcs", "libcounter.a", "counter.o"]}
{"tool": "cc", "cwd": "/work/counter", "args": ["main.c", "libcounter.a", "-o", "main"], "inputs": ["main.c", "libcounter.a"], "output": "main"}
```

| Key | What it holds |
|---|---|
| `tool` | The tool, by the name it was run by: `cc`, `c++`, `ar`, `ld.lld`, `cargo`, ... |
| `cwd` | The directory it was run in. The paths in the other keys are as they were written, from there |
| `args` | Its arguments, as given |
| `inputs`, `output` | For `cc` and `c++` alone: the files the command line names as inputs, sources, objects and libraries alike, and what `-o` names (`""` where there is no `-o`), as Clang's own option parser reads them |

- The variable is passed on, so a build that runs other builds (pip running a package's
  `setup.py`, cargo running a crate's build script) records every one into the same file.
- A record is of the run and not of its result: a compile that fails is recorded too.
- With the variable unset nothing is written.

## Differences from a system toolchain

- A system `cc` builds for the machine it is on, against that machine's C library. `exojac cc`
  builds for any target from any machine, against the C library and runtime it carries for that
  target, so a Linux program built on macOS needs no Linux system to link.
- The C++ standard library is always libc++, linked statically, not the system's libstdc++ or
  libc++ library.
- glibc is chosen by version (`.2.N`), not by the glibc installed where the program is built.

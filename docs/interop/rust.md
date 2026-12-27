---
description: The Rust toolchain exojac carries - exojac cargo, rustc and rustdoc, the Rust targets and how each links, another target's standard library on first use, C in a crate's build, and exojac build of a Cargo.toml.
keywords: Rust, Rust toolchain, Rust target, wasm32-wasip1, Rust standard library
---
# Rust

`exojac cargo`, `exojac rustc` and `exojac rustdoc` run Rust 1.100, for every target below, from
any machine exojac runs on, with nothing else installed. They are the same Rust that compiles a
program's [Rust modules](rust-modules.md), and share one LLVM with exojac.

```sh
exojac cargo build --release                                # this machine
exojac cargo build --target x86_64-unknown-linux-musl       # a static Linux program
exojac cargo build --target aarch64-apple-darwin            # macOS on Apple silicon
exojac rustc --target x86_64-pc-windows-gnullvm main.rs     # Windows
exojac rustc --target wasm32-wasip1 main.rs                 # WASI
exojac cargo test                                           # unit tests and doctests
```

Each takes its tool's own command line: `exojac cargo --help` is cargo's help, and
`exojac cargo` exits with cargo's own statuses (101 for an unknown command, 1 for a bad flag).
There is no rustfmt or Clippy: `exojac cargo fmt` and `exojac cargo clippy` are unknown commands.

## Targets

| Rust target | Linked by |
|---|---|
| `x86_64-unknown-linux-gnu`, `aarch64-unknown-linux-gnu` | [`exojac cc`](c-and-cpp.md) for glibc 2.17 and later |
| `x86_64-unknown-linux-musl`, `aarch64-unknown-linux-musl` | `exojac cc` for musl, static |
| `x86_64-apple-darwin`, `aarch64-apple-darwin` | `exojac cc` for macOS |
| `x86_64-pc-windows-gnullvm` | `exojac cc` for mingw-w64 with the Universal CRT (the Rust host on Windows) |
| `wasm32-wasip1` | LLD's `wasm-ld`, with the WASI C library exojac ships |

On macOS, a crate may link the system's libraries and frameworks (`#[link(name = "iconv")]`,
`#[link(name = "Foundation", kind = "framework")]`): the toolchain carries stubs of them, so a
build for macOS from any machine links.

## Another target's standard library

exojac carries the standard library of its own machine's target. Another target's is
compiled from source the first time a build names it, by exojac's own rustc, in under a minute on
a large machine:

```text
exojac: compiling Rust's standard library for x86_64-unknown-linux-musl
```

exojac carries the source, so this needs no network, and keeps what it compiled in its
[store](../toolchain/store.md); nothing is written beside exojac.
What it compiled is kept by what it was made from: the library's source, the rustc that compiled
it, and the arguments each of its crates was compiled with. An exojac that compiles the library the
same way takes what is there, and one that compiles it another way compiles its own.
`exojac rustc --print sysroot --target <target>` prints where a target's standard library is: the
one exojac carries for its machine, written out in its store, the compiled one for any other.

## C and C++ in a crate's build

Every target's C and C++ compiler is `exojac cc` and `exojac c++`. cargo runs them through links to
exojac in its store (`x86_64-linux-musl-cc`, `ar`, ...), each of which runs the tool its name
says, and sets the `cc` crate's `CC_<target>`, `CXX_<target>` and `AR_<target>` to them. So a crate
whose build script compiles C (with the `cc` crate) builds for any target, from any machine.

## Building a Rust program with `exojac build`

```sh
exojac build app/Cargo.toml -o app            # a plain build
exojac build app/Cargo.toml -o app --release
```

`exojac build` given a crate's `Cargo.toml`, or the directory that holds it, builds the Rust program
it describes ([build](../toolchain/build.md#what-a-program-is)), with no Jac, as it
builds a [Rust module](rust-modules.md): each crate compiled by exojac and kept in the store,
so a rebuild compiles what changed. It does so in a project whose archwire declares apps too.

It builds for this machine, and takes `-o` and `--release`. Every other option of `exojac build` is
a Jac program's, and is refused with a crate: `--target` among them, since
`exojac cargo build --target <target>` builds a crate for another target. A manifest given to
`exojac check` or `exojac test` is refused too; `exojac cargo check` and `exojac cargo test` are
cargo's.

```text
exojac build: a crate's build takes -o and --release, and '--target' is an option of a Jac program's build: `exojac cargo build --target x86_64-unknown-linux-gnu` builds a crate for another platform
```

## How the tools are installed

- The tools are part of exojac, on every platform: `exojac rustc`, `exojac rustdoc` and
  `exojac cargo` run them, and what starts one by its name (cargo starting `rustc`, a build script
  starting `cargo`) starts a link to exojac in its store, which runs as the tool it is named
  ([The store](../toolchain/store.md#what-exojac-writes-out-of-itself)). On Windows a name is
  a small launcher in place of a link, which runs the exojac that made it.
- `exojac rustc -vV` prints rustc's version, and two lines of 64 hex digits each, which are how
  cargo tells one build of the toolchain from another. `exojac-build:` names the build of rustc.
  `exojac-std:` names the standard libraries that rustc compiles against, as they are installed
  here. It accounts for the build plan saved with the standard library and the installed
  library files, by relative name and contents, independent of their timestamps.
  Rebuilding the Jac compiler alone or changing its executable name keeps
  this identity. Cargo recompiles crates when either line changes.

## Differences from rustup's Rust

- rustup installs one standard library per target with `rustup target add`. Here a target's
  standard library is compiled on its first use, and every target links with exojac's own linkers,
  with no system C toolchain.
- cargo and rustc behave as upstream's otherwise: `Cargo.toml`, `Cargo.lock`, `.cargo/config.toml`,
  `RUSTFLAGS` and `CARGO_INCREMENTAL` mean what they mean for rustup's cargo.

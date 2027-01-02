---
description: Blood packages as modules of a Jac program - what their @export functions are in Jac, traps as exceptions, several packages in one program, and exojac blood check and build. Experimental.
keywords: Blood, package.blood, workspace.blood, @export, Blood trap, integer_overflow, bounds_check, exojac blood
---
# Blood packages

A directory holding a `package.blood` is a module: a [Blood](https://github.com/anomalyco/blood)
package that a program compiles with it and imports as it imports a [C module](c-modules.md).
exojac carries Blood 0.0.29's compiler and standard library, so nothing needs installing.

Blood is young, and each release changes the language. exojac's support for it is experimental:
a later exojac may carry a Blood that refuses a package this one takes.

## The shortest example

`stones/package.blood`:

```text
Package {
    name: "stones"
    version: "0.1.0"
    ffi: Ffi { symbols: ["stones_*"] }
}
```

`stones/stones.blood`:

```text
namespace stones

@export("stones_add")
pub fn add(a: i64, b: i64) -> i64 { a + b }

@export("stones_total")
pub fn total(xs: [i64]) -> i64 {
    let t = 0i64
    for x in xs { t = t + x }
    t
}
```

`main.jac`, beside `stones/`:

<!-- example: not checked: needs the Blood package stones beside the program -->
```jac
import from stones { stones_add, stones_total }

with entry {
    print(stones_add(40, 2), stones_total([1, 2, 39]));
}
```

```sh
exojac build main.jac -o main && ./main      # prints 42 42
```

In a project with an `archwire.jac`, a wire brings the names in, as it does a C module's.

## What a package gives Jac

A package's interface is its `@export` functions, each by the name it is exported under, which
the `ffi` of its `package.blood` must allow. A package that exports nothing cannot be imported.

| Blood | Jac |
|---|---|
| `i8` to `i64`, `u8` to `u64`, `f32`, `f64`, `bool` | The same type. `i64` is `int` and `f64` is `float` |
| `[T]`, a slice of numbers or of `@repr(C)` structs | A `list[T]`, copied for the call |
| `[u8]` | Two parameters, the bytes and their length: `f(data, u64(len(data)))` takes `bytes` |
| `mut xs: [T]` | Two parameters, a `ptr[T]` and a length, which the function writes through |
| A `@repr(C)` struct | A class of the module, passed by value |
| `std.ffi.CStr` | A C string, as a C function's `const char *` is: a parameter takes `str` or `bytes`. It is never null, so `None` is a trap |
| `std.ffi.Ptr<T>` | A pointer, as a C function's `const T *` is. It is never null either |
| A `pub const` with an `@export` | A constant |

Blood's own types (`str`, `Vec`, enums, and functions that `fail`) cross no `@export`, which Blood's
compiler says. Take the parts apart in the package, and export functions of the types above.

## A trap is an exception

Where Blood stops a program, for an integer overflow, an index out of bounds or a failed `assert`, the
call raises in Jac, and the program goes on:

<!-- example: not checked: needs the Blood package stones beside the program -->
```jac
import from stones { stones_add }

with entry {
    try {
        stones_add(9223372036854775807, 1);
    } except RuntimeError as e {
        print(e);      # trap: integer_overflow in stones:stones.add (expr 0)
    }
}
```

An index out of bounds is an `IndexError`. Any other trap is a `RuntimeError`.

## Several packages

The Blood packages a program imports are compiled together, so the program has one Blood runtime and
one copy of what they share. Where a directory above a package has a `workspace.blood`, a package's
`deps` name the workspace's `members`. What the package does not depend on is not compiled with it,
and no mistake there refuses it. Dependencies from a registry or a git repository are not fetched.

## exojac blood

```sh
exojac blood check stones                    # check a package
exojac blood build stones -o libstones.a     # a static library, and libstones.hpp beside it
exojac blood build stones --target linux-x86_64
```

`exojac check` of a program checks its packages and reads their interfaces, and compiles none of them.

`build` compiles for each platform exojac has, from any machine. The header is C++: its functions
call the package's and throw where Blood traps.

## Limits

- There is no `blood run`, `blood test` or language server here: Blood's own tool has them.
- A package cannot be imported by a program for `wasm32-wasi`, or by a bare program.
- The processor is the platform's baseline, as for the rest of a program. Blood's own tool takes a
  newer one by default.

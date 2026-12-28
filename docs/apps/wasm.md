---
description: Wasm spaces - a library of functions a page calls in the browser, or a program with an entry; what a wasm space takes from its page (its host, WASI, files, async functions, the module that pauses itself), and a program in a page exojac makes or in a page of the project's own.
keywords: wasm, wasm space, @jac/wasm_host, bind_na_host, run_program, program_files, pausing.wasm
---
# Wasm spaces

A wasm space (`space calc: wasm { calc; }` in the archwire, [Hosts](hosts.md)) is one module, the first its patterns name, and what it imports, compiled to
WebAssembly for `wasm32-wasi`. It is one of two things, by whether it has an `entry`:

| The space | Is | Its page |
|---|---|---|
| `space calc: wasm { calc; }` | A library of its `:pub` functions | A browser space of the project's, whose pages call them |
| `space web: wasm { entry main; }` | A program that runs its `with entry` code | A [generated page or the app’s own browser space](#a-program-in-a-page) |

A page loads a library and calls its functions as it calls any other space's, with `await`:

`archwire.jac`:

<!-- example: not checked: an archwire is one file of a project -->
```jac
graph spaces {
    space api: native { svc; }
    space site: browser { entry web; pages.*; }
    space calc: wasm { calc; }

    app web { run api; serve site, calc; }
}

graph import {
    calc ++> pages.sum { add }
}
```

`calc.jac`:

```jac
"""The arithmetic the page calls, run in the browser as WebAssembly."""

def:pub add(a: int, b: int) -> int {
    return a + b;
}
```

`pages/sum.jac`:

<!-- example: not checked: a page is a module of a browser space, with JSX and a crossing -->
```jac
"""The page of a sum: the two numbers its URL gives, and their total."""

def:pub page(a: str, b: str) -> JsxPage {
    has total: int = 0;

    async can with entry {
        total = await add(int(a), int(b));
    }

    return <p>{a} + {b} = {total}</p>;
}
```

`/sum/2/3` shows `2 + 3 = 5`. The call runs in the browser: nothing goes to the server.

- Calling an exported Wasm function from Jac in the browser returns a coroutine.
  Use `await add(int(a), int(b))` to get its result or pass the call to
  `asyncio.create_task` to schedule it. The module loads when the first
  coroutine runs. Each call can be awaited once.
- The app lists the wasm space under `serve`, beside the browser space whose pages call it. Its
  module is in the bundle as `static/<space>.wasm`, which the page loads from under its own
  space's `base` (`/game/static/<space>.wasm` for a page at `/game/`). A space whose module
  calls anything of its host has a second module beside it, `static/<space>.pausing.wasm`, for
  a browser that cannot suspend one
  ([below](#what-a-wasm-space-takes-from-its-page)).
- An app may serve and run nothing: it is then exojac's server alone, serving its pages.
- A wasm space cannot be in `run` beside native spaces (E5090). A desktop app may run one beside
  its browser space.
- A wasm space whose patterns name no module is E5090.
- What the `wasm32-wasi` target cannot build is refused as it is for any program built with
  `--target wasm32-wasi` (see `exojac docs build`).

## What a wasm space takes from its page

A WebAssembly module reaches nothing but what the page that loads it hands it. A wasm space's
module asks for two kinds of thing, and the page answers both from one object, the space's
**host**:

<!-- example: not checked: a page is a module of a browser space, and a host is the page's own object -->
```jac
import from "@jac/wasm_host" { bind_na_host }

with entry {
    bind_na_host(add, host);
}
```

`bind_na_host(<a function of the space>, host)` names the space by one of its functions. The page
binds the host before its first call of the space, which is when the module is loaded. Once it is,
`host.exports` is the module's exports and `host.mem` its memory.

- **Functions of a C library that is not WASI's.** An import block of any library but `c`, `m`
  and a [library the project provides](../interop/c-libraries-linking.md#a-library-the-project-provides)
  declares functions the module imports: `import from scene { def draw(x: f64, y: f64); }` is
  `host.draw`, called with numbers and answering one. A function the host has none of throws
  when it is called (`the wasm space's host has no draw`), not when the module loads.
- **WASI.** The module's C library is wasi-libc, and the page is its system:

  | The module | Is, in the page |
  |---|---|
  | Its standard output and error | The console, a line at a time |
  | Its clocks, `random` and `sched_yield` | The page's |
  | Its files | `host.files`, each file's path with its bytes. A page written in Jac gives a dict of `bytes`; the host holds it as a `Map` of `Uint8Array`s from when it is bound. Paths are from `/`, written without it: `/assets/pak0.pak` is `assets/pak0.pak` |
  | Its directories | Every directory a file's path passes through, and each path in `host.dirs`, a `Set`, for one that holds nothing yet |
  | `os.environ` | `host.env`, an object of strings |
  | `sys.argv` | `wasm`, then the strings of `host.args`, an array |

  A file the module writes, renames or removes is written, renamed or removed in `host.files`,
  where the page reads it; nothing is kept when the page goes. With no host, or a host with no
  `files`, the module has an empty `/`. A call WASI has and a page has no answer for (a socket, a
  link) fails as WASI says an unimplemented one does (`ENOSYS`), which the standard library raises
  as `OSError`.
- **A library the project provides is not the host's, and neither is a C module.** A
  [library the project provides](../interop/c-libraries-linking.md#a-library-the-project-provides)
  is an archive built with [`exojac cc -target wasm32-wasi`](../interop/c-and-cpp.md), and a
  [C module](../interop/c-modules.md) is compiled with the program; both are linked into the
  module. What they leave undefined in a library, the host gives by name, as it gives an import
  block's functions. The C of a [program](#a-program-in-a-page) says which functions are the
  host's, and any other name left undefined fails the link:
  `__attribute__((import_module("env"), import_name("beep"))) void beep(int hz);`.
- **An `async` function of the host answers later.** The module is suspended in the call until
  the function's promise settles, and the page goes on meanwhile: its events run, its frames are
  drawn. So a module can wait for its page, for the next frame, a time, a file still on its way:

  <!-- example: not checked: a host is the page's own object, in JavaScript -->
  ```js
  export const host = {
      next_frame: async () => { await new Promise((next) => requestAnimationFrame(next)); },
  };
  ```

  **Where the browser can suspend a module, it does**: WebAssembly's JavaScript Promise
  Integration, which Chrome, Edge and the web view of macOS 27.2 have. **Where it cannot, the module pauses itself.**
  Older versions of Safari have no Promise Integration, and neither has the web view a desktop app's window
  is on Linux or an older macOS. There the page loads the space's other module,
  `static/<space>.pausing.wasm`, which an app's build writes beside the first, and `exojac dev` makes when a browser first asks for it: the same module,
  rewritten so that at a call of its host it can unwind its own stack into its memory and
  return to the page, and rewind to that call when the answer has come. Nothing is asked of the
  program, and it is the same program in both. What differs in the module that pauses itself:

  | What | In the module that pauses itself |
  |---|---|
  | Its size | Includes the code that unwinds and restores calls around a suspension |
  | Its speed | The code on the way to a call of the host checks after each call whether the module is unwinding, so it is somewhat slower; code that calls nothing of the host is as it was |
  | A tail call (`return tail`) | A call and a return: each uses a frame of the stack, so recursion that leans on tail calls to go on without end runs out of stack there |
  | How deep it may be when it waits | Its unwound stack is kept in a mebibyte of its memory. A module more deeply in its calls than that stops, saying `the wasm space was too deep in its calls to pause for its host` |

  In either, while a module waits the page may call its functions, and such a call must not
  itself wait: where the module pauses itself the second call stops, saying
  `one call of a space waits at a time`.

  A space whose module calls nothing of its host has nothing to wait for and one module, which
  every browser loads. A module built by an exojac from before the second one was built says so
  in a browser that cannot suspend it (`nor was the space built to pause itself: build its app
  again with this exojac`).

## A program in a page

A Wasm space with an entry runs as a program. If the app serves no browser space,
exojac generates a page that loads the program’s files, runs its entry and reports
completion or an error. The program’s `print` output goes to the browser console.

For example, these spaces in `archwire.jac` run the same `main.jac` on the desktop
and in a page.

<!-- example: not checked: an archwire is one file of a project -->
```jac
graph spaces {
    space desktop: native { entry main; }
    space web: wasm { entry main; }

    app local { run desktop; }
    app page { serve web; }
}
```

List any files that `main.jac` opens in `jac.toml`.

```toml
[spaces.web]
files = ["assets", "levels/one.txt"]
```

Each path starts at the project root. A directory includes all its contents. The build
puts them under `static/web.files/` relative to the page’s base. The program opens
them by the same paths it uses on the desktop. Paths outside the project, missing
paths and lists on spaces other than browser spaces or Wasm programs produce E5158.
See [files a browser page serves](pages.md#files-a-page-serves).

If the app also serves a browser space, its page starts the program. Load the files
with `program_files`, supply the [host](#what-a-wasm-space-takes-from-its-page) and
await `run_program` once. Here the page adds a file and an environment variable.

<!-- example: not checked: a browser space and a served Wasm program share an app -->
```jac
import from "@jac/wasm_host" { program_files, run_program }

with entry {
    files = await program_files("web");
    files["added.txt"] = b"radish";
    host = {"files": files, "env": {"GIVEN": "hello"}};
    await run_program("web", host);
}
```

An optional second argument to `program_files` receives the number loaded and
the total after each download. `run_program` starts the program anew each time. It returns when the
program ends and raises when the program exits with a failure or stops with an exception. A game is
played by [`jacgame.player`](../games/index.md#in-a-page-jacgameplayer), which gives its program
the page's canvas, input and sound.


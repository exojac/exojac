---
description: Every exojac command: what it does, its forms, its options and examples.
---
# Commands

What `exojac help <command>` prints for each command, in the order `exojac help --all` lists them. This page is printed by `exojac help --markdown`, from the same table.

## How a command line is read

Every command reads its arguments the same way, from the table this page is printed from, so what a command's help lists is what the command takes.

- An argument that begins with `-` and a letter, or with `--` and a letter, is an option. One the command does not have is an error, answered with the nearest it has or with the command that has it.
- An option that takes a value takes the next argument, whatever it is. One spelled with `--` also takes it after `=`: `--target=wasm32-wasi`.
- Options and names come in any order.
- `--` ends the options. What follows is names, or, for `run` and `dev`, the arguments of what is run.
- Anything else is a name: `-`, `-5` and `-->` among them.

## Learn

### `exojac docs`

Browse or search the documentation.

```sh
exojac docs [--json]
exojac docs section <heading> [--json]
exojac docs <page | word> [--json]
exojac docs search <text> [-n <count>] [--json]
exojac docs --path
exojac docs --check
```

| Option | What it does |
|---|---|
| `--json` | Print the answer as data |
| `--path` | Print the directory the pages are in, for grep |
| `--check` | List what of exojac the pages leave out, and what in them leads nowhere |
| `-n <count>` | How many pages a search shows (default: 10) |

Alone, prints the map: every section, and under its heading its pages, each by its path and title. `docs section <heading>` prints a section's pages, each with what it covers. The pages are Markdown, for this version of exojac, and need no network.

A word is answered with what defines it: a page by its path (language/walkers) or the last part of it (walkers), a diagnostic code (E1307), a keyword or operator, a builtin, a module, a jac.toml key, an environment variable, a command, or a rule of the grammar. Append #heading-id to a page path to read that section and its subheadings.

Several words are one name (`exojac docs flow for`), and an operator is a word like any other, quoted where the shell would read it: `exojac docs '-->'`. A word that names nothing is an error, with the nearest that does; `docs search` finds the pages that mention a text. A word that names several things is answered with the first, after a note of the others.

`exojac code` shows the pages beside the project, under Docs.

| Example | What it does |
|---|---|
| `exojac docs` | The map of the pages |
| `exojac docs section basics` | A section's pages, each with what it covers |
| `exojac docs start/primer` | The language in one page |
| `exojac docs visit` | What defines a keyword |
| `exojac docs E1307` | What an error means, and the fix |
| `exojac docs search edge filter` | Pages that mention a text |

Its guide: [toolchain/docs](../toolchain/docs.md) (`exojac docs toolchain/docs`).

### `exojac skills`

Print playbooks for common tasks, or install them.

```sh
exojac skills [--json]
exojac skills <name> [--json]
exojac skills install [<name>...] [--to <dir>]
```

| Option | What it does |
|---|---|
| `--json` | Print the answer as data |
| `--to <dir>` | Where install writes (default: .agents/skills in the directory it is run in) |

A skill is a playbook for a task, written for an agent: when to use it, the steps, the commands and what a correct result looks like. Alone, lists them.

`skills install` copies skills, each a directory holding a SKILL.md, to where an agent loads them from: every skill, or those named.

| Example | What it does |
|---|---|
| `exojac skills` | The skills, each with what it is for |
| `exojac skills writing-jac` | One skill |
| `exojac skills install` | Every skill, into .agents/skills |

Its guide: [toolchain/docs](../toolchain/docs.md) (`exojac docs toolchain/docs`).

## Build and run

### `exojac create`

Create a project and its Git repository.

```sh
exojac create [<directory>] [--game | --game-2d]
```

| Option | What it does |
|---|---|
| `--game` | Start from a game: a 3D platformer on JacGame, with its level in a scene file that JacGame Studio edits |
| `--game-2d` | Start from a 2D game: a side-on platformer painted in layers, with puppets, sheets of frames and curved ground |

Makes the project a directory is named for, in that directory, which it makes if it is not there, or in the one it is run in: a jac.toml that names the project, an archwire.jac that names main at its top, with one native space and the app that runs it, a main.jac that opens with its docstring and prints a line, and a .gitignore of what exojac writes. The app has the project's name, so the name is letters, digits and '_'.

A directory in no git repository is made one, and the files are its first commit. Where git has no name and email for whoever runs it, it asks for them on a terminal and keeps them in git's settings for that account; with no terminal it makes nothing, and says the two commands that set them. In a repository that is there already it writes the files, and leaves them for that repository to commit.

It makes a project where there is none: a directory that has a jac.toml, or holds source files, is refused. `exojac absorb` takes a repository into a project.

--game and --game-2d take the place of what `create` wrote, in a project that holds nothing else yet.

| Example | What it does |
|---|---|
| `exojac create shelf` | The project shelf, in ./shelf |
| `exojac create isles --game` | A 3D game to change into yours |
| `exojac create hollow --game-2d` | A 2D game to change into yours |
| `exojac create` | A project of the directory it is run in |

Its guide: [toolchain/projects](../toolchain/projects.md) (`exojac docs toolchain/projects`).

### `exojac build`

Build a program, apps or packages.

```sh
exojac build [<program>...] -o <out> [<option>...]
exojac build [<app>|<package>]... [<option>...]
exojac build <directory>/pyproject.toml
exojac build <directory>/package.json
exojac build --carried [--host <name> --target <platform> -o <directory>] [<option>...]
```

| Option | What it does |
|---|---|
| `-o <out>` | Where to write a program or app, or the distribution root for named native packages (default for apps and packages: dist/) |
| `--release` | Inline more across modules: faster code, from a build that takes longer |
| `--rebuild <library>` | With --release or --carried, make a library again though nothing it is made of changed: a package or the app by its name, libjacrt (the runtime), or several joined by commas |
| `--target <platform>` | Build for another platform: macos-aarch64, macos-x86_64, linux-aarch64, linux-x86_64, windows-x86_64, wasm32-wasi, uefi-aarch64, uefi-x86_64 |
| `--cpu <processor>` | Compile for a processor newer than the platform's baseline: a level of the architecture (x86-64-v2, x86-64-v3, x86-64-v4) or native; the program runs only on processors that have what it has |
| `--lib` | Build a C-ABI shared library of the main module's :pub functions and globals |
| `--c-archive` | Write the program's C modules as a static library; the program isn't built |
| `--gui` | Build a Windows program of the GUI subsystem, which starts without a console |
| `--icon <png>` | Give a Windows program its icon, at each size Windows shows, made from a square PNG of at least 512 pixels a side |
| `--bare` | Build a program with no runtime and no C library: its own code and nothing else, started by the system itself |
| `--monitor` | Have a program using Python fire sys.monitoring's events, for profilers and coverage |
| `--memory <profile>` | The memory profile: managed, rc or nogc (default: jac.toml's [memory] profile, else managed) |
| `--emit-ir <file>` | Also write the program's LLVM IR |
| `--explain` | Say what the build made and what it took from the store, and why: a line for each unit, each part of code, and each thing of C or Rust |
| `--carried` | Make what a build takes of what exojac carries, for these settings, into the store, and no program |
| `--host <name>` | With --carried, link python or node from local target inputs into the directory given by -o |
| `--profile <profile>` | Build the apps as the archwire's profile of that name arranges them |
| `--place <directory>` | The place the program is for: the directory whose jac.toml provides the plugin of each abstraction the project leaves open (default: this machine, each abstraction's standard plugin) |
| `--under <path>` | Build the pages of an app of pages alone, and no program, for the path another program serves them under: each page the app serves is served below it |
| `--program` | Build an app that shows a window as its program, and not as what its platform installs |
| `--with-program <file>` | Build what an app's platform installs with that file as its program: one --program made, and what was done to it since |
| `--app-version <version>` | The version of what an app's platform installs, in place of jac.toml's |
| `--diagnostics <form>` | How diagnostics are written on stderr: human (the default), or json, one record a line |

A program is a file, known by its extension: a Jac program's main module (.jac), a C or C++ program (.c, .cc, .cpp), a Rust one (.rs) or a Python one (.py), each file built alone with its language's standard library. Or it is a directory, known by the first of these manifests it holds: jac.toml (a Jac project), Cargo.toml (a Rust package), cmodule.toml (a C module whose sources define main). With none named, it is the directory you are in.

A Jac file is built by its path where no project holds it: with no jac.toml above it, in a project of `kind = "fixtures"`, or under a directory the project's `exclude` lists. In a project, select apps and packages by name. In archwire.jac, `space cli: native { entry main; }` with `app cli { run cli; }` declares the program main.jac starts. --lib and --c-archive make a library of a module, and name it by its path in a project too.

A program is built into one executable, which needs nothing installed where it runs; a Python program into the directory -o names, holding the program, the CPython it runs on and its standard library, and a launcher of the program's name. The options but -o, --release, --target and --explain are a Jac program's.

Several Jac programs are built into one executable that holds each of them and runs the one its first argument names: a program is named by its file, a main.jac by its directory.

In a Jac project, a name with no extension or path in it is an app's or a package's: the ones named, or every one, are each built into dist/, and where each one is is printed. An app's program takes a program's options but --lib and --c-archive, and -o says where one app's artifact is written instead. `package <name> = <space>;` builds a native space's archive and interface, or the wheel of a recorded Python project in a cpython space. Named native packages accept -o <directory>, --target <platform> and --explain. Only apps can be run.

A Python project the project holds ([pypi."<directory>"]), named by its pyproject.toml, is built into a directory of .jac/build/pypi/, which is printed: the files its wheel holds ([wheel."<directory>"]), each extension module of [extensions] built from its crate or its C module, and its metadata. It is what `exojac test` runs the project's own suite against. A Python project's wheel is built for this system alone. An npm tree, named by its package.json, has its extension modules built: each addon of [extensions] under it, from its C module, where the tree's code looks for it; with --target, for that platform, from the Jac its C module's files are ported to (an addon built from C and C++ is built on the system it is for).

A program is built for a place, which provides a plugin for each of the language's abstractions the project leaves open: this machine, each abstraction's standard plugin, unless --place names the directory of another, whose jac.toml says `kind = "place"` and, in [provides], the plugin of each abstraction there. A plugin the project names itself is the project's choice wherever it is built.

A build compiles each module on its own and keeps what it compiles in the store (artifacts-v3/ under EXOJAC_STORE_DIR or the default cache root), so an edit recompiles only what it touched, and a build with nothing changed does nothing.

--explain ends a program's build by printing on stdout what it made and why, a line each. A unit is a module, or the modules that depend on each other, named by their keys joined with `+`. `unit <unit> took <whence>` is a unit taken from the store: an entry this project's builds made (here), one another project or working tree made (elsewhere), or one this exojac carries (carried). `unit <unit> made <wave>: <cause>` is a unit made, in the wave it was made in, for its cause: `no entry`; `file <path> changed`, `added` or `removed`; `settings changed`; `read <item> <aspect> <was> <now>`, what it read of another unit that moved, with the first digits of each fingerprint, where <aspect> is what of the item was read: decl, sum, rc, value, layout, copy, input, body, name, names, share, subs, fields, members, vtab, holds, face, noted or slot; `entry lacks <digest>`, an entry whose content the store lost; `entry from a check`, which holds no code; `made a copy that asks the whole program and that no request can name`: an @inline function whose code asks it (subclasses(), noted(), holds()), or a generic's instance that asks it and whose arguments name a kernel or a function made in a body, which only a unit made can make again (any other instance that asks is made again by the program's own unit, from what its unit's entry says it was made from). Or it is why every unit of the program is made: `a --release build with no packages optimizes the whole program`, or `for WASI`; `the memory contract is judged over the whole program`, under profile = 'nogc' or [memory] enforce; `a bare program`, `a program for UEFI`, or `a space that runs on <host>` other than native or browser (a check of one on node is by unit), `is not built apart, and is made whole`; `the program's IR is written whole`, with --emit-ir. Under it, `part <part> compiled` or `found` for each part of its code. Then a build's `program took`, the program's own unit taken from the store; `program made` with no cause, when one of the reasons above makes every unit, and for `build --carried`; or `program made: <cause>` with its parts: `no entry`, `entry lacks <digest>`, `read <item> <aspect> <was> <now>` for what a copy of the program's read, or `unit <unit> holds its copy <function> and was made`, `unit <unit> holds its copy of <module>'s code and was made` or `an instance <function> that asks the whole program was made`, for code that asks the whole program (subclasses(), noted(), holds()), which the program's unit makes with the whole program's answer. Then `oversized <part> <instructions> <function> <instructions>` for a part one function keeps larger than a part is meant to be, and `units <units> made <made> waves <waves>`. A build with nothing to do prints `unchanged <out>`.

Before those, a line for each thing of another language the build made, or found in the store: `c <module>/<file> compiled` or `found`, a C or C++ source of a C module, or one exojac writes for it; `source <module>/<file> made` or `found`, that C exojac writes; `interface <module> read` or `found`, the interface Jac uses of a C module, a Rust module, or the C++ standard library (libcxx); `clang <kind>/<first file>:<request> read` or `found`, each distinct request to Clang for a precompiled header (prefix), declaration index (index) or declarations (facts) when making a C or C++ interface; `uses <module>/<file>:<platform> read` or `found`, what Clang reads of what a C file of the project uses of the others; `host <file> linked` or `found`, the CPython or Node exojac links for a program; `std <target> compiled` or `found`, Rust's standard library for a target; `crate <package> compiled` or `found`, a crate, where `<package>.build` is its build script, `<package>.<name>` a program or another target of it, and `<package>@host` the crate compiled for this machine, for a build script or a procedural macro; `script <package> ran` or `found`, what its build script wrote; `cargo <package>:<target>:<command>:<key> planned` or `found`, the Cargo plan for that package and target; `rust <module> planned` or `found`, a Rust module that cargo planned, or that stands as its last build left it; `archive <module> made` or `found`, the archive a Rust module is linked from, and `archive std`, its standard library's; `library <file> linked` or `found`, the shared library a plain build's Rust is. A program of C or Rust alone prints these lines alone.

A project's or an app's build prints a block for each program it builds, in the order it builds them, after the paths of what it built: a line `build <program> <out>`, then that program's lines as above. `<program>` is `<app>`, an app's own program, which holds its native spaces; `<app>.<space>`, a space of it compiled to JavaScript or Python, or a wasm space's module; `<app>.<package>`, the pages of a package the app's pages hold; `<app>@runner`, the CPython or Node an app of a hosted space runs on; or `<app>@setup`, a Windows app's setup program. A program whose build had nothing to do has `unchanged <out>` alone in its block. A package's wheel has no block. A project's or an app's check heads each block `check <program>`, with no <out>, where `<program>` may also be a space no app holds, by its name, or a module no space holds, by its path.

`build --carried` makes, into the store, what any program's build takes of what exojac carries: the units of every module of its runtime, its standard library, stdjac and the standard plugins that a program on the platform can import, for the settings given. A release carries them made for its platform, managed memory and its baseline processor; a build with another setting makes them the first time it needs them, and this makes them ahead of it.

`build --carried --host python --target <platform> -o <directory>` links the CPython host. Use `--host node` for Node. Each build writes the shared library and any companion DLLs, import libraries and forwarding archives to the directory. It requires the target’s build inputs, even when exojac carries a linked host.

| Example | What it does |
|---|---|
| `exojac build hello.jac -o hello` | A program for this machine |
| `exojac build hello.c -o hello` | A C program of one file |
| `exojac build adder -o adder --release` | The Rust package in adder/ |
| `exojac build hello.jac -o hello.wasm --target wasm32-wasi` | The same program for WASI |
| `exojac build count.jac sort.jac -o tools` | Two programs in one executable: `tools count` runs the first |
| `exojac build` | Every app of the project in this directory |
| `exojac build cli -o cli --release` | One app, its program inlined more, written where -o says |
| `exojac build web --profile fleet` | One app, under a profile |
| `exojac build web --place ../place` | One app, for the place in ../place |

Its guide: [toolchain/build](../toolchain/build.md) (`exojac docs toolchain/build`).

### `exojac run`

Build and run a program or app.

```sh
exojac run [<program>] [<option>...] [-- <argument>...]
exojac run <app> [<option>...] [-- <argument>...]
```

| Option | What it does |
|---|---|
| `-o <out>` | Where to build the program (default: in its project's .jac/build/), or the app (default: in dist/) |
| `--release` | Inline more across modules: faster code, from a build that takes longer |
| `--cpu <processor>` | Compile for a processor newer than the platform's baseline: a level of the architecture (x86-64-v2, x86-64-v3, x86-64-v4) or native; the program runs only on processors that have what it has |
| `--gui` | Build a Windows program of the GUI subsystem, which starts without a console |
| `--icon <png>` | Give a Windows program its icon, at each size Windows shows, made from a square PNG of at least 512 pixels a side |
| `--bare` | Build a program with no runtime and no C library: its own code and nothing else, started by the system itself |
| `--target <platform>` | Build it for UEFI and boot it in QEMU: uefi-aarch64 or uefi-x86_64 |
| `--monitor` | Have a program using Python fire sys.monitoring's events, for profilers and coverage |
| `--memory <profile>` | The memory profile: managed, rc or nogc (default: jac.toml's [memory] profile, else managed) |
| `--fresh` | Start the app with no data: what it kept in .jac/data/<app> is set aside, in a directory beside it named for the moment |
| `--profile <profile>` | Build the app as the archwire's profile of that name arranges it |
| `--place <directory>` | The place the program is for: the directory whose jac.toml provides the plugin of each abstraction the project leaves open (default: this machine, each abstraction's standard plugin) |
| `-- <argument>...` | What follows is the app's own command line |
| `--diagnostics <form>` | How diagnostics are written on stderr: human (the default), or json, one record a line |

A program is named as `exojac build` names one, and built as it builds one; then it runs, and exojac exits with its status.

A Jac module that a cpython or a node space of its project holds runs on that space's host, as `__main__`: the space's program, built with the module as its entry, whatever entry the space names.

An app is run from its project's root. It is built as `exojac build <app>` builds it, then runs in exojac's place: a signal sent to `exojac run` is sent to the app, and the status it ends with is the app's.

A phone app (one that runs a hermes space) is installed on the Android phone or emulator that is connected, an emulator started when none is, and started there; a space it reaches at this machine's own address is reached from the phone as this machine's port.

A program built for UEFI (`--target uefi-x86_64`) is booted from its disk image in the QEMU on PATH, with the UEFI firmware a firmware descriptor of that QEMU names, its console on this terminal; exojac exits when the machine is off, with QEMU's status.

| Example | What it does |
|---|---|
| `exojac run hello.rs` | Build and run a Rust program of one file |
| `exojac run -- input.txt` | Run the Rust package in this directory, with an argument |
| `exojac run web` | Build the app `web` and serve it |
| `exojac run cli -- docs status` | Pass the app its arguments |

Its guide: [apps/building](../apps/building.md) (`exojac docs apps/building`).

### `exojac dev`

Rebuild and restart an app as you edit.

```sh
exojac dev <app> [<option>...] [-- <argument>...]
```

| Option | What it does |
|---|---|
| `--listen <address \| port>` | Where the app is while it is worked on, or the port alone (default: 127.0.0.1:8000) |
| `--fresh` | Start the app with no data, as `exojac run --fresh` does |
| `--profile <profile>` | Build the app as the archwire's profile of that name arranges it |
| `--place <directory>` | The place the program is for: the directory whose jac.toml provides the plugin of each abstraction the project leaves open (default: this machine, each abstraction's standard plugin) |
| `-- <argument>...` | What follows is the app's own command line |

Run from a project's root. The app is built and started, and from then on a change to a file of the project builds again what the change reaches. The app's program is started again only when what it is made from changed, once it and every process it started have ended; a build that fails says why and leaves what is running as it is.

An app's page is served by its bundler's dev server instead of a bundle, when the bundler has one, so a page edit is one compile, which the open page then shows by itself. The page is at `--listen`, and what it asks of the app goes on to the app's program.

| Example | What it does |
|---|---|
| `exojac dev web` | Work on the app `web` |
| `exojac dev web --listen 9000` | Work on it with its page at another port |
| `exojac dev web --listen 0.0.0.0:9000` | Work on it with its page at another address |

Its guide: [apps/building](../apps/building.md) (`exojac docs apps/building`).

### `exojac code`

Work on a project in a browser: its architecture, its code, agents and apps.

```sh
exojac code [<layer> | <module>] [--listen <address | port>]
exojac code --window [<layer> | <module>]
exojac code --welcome [--window] [--listen <address | port>]
exojac code --view spaces [--profile <profile>]
exojac code [<layer> | <module>] --diff [--base <revision>]
exojac code [<layer> | <module>] --at <revision> [--diff]
exojac code [--listen <address | port>] [--address <address>]
exojac code [--app-listen <address | port>]
exojac code --record <directory> [--at <revision>]
exojac code --page <directory>
```

| Option | What it does |
|---|---|
| `--listen <address \| port>` | Where the page is served, or the port alone (default: 127.0.0.1:8090) |
| `--window` | Show the project in a window of the app Exojac, in place of a browser, and end: the app is started where none is running |
| `--welcome` | Open no project: serve the welcome, which lists the projects opened before, makes, opens and clones one, and shows the agents and the documentation |
| `--view <view>` | Open on the layers (the default), or on the spaces: the spaces on their hosts, the apps that run and serve them, and the crossings between them |
| `--profile <profile>` | Open on the spaces as the archwire's profile of that name arranges them |
| `--diff` | Open with what has changed since this branch left the main branch marked on the picture |
| `--base <revision>` | Count what changed, and the steps of the history, from this git revision, in place of where the branch left the main branch |
| `--at <revision>` | Open on the project as it stood at this git revision |
| `--record <directory>` | Write what the page shows of the project, its sessions and its history into this directory, as files a page reads with no server behind them |
| `--page <directory>` | Write the page this exojac carries into this directory, for a host to serve, and open no project |
| `--address <address>` | The address the server is reached at, behind a gateway, which it prints |
| `--app-listen <address \| port>` | Where the app the page runs listens, in place of a free port of 127.0.0.1 |

Run from inside a project, or in a directory that is to become one. A page is served that follows the project as it is edited, and its address is printed. The page shows the project's architecture as `exojac arch` draws it: a click on a layer or a module chooses it and a double click opens it, and a module chosen or opened shows its code beside the picture, read by the language server. Its side panel is a session of work with a coding agent, any number of them side by side (`exojac agent` adds one), which its Zen shows in panes, and its App card builds and runs the project's apps and shows each where it is. With --window the app Exojac shows the page in a window of the desktop's own web view, and the command ends: the window is the app's.

A directory with no archwire.jac is opened as it is, with nothing drawn and nothing written: the picture is drawn once an archwire.jac is written, by hand or by an agent asked for the project. A project whose wiring has errors is opened too, with each error drawn where it is.

--record writes what the page shows of the project, its sessions and its history as files, which the page reads with no server behind them, and --page writes the page itself, as this exojac carries it, for such a host to serve.

With --welcome no project is opened, and the directory it is run in is not read. The page is the welcome: the projects opened before with their sessions, a project made, a folder opened, a repository cloned, the agents with which of them are ready, and the documentation. It is what the app Exojac shows when it has no project to open.

| Example | What it does |
|---|---|
| `exojac code` | Open the project, or an empty directory |
| `exojac code --window` | Open it in a window of its own |
| `exojac code --welcome` | Open the welcome, and no project |
| `exojac code backends` | Open it on one layer |
| `exojac code --listen 9090` | Serve it at another port |
| `exojac code --diff` | Open it on what the branch changed |
| `exojac code --record recording` | Write what the page shows as files, to be read with no server |

Its guide: [toolchain/code](../toolchain/code.md) (`exojac docs toolchain/code`).

### `exojac desktop`

Open Exojac Desktop.

```sh
exojac desktop [<directory>...]
```

The app Exojac is this command. What a desktop starts for the app (the app in /Applications on macOS, its entry in the menu on Linux, its program on Windows) runs it, and so can a terminal. It shows exojac code's page in a window of the desktop's own web view: the project shown last, or the welcome where there is none.

Each directory is opened as a project, and a file names the directory it is in. A window lists the open projects beside the sessions and shows one of them at a time: a project opened is shown in the window in front. Where the app is running already the directories are handed to it, and the command ends: one app runs for a user. With no directory, the app that is running is brought forward.

| Example | What it does |
|---|---|
| `exojac desktop` | Start the app, or bring it forward |
| `exojac desktop .` | Open this directory in the app |

Its guide: [toolchain/code](../toolchain/code.md) (`exojac docs toolchain/code`).

### `exojac check`

Check your code for errors.

```sh
exojac check [<program>] [<option>...]
exojac check [<app>...] [<option>...]
exojac check [<app>] --space <space> [<option>...]
```

| Option | What it does |
|---|---|
| `--target <platform>` | Build for another platform: macos-aarch64, macos-x86_64, linux-aarch64, linux-x86_64, windows-x86_64, wasm32-wasi, uefi-aarch64, uefi-x86_64 |
| `--memory <profile>` | The memory profile: managed, rc or nogc (default: jac.toml's [memory] profile, else managed) |
| `--lib` | Check it as the shared library `build --lib` makes |
| `--bare` | Check it as the program `build --bare` makes, with no runtime and no C library |
| `--cpu <processor>` | Check it as the program `build --cpu` makes, for a processor newer than the platform's baseline |
| `--space <space>` | Check one space's program on its host: an app's program of it where an app is named, else the space alone, as emit-js and emit-py load it |
| `--profile <profile>` | Check the apps as the archwire's profile of that name arranges them |
| `--place <directory>` | The place the program is for: the directory whose jac.toml provides the plugin of each abstraction the project leaves open (default: this machine, each abstraction's standard plugin) |
| `--diagnostics <form>` | How diagnostics are written on stderr: human (the default), or json, one record a line |
| `--explain` | Say which units it checked and which it took from the store, and what of C or Rust it read, compiled or found, and why, as `build --explain` does. For Rust modules and generated bindings, `metadata <package> checked` or `found` reports the type check without code generation. For a project or an app each program has a block headed `check <program>` |

Runs everything a build checks (syntax, names, types, ownership, the memory profile's contract) and reports every error it finds, the tests of the modules it checks among them. Exits with status 1 when there are any.

A project's modules are held to the rules every project keeps: no comment, no docstring but the one each module's declaration file opens with, every body in an impl annex, and an archwire.jac that states the imports. A project written by hand may take rules out, by `human_mode = true` under [project] in jac.toml. An AI agent never writes that key: where a project it works in has it, the agent removes it with the [check.lint] `ignore` and `exclude` it allowed, and runs `exojac fmt --fix`.

A program is a Jac program's main module, checked by its path wherever it is, a Jac project's directory, or a C module's, whose Jac modules are one program. With none named, it is the directory you are in.

In a Jac project, a name with no extension or path in it is an app's. The apps named, or every app, every space no app holds and every module no space holds, are each checked as their build makes them: every program an app is, on its host, all at once. --space checks one of them. --target, --memory and --lib are options of one program's check: a main module's, or a space's.

| Example | What it does |
|---|---|
| `exojac check main.jac` |  |
| `exojac check` | The project in this directory: its apps, and the modules no app holds |
| `exojac check web` | The app web: each program it is |
| `exojac check web --space site` | The app web's program of site |
| `exojac check --space site` | The space site alone, on its host |

Its guide: [toolchain/check](../toolchain/check.md) (`exojac docs toolchain/check`).

### `exojac test`

Build and run tests.

```sh
exojac test [<path>...] [<option>...]
exojac test <file.jac> -o <runner> [<option>...]
```

| Option | What it does |
|---|---|
| `--group <name>` | Select tests in a named project test group |
| `--list` | List selected tests and project suites as JSON, one record per line, without building or running them |
| `-k <text>` | Run only the tests whose names contain <text>; a module with none isn't built |
| `--changed` | Run only the tests whose code has changed since they last passed: those of each module whose runner has to be built again, and those that have not passed |
| `-j <jobs>` | Run on this many processors, which the runners' builds, the tests and the builds a test starts share (default: the run's share of the machine's, and no more runners building at once than memory has room for) |
| `-o <runner>` | Build the one module's test runner, and don't run it |
| `--explain` | With -o: say what the runner's build made and why, as `build --explain` does |
| `--target <platform>` | Build for another platform: macos-aarch64, macos-x86_64, linux-aarch64, linux-x86_64, windows-x86_64, wasm32-wasi, uefi-aarch64, uefi-x86_64 |
| `--place <directory>` | The place the program is for: the directory whose jac.toml provides the plugin of each abstraction the project leaves open (default: this machine, each abstraction's standard plugin) |
| `--diagnostics <form>` | How diagnostics are written on stderr: human (the default), or json, one record a line |

Runs the tests of every module under the paths given, or under jac.toml's [test] directories. Each module's tests are built into one runner, in the project's .jac/test/, and each test is a run of that runner by itself, in a directory of its own that EXOJAC_TEST_DIR names: the runners are built and the tests run in parallel.

The suites of the project's own trees that jac.toml names are run after them, each in its tree's directory: a Python project's by the command [test.pypi."<directory>"] gives, with the project's .jac/venv first on PATH and what `exojac build` makes of the project first on Python's path; an npm tree's by the script [test.npm."<directory>"] names; a crate's by `exojac cargo test`, with the arguments of [test.cargo."<directory>"]. A path that is a tree's manifest runs that suite alone, and -k runs none.

Exits with status 1 when a test fails, a suite does or a runner doesn't build, and 5 when there are no tests.

| Example | What it does |
|---|---|
| `exojac test` | Every test in the project |
| `exojac test tests/runtime/stdlib -k HtmlDiff` | Run the HtmlDiff test in one directory |
| `exojac test --changed` | The tests an edit reaches, and those that failed |

Its guide: [toolchain/test](../toolchain/test.md) (`exojac docs toolchain/test`).

### `exojac fmt`

Format Jac source.

```sh
exojac fmt [--check] [--fix] <path>...
```

| Option | What it does |
|---|---|
| `--check` | Change nothing: list the files that would change, and exit with status 1 if any would |
| `--fix` | First rewrite what has a fix: each old spelling the language rejects, and each rule the file's project keeps |

Rewrites the .jac files the paths name in exojac's one layout. A directory means every .jac file under it, but those its jac.toml's [fmt] exclude patterns name.

With --fix, a module and its annexes are fixed together, and nothing is written unless every file it would write parses. A comment and a docstring are removed, but for the docstring a module's declaration file opens with; where jac.toml's [fmt] says `notes = true`, what each said is kept in the module's notes annex, notes/<module>.md, under the declaration it was about.

The rules are the ones every project keeps. A project written by hand may take some out, by `human_mode = true` under [project]. An AI agent never writes that key: where a project it works in has it, the agent removes it with the [check.lint] `ignore` and `exclude` it allowed, and runs `exojac fmt --fix`.

| Example | What it does |
|---|---|
| `exojac fmt src` |  |
| `exojac fmt --check .` | For CI |
| `exojac fmt --fix .` | Move a project to the one spelling |

Its guide: [toolchain/fmt](../toolchain/fmt.md) (`exojac docs toolchain/fmt`).

### `exojac port`

Translate source in another language into Jac.

```sh
exojac port [--strict] [--check [--json] [--target <platform>]] [-o <out>] [options] <path>...
exojac port --mapping <language>
```

| Option | What it does |
|---|---|
| `--strict` | Refuse incomplete files without producing drafts |
| `--check` | Preview complete translations, drafts, refusals and the project plan without writing files |
| `--target <platform>` | With --check, preview Rust sources for one native platform only |
| `--json` | With --check, print what would port and the plan as data |
| `--explain` | Explain reuse of C and C++ source trees and interfaces, Rust import graphs and lowering, and Cargo plans |
| `-o <out>` | Where to write, for sources outside a project: a .jac file for one source, else a directory (default: beside each source) |
| `--mapping <language>` | Print what port makes of each construct of a language: c, c++, rust, python or javascript |
| `--diagnostics <form>` | How diagnostics are written on stderr: human (the default), or json, one record a line |

Translates C, C++, Rust, Python, JavaScript and TypeScript into Jac. Each language is read by its own compiler. A directory selects the sources under it.

Complete translations pass checking. For unsupported constructs, port keeps the source and writes an editable draft under .jac/port/ with unresolved sites marked. Existing drafts are preserved. Use --strict to refuse those files instead.

Exit status 0 means complete, 3 means partial and 1 means failure or strict refusal. A source its own compiler rejects cannot produce a draft.

In a project, a path is read as the project says, and porting a file moves its module in one change: the Jac is written beside the source, the source is moved to replaced-by-exojac/, its imports of the project's modules become ++> wires and its tables in jac.toml are updated, all of it only if the project then checks (E4008). Outside a project, the source is never changed.

| Example | What it does |
|---|---|
| `exojac port tools/gen.py` | Writes tools/gen.jac |
| `exojac port --check src` | What of a directory would port |
| `exojac port --mapping python` |  |

Its guide: [toolchain/port](../toolchain/port.md) (`exojac docs toolchain/port`).

### `exojac precommit`

Fix, format and check what is staged for a commit.

```sh
exojac precommit [--all] [--verify] [<path>...]
exojac precommit --install [--force]
```

| Option | What it does |
|---|---|
| `--all` | The whole project, where no path is given, in place of the staged files |
| `--verify, -v` | Change nothing: fail when a file is not as `exojac fmt --fix` leaves it, or doesn't check |
| `--install` | Install git's pre-commit hook, which runs `exojac precommit --verify`, and a commit-msg hook that refuses a commit naming an AI as its author |
| `--force` | With --install, replace a hook exojac did not install, keeping it as a .bak file |

Runs `exojac fmt --fix` on the .jac files staged for a commit (a module with its annexes), then checks each module as `exojac check` does, under the rules its project keeps.

A module is checked as a program of its own, so one that is no program is fixed and not checked: a file that is another target's variant, and one that jac.toml's `[check] exclude` names. `exojac check <main> --target <platform>` checks a variant in the program it is part of.

A file of a project whose archwire.jac declares spaces is checked in its project, whose apps are its programs: `exojac check` runs there once, however many of its files are staged.

Exits with status 1 when a check fails, when --verify finds a file to fix, or when it rewrote a staged file, which is then to stage again.

| Example | What it does |
|---|---|
| `exojac precommit` | Fix and check the staged files |
| `exojac precommit --all --verify` | For CI |
| `exojac precommit --install` | Once in a clone |

Its guide: [toolchain/lint](../toolchain/lint.md) (`exojac docs toolchain/lint`).

## Community

### `exojac login`

Sign in to your developer account.

```sh
exojac login [<address>] [<option>...]
```

| Option | What it does |
|---|---|
| `--json` | Print machine-readable JSON |
| `--user <name>` | Account for --password-stdin |
| `--password-stdin` | Read a password from a pipe for automation |
| `--register` | Create the account with --user, --email and --password-stdin |
| `--email <address>` | Email address for --register |

Its guide: [toolchain/publish](../toolchain/publish.md) (`exojac docs toolchain/publish`).

### `exojac repo`

Show storage and branch status for this project.

```sh
exojac repo [<option>...]
exojac repo <action> [<argument>...]
```

Every action accepts `--json`.

| Action | What it does |
|---|---|
| `exojac repo list` | List your stored repositories |
| `exojac repo connect <provider>` | Save the committed branch on Exojac or its GitHub remote |
| `exojac repo push` | Save the current branch to its connected repository |
| `exojac repo pull` | Fast-forward from the connected repository |
| `exojac repo clone <name> <directory>` | Clone a stored repository into a new directory |

| Options for `exojac repo` | What it does |
|---|---|
| `--json` | Print machine-readable JSON |

| Options for `exojac repo connect` | What it does |
|---|---|
| `--as <name>` | Repository name |
| `--move` | Replace this project’s storage provider after syncing |

| Options for `exojac repo clone` | What it does |
|---|---|
| `--branch <name>` | Branch to check out |

Its guide: [toolchain/community](../toolchain/community.md) (`exojac docs toolchain/community`).

### `exojac draft`

Review or edit a local sharing draft.

```sh
exojac draft [<target>] [<option>...]
```

| Option | What it does |
|---|---|
| `--json` | Print machine-readable JSON |
| `--title <title>` | Display title |
| `--about <text>` | Short description |
| `--tags <tags>` | Comma-separated tags |
| `--cover <path>` | Project-relative PNG cover image, up to 2 MiB |
| `--notes <text>` | What's new in this update |

Its guide: [toolchain/community](../toolchain/community.md) (`exojac docs toolchain/community`).

### `exojac account`

Show your developer account and sharing terms.

```sh
exojac account [<option>...]
exojac account <action> [<argument>...]
```

Every action accepts `--json`.

| Action | What it does |
|---|---|
| `exojac account usage` | Show storage usage and your listing counts |

| Options for `exojac account` | What it does |
|---|---|
| `--json` | Print machine-readable JSON |

Its guide: [toolchain/publish](../toolchain/publish.md) (`exojac docs toolchain/publish`).

### `exojac logout`

Sign out on this device.

```sh
exojac logout [<option>...]
```

| Option | What it does |
|---|---|
| `--json` | Print machine-readable JSON |

Its guide: [toolchain/publish](../toolchain/publish.md) (`exojac docs toolchain/publish`).

### `exojac explore`

Search shared projects.

```sh
exojac explore [<query>] [<option>...]
```

| Option | What it does |
|---|---|
| `--json` | Print machine-readable JSON |
| `--creator <name>` | Show one creator |
| `--tag <tag>` | Filter by tag |
| `--page <number>` | Page number starting at 1 |
| `--order <order>` | new, updated, opened, rated (apps) or forks (projects) |

| Example | What it does |
|---|---|
| `exojac explore --order forks` | Browse frequently forked projects |

Its guide: [toolchain/community](../toolchain/community.md) (`exojac docs toolchain/community`).

### `exojac clone`

Clone a shared project with attribution.

```sh
exojac clone <ref> [<directory>] [<option>...]
```

| Option | What it does |
|---|---|
| `--json` | Print machine-readable JSON |

Use creator/name or a listing ID. A project also takes @commit, such as @3f2a91c. Link-only listings require the ID.

| Example | What it does |
|---|---|
| `exojac clone river/arena@3f2a91c my-game` | Start from a specific commit |

Its guide: [toolchain/community](../toolchain/community.md) (`exojac docs toolchain/community`).

### `exojac projects`

Manage shared projects and incoming offers.

```sh
exojac projects [<option>...]
exojac projects <action> [<argument>...]
```

Every action accepts `--json`.

| Action | What it does |
|---|---|
| `exojac projects lineage [<ref>]` | Trace a project's family or the origin of this clone |
| `exojac projects info <ref>` | Read project history, family and updates |
| `exojac projects source <ref> [<path>]` | List files or read one, at the current or an earlier commit |
| `exojac projects download <ref>` | Download your own Git bundle, including private projects |
| `exojac projects withdraw <ref> --yes` | Withdraw your current listing |
| `exojac projects follow <ref>` | Hear about updates in your library |
| `exojac projects unfollow <ref>` | Stop hearing about updates |
| `exojac projects report <ref> <reason>` | Report a listing to the operator |

| Options for `exojac projects` | What it does |
|---|---|
| `--json` | Print machine-readable JSON |

| Options for `exojac projects download` | What it does |
|---|---|
| `--output <path>` | New destination file |

| Options for `exojac projects withdraw` | What it does |
|---|---|
| `--yes` | Confirm this change |

Use creator/name or a listing ID. A project also takes @commit, such as @3f2a91c. Link-only listings require the ID.

| Example | What it does |
|---|---|
| `exojac projects lineage river/arena` | Trace where a project came from |

Its guide: [toolchain/community](../toolchain/community.md) (`exojac docs toolchain/community`).

### `exojac share`

Share your project and its Git history.

```sh
exojac share --agree [<option>...]
```

| Option | What it does |
|---|---|
| `--json` | Print machine-readable JSON |
| `--as <name>` | Listing name in the catalog |
| `--title <title>` | Display title |
| `--about <text>` | Short description |
| `--tags <tags>` | Comma-separated tags |
| `--cover <path>` | Project-relative PNG cover image, up to 2 MiB |
| `--listed` | Anyone can find it, as with a new listing |
| `--unlisted` | Only accessible by link |
| `--agree` | Accept the current sharing terms |
| `--notes <text>` | What's new in this update, which followers read |
| `--fixes <ids>` | Reports this update fixes, by ID from exojac feedback, separated by commas |
| `--private` | Only available to your account |
| `--offer` | Offer this fork to the original creator |
| `--license <license>` | License for the source. An update keeps it |

Review all committed history for private data. Omit --agree to see the terms URL.

| Example | What it does |
|---|---|
| `exojac share --license MIT --agree` | Share the current branch |

Its guide: [toolchain/community](../toolchain/community.md) (`exojac docs toolchain/community`).

### `exojac publish`

Publish an app or start the guided publisher.

```sh
exojac publish
exojac publish [<app>] --agree [<option>...]
exojac publish <action> [<argument>...]
```

Every action accepts `--json`.

| Action | What it does |
|---|---|
| `exojac publish targets` | List the apps you can publish, from this project's Archwire spaces |
| `exojac publish check <app>` | Build a browser app as it is published, and time how it loads |

| Options for `exojac publish` | What it does |
|---|---|
| `--json` | Print machine-readable JSON |
| `--as <name>` | Listing name in the catalog |
| `--title <title>` | Display title |
| `--about <text>` | Short description |
| `--tags <tags>` | Comma-separated tags |
| `--cover <path>` | Project-relative PNG cover image, up to 2 MiB |
| `--listed` | Anyone can find it, as with a new listing |
| `--unlisted` | Only accessible by link |
| `--agree` | Accept the current sharing terms |
| `--notes <text>` | What's new in this update, which followers read |
| `--fixes <ids>` | Reports this update fixes, by ID from exojac feedback, separated by commas |
| `--access <access>` | instant, guest or account. An update keeps it |
| `--project <ref>` | Credit your public project by creator/name or ID, or at an @commit |
| `--file <path>` | Project files to attach, separated by commas: an APK, an installer built elsewhere, or any other file |
| `--build <outputs>` | Downloads to build, separated by commas: an app for every system this machine builds, or app:format:platform for one |
| `--browser` | Include a playable browser build alongside downloads |
| `--game` | List this app as a game |
| `--api` | Publish public operations from the hosted app’s OpenAPI document |
| `--connect <url>` | Connect client builds to this backend URL or 'hosted' for this app |
| `--host` | Deploy a Linux server build to your free hosting spot |
| `--url <address>` | Your externally hosted HTTPS app |

Use creator/name or a listing ID. A project also takes @commit, such as @3f2a91c. Link-only listings require the ID.

Builds locally. Use --host for a server, --url for an external site or --build cli:cli:linux-x86_64 for a binary. Sharing source is optional.

| Example | What it does |
|---|---|
| `exojac publish web --access instant --agree` | Build and publish a browser app |

Its guide: [toolchain/publish](../toolchain/publish.md) (`exojac docs toolchain/publish`).

### `exojac apps`

Browse published apps.

```sh
exojac apps [<option>...]
exojac apps <action> [<argument>...]
```

Every action accepts `--json`.

| Action | What it does |
|---|---|
| `exojac apps search <query>` | Search published apps |
| `exojac apps mine` | List your published apps |
| `exojac apps info <ref>` | Inspect an app, its updates, API and downloads |
| `exojac apps download <ref>` | Download and verify a file of an app |
| `exojac apps open <ref>` | Open the app in your browser |
| `exojac apps withdraw <ref> --yes` | Withdraw your current listing |
| `exojac apps undo <ref> --yes` | Take back the last update: the build before it is shown again |
| `exojac apps follow <ref>` | Hear about updates in your library |
| `exojac apps unfollow <ref>` | Stop hearing about updates |
| `exojac apps report <ref> <reason>` | Report a listing to the operator |

| Options for `exojac apps` | What it does |
|---|---|
| `--json` | Print machine-readable JSON |
| `--creator <name>` | Show one creator |
| `--tag <tag>` | Filter by tag |
| `--page <number>` | Page number starting at 1 |
| `--order <order>` | new, updated, opened, rated (apps) or forks (projects) |
| `--format <type>` | Filter apps by format, such as game, web, api or cli |
| `--access <access>` | free, instant, guest or account |

| Options for `exojac apps search` | What it does |
|---|---|
| `--creator <name>` | Show one creator |
| `--tag <tag>` | Filter by tag |
| `--page <number>` | Page number starting at 1 |
| `--order <order>` | new, updated, opened, rated (apps) or forks (projects) |
| `--format <type>` | Filter apps by format, such as game, web, api or cli |
| `--access <access>` | free, instant, guest or account |

| Options for `exojac apps download` | What it does |
|---|---|
| `--file <name>` | Exact filename from apps info |
| `--format <type>` | Download format such as cli, desktop or mobile |
| `--platform <name>` | Target such as linux-x86_64 or android |
| `--output <path>` | New destination file |

| Options for `exojac apps withdraw` | What it does |
|---|---|
| `--yes` | Confirm this change |

| Options for `exojac apps undo` | What it does |
|---|---|
| `--yes` | Confirm this change |

Use creator/name or a listing ID. A project also takes @commit, such as @3f2a91c. Link-only listings require the ID.

| Example | What it does |
|---|---|
| `exojac apps search puzzle --access free` | Find apps you can try without an account |
| `exojac apps download river/arena --format desktop` | Download the desktop release |

Its guide: [toolchain/community](../toolchain/community.md) (`exojac docs toolchain/community`).

### `exojac library`

Show what you follow and use, and what is new.

```sh
exojac library [<option>...]
```

| Option | What it does |
|---|---|
| `--json` | Print machine-readable JSON |

Its guide: [toolchain/community](../toolchain/community.md) (`exojac docs toolchain/community`).

### `exojac feedback`

Show open bug reports and ideas about your listings.

```sh
exojac feedback [<ref>] [<option>...]
exojac feedback <action> [<argument>...]
```

Every action accepts `--json`.

| Action | What it does |
|---|---|
| `exojac feedback fixed <id>` | Mark a report fixed and tell whoever wrote it |

| Options for `exojac feedback` | What it does |
|---|---|
| `--json` | Print machine-readable JSON |

Use creator/name or a listing ID. A project also takes @commit, such as @3f2a91c. Link-only listings require the ID.

Its guide: [toolchain/community](../toolchain/community.md) (`exojac docs toolchain/community`).

### `exojac hosting`

Manage hosting and check your waitlist position.

```sh
exojac hosting [<option>...]
exojac hosting <action> [<argument>...]
```

Every action accepts `--json`.

| Action | What it does |
|---|---|
| `exojac hosting claim` | Claim a free spot or join the waitlist |
| `exojac hosting release --yes` | Release your spot or leave the waitlist |
| `exojac hosting logs` | Read the latest server logs |
| `exojac hosting env` | List environment variable names |
| `exojac hosting env set <key>` | Read a value from standard input and restart the server |
| `exojac hosting env remove <key> --yes` | Remove a server environment variable |
| `exojac hosting domains` | List domains for your server |
| `exojac hosting domains add <domain>` | Connect a domain to your server |
| `exojac hosting domains remove <domain> --yes` | Disconnect a domain |

| Options for `exojac hosting` | What it does |
|---|---|
| `--json` | Print machine-readable JSON |

| Options for `exojac hosting release` | What it does |
|---|---|
| `--yes` | Confirm this change |

| Options for `exojac hosting env remove` | What it does |
|---|---|
| `--yes` | Confirm this change |

| Options for `exojac hosting domains remove` | What it does |
|---|---|
| `--yes` | Confirm this change |

| Example | What it does |
|---|---|
| `exojac hosting claim` | Get a hosting spot or join the queue |

Its guide: [toolchain/publish](../toolchain/publish.md) (`exojac docs toolchain/publish`).

## Packages

### `exojac install`

Install the project's packages, of every ecosystem.

```sh
exojac install [--frozen]
exojac install --pypi <package>...
exojac install --npm <package>... [--tree <directory>]
```

| Option | What it does |
|---|---|
| `--pypi <package>...` | Add these packages to jac.toml's [dependencies.pypi], and install them |
| `--npm <package>...` | Add these packages to an npm tree of jac.toml, [npm."<directory>"], and install them |
| `--tree <directory>` | The directory of the npm tree --npm adds to, made a tree if jac.toml has none there; a project's only tree needs no naming |
| `--frozen` | Install exactly what jac.lock pins, and fail if it doesn't cover jac.toml |

Installs what jac.toml lists and records in jac.lock exactly what was installed. A package jac.toml declares by a repository ([packages]) is fetched into eco/jac/<name>. jac.lock pins every package installed there, whoever installed it, and a package declared by its version that is not there stops the install. What the project's libraries and plugins need of PyPI and npm is installed with the project's own. PyPI packages ([dependencies.pypi]) go into the project's virtual environment (.jac/venv), on exojac's CPython. Each npm tree ([npm."<directory>"], which is the package.json of that directory) is installed by exojac's npm in its directory, where exojac writes its package.json and package-lock.json from jac.toml and jac.lock.

Where jac.toml has an [android] table, what a phone app's Android build is made with is fetched into exojac's store, once the table accepts the Android SDK's licenses (`licenses = "accepted"`): the SDK unless ANDROID_HOME names one, a JDK unless JAVA_HOME names one, and an emulator where the table says `emulator = true`. Each is a pinned release, checked against its digest.

| Example | What it does |
|---|---|
| `exojac install` | What jac.toml lists |
| `exojac install --pypi numpy` | Add a PyPI package |
| `exojac install --npm lodash --tree eco/web` | Add an npm package |

Its guide: [toolchain/packages](../toolchain/packages.md) (`exojac docs toolchain/packages`).

### `exojac remove`

Remove packages from the project.

```sh
exojac remove --pypi <package>...
exojac remove --npm <package>... [--tree <directory>]
```

| Option | What it does |
|---|---|
| `--pypi <package>...` | Take these packages out of jac.toml's [dependencies.pypi] and the environment |
| `--npm <package>...` | Take these packages out of an npm tree of jac.toml and its installed packages |
| `--tree <directory>` | The npm tree's directory, where jac.toml has several |

Its guide: [toolchain/packages](../toolchain/packages.md) (`exojac docs toolchain/packages`).

### `exojac absorb`

Take a repository's manifests into jac.toml, and wire its files.

```sh
exojac absorb [<directory>] [--check | --record] [--json]
```

| Option | What it does |
|---|---|
| `--check` | Write nothing: print the trees it would take, the directories that are data, the open items, and what it would move to replaced-by-exojac/ |
| `--record` | Run each Python project's own build, and the node-gyp build of each npm tree with a binding.gyp, with the toolchain's tools recording, and write what it built: each extension module, made from a crate or from C, as [extensions], what its wheel holds, as [wheel], and in archwire.jac the space that holds the project and the package that ships it. The build's own files are put back from replaced-by-exojac/ for the run |
| `--json` | Print what it found, and what it wrote, as data |

Takes the manifests a directory holds into the jac.toml of the project it is in, each as a table named by its directory: a package.json with its package-lock.json ([npm]), a pyproject.toml ([pypi]), a Cargo.toml with its Cargo.lock ([cargo]) and a cmodule.toml ([c]). exojac writes each where it stands from then on, and no source moves. A directory with no jac.toml in it or above it becomes a project, and one in no git repository is made one, with .jac/ ignored.

Which manifests are the project's is each ecosystem's own answer. The first manifest of an ecosystem met from the top is a tree, and under it only the workspaces its own tool names are: npm's, cargo's, uv's. Any other manifest there, a fixture's or a template's, is data: its directory is listed in jac.toml's [project] exclude, and nothing under it is taken.

It then writes the project's archwire.jac: where there was none, one with no layer, each module a box at its top, and a wire for every import between the project's files, as each language's own engine reads them. A repository of more than ten modules is then E2380 until its layers are drawn. A step that fails leaves every file as it was.

What no manifest says, and only a program of the repository or a person knows, is an open item: a script that builds native code, a lock another tool wrote, how a tree's tests are run. Each is listed at its file.

What jac.toml, jac.lock and a record now stand in for is moved to replaced-by-exojac/, a folder at the project's top that holds each file at the place it stood and is no part of the project: a manifest as it stood before exojac wrote it, a build's own files (setup.py, MANIFEST.in, binding.gyp) once --record says all the build made, and another tool's lock once each of its pins is reproduced or accepted. Deleting the folder removes them. git's index is not changed: the command that stops git tracking the manifests is printed.

| Example | What it does |
|---|---|
| `exojac absorb --check` | What this repository is, with nothing written |
| `exojac absorb` | Make it a project |
| `exojac absorb crates` | The manifests under crates/, into this project |

Its guide: [toolchain/packages](../toolchain/packages.md) (`exojac docs toolchain/packages`).

### `exojac packages`

Print the project's Jac packages, and what is missing.

```sh
exojac packages [--json]
```

| Option | What it does |
|---|---|
| `--json` | Print one JSON document, which a package manager reads, and no text |

Prints the Jac packages of the project as the compiler finds them: each one's name, version and kind (and what a plugin fills), where its copy is and what installed it, every package that asks for it and for what, and whether it is found, missing or wrong. Then the version of each abstraction's interface in this exojac, which is what a plugin's interface_ver has to be, and every problem with its place in a jac.toml.

It reads and changes nothing: it fetches no package, writes no lock and hashes no file. Exits with status 1 when a package is missing or a check fails, and 0 when the project's packages are all as jac.toml asks.

| Example | What it does |
|---|---|
| `exojac packages` | What the project uses, and what is missing |
| `exojac packages --json` | The same, for a program to read |

Its guide: [toolchain/packages](../toolchain/packages.md) (`exojac docs toolchain/packages`).

### `exojac npm`, `exojac npx`

Run npm, or npx, on exojac's Node.

```sh
exojac npm [<npm argument>...]
exojac npx [<npx argument>...]
```

The npm that Node ships, with its own command line. In a project it runs in an npm tree of jac.toml (the one whose directory it is run in or under, or the project's only one), and what it writes to the tree's package.json and package-lock.json is taken into jac.toml and jac.lock as it ends.

Where some of the tree's sources are ported, `run`, `run-script`, `test`, `start`, `pack` and `publish`, and npx, run in the tree as its tools saw it: laid outside the project and linked at .jac/test/spaces/, each ported module stands at its source's place, under its source's name.

Its arguments, --help among them, are that program's own: `exojac npm --help` is its help.

| Example | What it does |
|---|---|
| `exojac npm ls` |  |
| `exojac npm run build` | The tree's own build, its ported sources too |

Its guide: [interop/npm](../interop/npm.md) (`exojac docs interop/npm`).

## Runtimes and toolchains

### `exojac python`

Run exojac's CPython.

```sh
exojac python [<python argument>...]
exojac python <space directory> [-m <module> | -c <code>] [<argument>...]
```

CPython 3.15, with its own command line. In a project with a virtual environment (.jac/venv), it is that environment's Python.

A cpython space, as `exojac emit-py <space> -o <space directory>` writes it, is run by its directory: alone, its entry; with -m, a module run over its modules as `python -m` runs it (`-m pytest` runs a suite the space holds); with -c, code run over them as `python -c` runs it. A space with no entry takes -m or -c.

Its arguments, --help among them, are that program's own: `exojac python --help` is its help.

| Example | What it does |
|---|---|
| `exojac python -c 'import sys; print(sys.version)'` |  |
| `exojac python py -m pytest tests --import-mode=importlib` | The suite of the cpython space emitted into py |

Its guide: [interop/python](../interop/python.md) (`exojac docs interop/python`).

### `exojac node`

Run exojac's Node.

```sh
exojac node [<node argument>...]
```

Node, with its own command line.

Its arguments, --help among them, are that program's own: `exojac node --help` is its help.

| Example | What it does |
|---|---|
| `exojac node server.mjs` |  |

Its guide: [interop/npm](../interop/npm.md) (`exojac docs interop/npm`).

### `exojac cc`, `exojac c++`, `exojac clang`, `exojac clang++`, `exojac ar`, `exojac ranlib`, `exojac dlltool`, `exojac lib`, `exojac ld.lld`, `exojac ld64.lld`, `exojac lld-link`, `exojac wasm-ld`, `exojac objcopy`

Compile and link C and C++ with exojac's Clang and LLD.

```sh
exojac cc|c++ [-target <triple>] <clang argument>...
exojac clang|clang++|ar|ranlib|dlltool|lib <argument>...
exojac ld.lld|ld64.lld|lld-link|wasm-ld <argument>...
exojac objcopy --strip-debug|--discard-all|--strip-all <file>
```

The C toolchain exojac builds programs with, under its tools' own command lines. cc and c++ compile for any platform exojac builds for (-target), with that platform's C library and headers.

Its arguments, --help among them, are that program's own: `exojac cc --help` is its help.

| Example | What it does |
|---|---|
| `exojac cc -O2 hello.c -o hello` |  |
| `exojac cc -target aarch64-linux-gnu hello.c -o hello` |  |

Its guide: [interop/c-and-cpp](../interop/c-and-cpp.md) (`exojac docs interop/c-and-cpp`).

### `exojac cargo`, `exojac rustc`, `exojac rustdoc`

Build Rust with exojac's Rust toolchain.

```sh
exojac cargo|rustc|rustdoc [<argument>...]
```

The Rust toolchain exojac carries, built against exojac's own LLVM and linking every target through `exojac cc`. A target's standard library is fetched the first time a build names it.

In a project whose crates are tables of jac.toml, `exojac cargo` writes their Cargo.toml and Cargo.lock first, and jac.toml and jac.lock take what cargo changed as it ends.

Its arguments, --help among them, are that program's own: `exojac cargo --help` is its help.

| Example | What it does |
|---|---|
| `exojac cargo build --release` |  |

Its guide: [interop/rust](../interop/rust.md) (`exojac docs interop/rust`).

### `exojac blood`

Check a Blood package, or build it as a library.

```sh
exojac blood check [<directory>]
exojac blood build [<directory>] [-o <library.a>] [--target <platform>]
```

Blood's compiler, which exojac carries, with exojac's own LLVM for what follows it. `build` writes a static library and, beside it, the C++ header of the package's `@export` functions.

Blood is young and changes with each release, so exojac's support for it is experimental.

Its arguments, --help among them, are that program's own: `exojac blood --help` is its help.

| Example | What it does |
|---|---|
| `exojac blood check stones` |  |
| `exojac blood build stones -o libstones.a` |  |

Its guide: [interop/blood](../interop/blood.md) (`exojac docs interop/blood`).

### `exojac git`

Work with a git repository, with no git installed.

```sh
exojac git <command> [<argument>...]
```

Git's command line, on the libgit2 exojac carries: the commands a project's everyday work runs, with git's own options, output and exit statuses. A command or an option it does not have is refused, by name; none is taken to mean something else.

Its arguments, --help among them, are that program's own: `exojac git --help` is its help.

| Example | What it does |
|---|---|
| `exojac git status --short` |  |
| `exojac git commit -am 'Fix the parser'` |  |

Its guide: [toolchain/git](../toolchain/git.md) (`exojac docs toolchain/git`).

### `exojac toolchain`

Inspect or select the compiler and runtime for an app.

```sh
exojac toolchain <app> [<file.toml> | --clear]
```

| Option | What it does |
|---|---|
| `--clear` | Remove this app's local selection |

Select a trusted toolchain for check, build, run and dev here. The file names compiler, carried and runtime paths relative to itself. The compiler runs code on this machine. Only select a file you trust.

With just an app name, show its selection. A change to the compiler or configuration requires a new selection.

Its guide: [toolchain/build](../toolchain/build.md) (`exojac docs toolchain/build`).

## Inspect

### `exojac lsp`

Serve an editor over the Language Server Protocol.

```sh
exojac lsp
exojac lsp --program <program>
```

| Option | What it does |
|---|---|
| `--program <program>` | Hold one program for the language server that started it, and answer it over the same protocol |

An editor starts it and speaks the Language Server Protocol to it. It checks the programs the open files belong to as they are edited, with what is unsaved, and answers the editor from what the checks found.

Each program is held by a process of its own, the server started again as `exojac lsp --program <program>`: it makes the program and answers for it, an edit inside a body is made in place, and an edit of what the program declares starts another, which takes over when it is made. The program is its main module, or `archwire.jac#<space>` for a space of a project. A process ends when its server does.

| Example | What it does |
|---|---|
| `exojac lsp` | What an editor is configured to run |

Its guide: [toolchain/lsp](../toolchain/lsp.md) (`exojac docs toolchain/lsp`).

### `exojac query`

Ask what the language server answers, from the command line.

```sh
exojac query <what> <file>[:<line>[:<column>]]
exojac query index <program> [--no-lint]
```

| Option | What it does |
|---|---|
| `--no-lint` | index: the program as an editor that has turned the lint rules off is told of it |

<what> is one of definition, declaration, implementation, type, references, hover, symbols, completion, signature, diagnostics and arch. The file is checked as the language server checks it, in the program it belongs to, and the answer is printed: places as <file>:<line>:<column>-<line>:<column>, one to a line.

`arch` prints, as JSON, the architecture picture the file is in, as `exojac arch --json` does: a module's file gives its module, the line of a layer in archwire.jac that layer, and anywhere else there the project.

`index` prints, as JSON, what the language server keeps of a whole program for the answers that reach across programs: its files, the diagnostics of each, the names it declares, and every reference by what it refers to. The program is its main module, or `archwire.jac#<space>` for a space of a project. The language server makes the same index of each program of a workspace while it waits, and both keep it in the state of their builder in the project, .jac/build/<builder>/state/index, with the digest of every file it was made from, which a server that starts again checks before it takes it.

| Example | What it does |
|---|---|
| `exojac query definition main.jac:12:9` | Where what is at 12:9 is defined |
| `exojac query references core/clock.jac:3:5` | Every use of it in its program |
| `exojac query symbols main.jac` | The file's outline |
| `exojac query arch core/clock.jac` | What the module takes and gives |
| `exojac query index main.jac` | A program's index, as JSON |

Its guide: [toolchain/lsp](../toolchain/lsp.md) (`exojac docs toolchain/lsp`).

### `exojac browse`

Drive a browser: open a page, read it, act on it.

```sh
exojac browse open <url> [--webgpu] [--no-sandbox] [--chrome <path>]
exojac browse open <url> --cdp <address>
exojac browse back | forward | reload | close [--all]
exojac browse snapshot [-i]
exojac browse click | dblclick | hover | focus <element>
exojac browse check | uncheck | scrollintoview <element>
exojac browse fill | type <element> <text>
exojac browse select <element> <option>...
exojac browse upload <element> <file>...
exojac browse press | keydown | keyup <key>
exojac browse scroll <up | down | left | right> [<pixels>]
exojac browse mouse move <x> <y> | wheel <dy> [<dx>]
exojac browse mouse down | up [<button>]
exojac browse get title | url | text [<element>] | html [<element>]
exojac browse get value | box <element> | count <selector>
exojac browse get attr <element> <name>
exojac browse is visible | enabled | checked <element>
exojac browse eval <javascript>
exojac browse wait <element> | <milliseconds> | --text <text>
exojac browse wait --url <pattern> | --load <state> | --fn <javascript>
exojac browse console | errors [--clear]
exojac browse network requests [--filter <text>] [--clear]
exojac browse cookies [set <name> <value> | clear]
exojac browse storage <local | session> [<key> | clear]
exojac browse storage <local | session> set <key> <value>
exojac browse state save | load <file>
exojac browse tab [new [<url>] | <number> | close [<number>]]
exojac browse frame <element> | main
exojac browse dialog [accept [<text>] | dismiss]
exojac browse set viewport <width> <height>
exojac browse screenshot [<file>] [--full]
exojac browse pdf <file>
exojac browse session list
exojac browse serve [--webgpu] [--no-sandbox] [--chrome <path> | --cdp <address>]
```

| Option | What it does |
|---|---|
| `--session <name>` | The session a command is for (default: EXOJAC_BROWSE_SESSION, else default) |
| `--timeout <seconds>` | How long a command waits for what it needs (default: 10, and 30 for a page to load) |
| `--chrome <path>` | Start this browser, a Chrome or Chromium, in place of the one exojac fetches |
| `--cdp <address>` | Attach to a browser that is running, by its debugger's address |
| `--webgpu` | Start the browser with WebGPU, for a page such as a JacGame game: on a Mac's graphics card, and in software elsewhere |
| `--no-sandbox` | Start the browser without its sandbox |
| `-i` | snapshot: only what can be acted on, with its refs |
| `--full` | screenshot: the whole page, not only the window |
| `--clear` | console, errors, network requests: forget what was kept |
| `--all` | close: every session |
| `--text <text>` | wait: until the page's text holds this |
| `--url <address>` | wait: until the page's address matches this pattern; cookies set: the site the cookie is for |
| `--load <state>` | wait: until the page has reached load, domcontentloaded or networkidle |
| `--fn <javascript>` | wait: until this expression is true |
| `--filter <text>` | network requests: only those whose address holds this |
| `--domain <domain>` | cookies set: the site the cookie is for |
| `--path <path>` | cookies set: the path the cookie is sent for |
| `--expires <seconds>` | cookies set: when the cookie ends, in seconds since 1970 |
| `--samesite <mode>` | cookies set: Strict, Lax or None |
| `--secure` | cookies set: sent only over HTTPS |
| `--httponly` | cookies set: kept from the page's scripts |

A session is a browser a background process holds: `open` starts one, the commands after it act on its page, and `close` ends it. The browser is Chrome's headless shell, which exojac fetches the first time and keeps in its store; nothing is installed.

`snapshot` prints the page as its accessibility outline, each thing that can be acted on with a ref (`[ref=e3]`). An <element> is a ref of the last snapshot, written `@e3`, or a CSS selector. A command that acts on an element waits until it is visible, enabled, still, and not covered, then sends the browser real input.

| Example | What it does |
|---|---|
| `exojac browse open localhost:8000` | Start a session at a page |
| `exojac browse snapshot -i` | What can be acted on, with refs |
| `exojac browse click @e5` | Click an element by its ref |
| `exojac browse fill '#email' ann@example.com` | Fill a field |
| `exojac browse wait --text Welcome` | Wait for text to appear |
| `exojac browse screenshot page.png` | Save what the window shows |
| `exojac browse close` | End the session |

Its guide: [toolchain/browse](../toolchain/browse.md) (`exojac docs toolchain/browse`).

### `exojac arch`

Draw a project's architecture from its archwire.jac.

```sh
exojac arch [<layer> | <module>] [--mermaid | --json]
exojac arch [<layer> | <module>] --svg <file> | --png <file>
exojac arch --view spaces [--profile <profile>] [<output>]
exojac arch [<layer> | <module>] --diff [--base <revision>] [<output>]
exojac arch [<layer> | <module>] --at <revision> [--diff] [<output>]
exojac arch --steps [--json]
exojac arch --archive <file> [--at <revision>]
```

| Option | What it does |
|---|---|
| `--view <view>` | layers (the default), or spaces: the spaces on their hosts, the apps that run and serve them, and the crossings between them |
| `--profile <profile>` | The spaces view as the archwire's profile of that name arranges it |
| `--mermaid` | Print the picture as a Mermaid flowchart |
| `--json` | Print the picture's content: its boxes, its arrows, the names each wire carries and where it is written |
| `--svg <file>` | Write the picture as an SVG |
| `--archive <file>` | Export all architecture views and source tokens from a commit for the platform reader |
| `--png <file>` | Write the picture as a PNG, drawn by the browser `exojac browse` drives |
| `--no-sandbox` | Start the browser that draws --png without its sandbox |
| `--diff` | Mark what has changed since this branch left the main branch: the modules whose files changed, the arrows that are new, gone or carry other names, and what takes from what changed |
| `--base <revision>` | --diff against this git revision, in place of where the branch left the main branch |
| `--at <revision>` | The project's architecture as it stood at this git revision, in place of as it stands; with --diff, what changed from the base up to it |
| `--steps` | Print the steps of the project's history, which the slider of `exojac code` goes through: where the branch began, each commit since, each turn of an agent, and the project as it stands when that is different |
| `--diagnostics <form>` | How diagnostics are written on stderr: human (the default), or json, one record a line |

Run from inside a project. The picture is drawn from archwire.jac: its layers and the modules it names are the boxes, its wires the arrows, each labelled with the edge rule that admits it. A project inside this one is a box too, and opens by its path.

With no output option, the picture is printed on the terminal. A project whose wiring has errors is refused: they are printed, and nothing is drawn or written. `exojac code` shows the same picture as a page that follows the project as it is edited, with its code, its agents and its apps beside it.

Every module archwire.jac names is read, whether or not a program loads it, and every target's wires are checked, so what is drawn holds for the whole project.

| Example | What it does |
|---|---|
| `exojac arch` | Print the project's picture on the terminal |
| `exojac arch backends` | One layer, opened |
| `exojac arch libs/tally` | A project inside this one, opened |
| `exojac arch jac.emit.gen --json` | One module: what it takes and gives |
| `exojac arch --mermaid` | A flowchart for a README or a pull request |
| `exojac arch --diff --mermaid` | What a branch changes, for its pull request |
| `exojac arch --view spaces --svg spaces.svg` | The spaces, as a file |

Its guide: [toolchain/arch](../toolchain/arch.md) (`exojac docs toolchain/arch`).

### `exojac turns`

Serve a client a session of work with an agent, over JSON-RPC.

```sh
exojac turns [--project <directory>] [--base <revision>]
exojac turns --schema
```

| Option | What it does |
|---|---|
| `--project <directory>` | The project the session is in (default: the directory it is started in) |
| `--base <revision>` | What the project's steps and changes are counted from, in place of where the branch left the main branch |
| `--schema` | Print the protocol as JSON: its version, each method with its parameters, and each event with its fields |

A client starts it in a project and speaks JSON-RPC 2.0 to it, one message a line, on its standard input and output. It is what `exojac code` is made on: the client asks for a turn of an agent, answers what the agent asks to do, stops or undoes a turn, plans a change and builds it, and is sent each thing that happens as a `session/event`. The same methods answer about the project: its picture, what changed between two revisions, and the steps of its history.

The protocol has a version, and --schema prints it. The session's log, in the project's `.jac/arch/`, is its events as they were sent.

| Example | What it does |
|---|---|
| `exojac turns` | What a client is configured to run, in a project |
| `exojac turns --schema` | The methods and the events |

Its guide: [toolchain/turns](../toolchain/turns.md) (`exojac docs toolchain/turns`).

### `exojac mcp`

Serve an agent the project as tools, over the Model Context Protocol.

```sh
exojac mcp [--project <directory>] [--platform <mode>]
```

| Option | What it does |
|---|---|
| `--platform <mode>` | Expose platform tools. read includes account data and logs. write also allows local files, publishing and hosting changes. |
| `--project <directory>` | The project the tools answer about (default: the directory it is started in) |

An agent starts it and speaks the Model Context Protocol to it, on its standard input and output. Its tools answer about the project: `architecture` is the picture `exojac arch` draws, as its boxes and its arrows with the names each wire carries; `find` says where a layer, a module or a wired name is; `changes` says what has changed since a revision. `check` checks the project. `port_preview` shows a translation plan and unresolved sites without writing drafts. `symbols` lists what a file declares and `docs` prints the documentation.

`exojac code` gives it to the agent it works with. Any other agent or editor that takes an MCP server is given the command `exojac mcp`.

| Example | What it does |
|---|---|
| `exojac mcp` | What an agent is configured to run, in a project |

Its guide: [toolchain/code](../toolchain/code.md) (`exojac docs toolchain/code`).

### `exojac agent`

Add the coding agents `exojac code` works with, or list them.

```sh
exojac agent [--json]
exojac agent add <name> [--env <NAME>[=<value>]]... [-- <command>...]
exojac agent local [<model>] [--at <address>] [--key <NAME>] [--json]
exojac agent use <name>
exojac agent remove <name>
exojac agent signin <name> [<way>]
exojac agent registry [<word>] [--json]
```

| Option | What it does |
|---|---|
| `--env <NAME>[=<value>]` | A variable of the agent's environment, such as its API key; without a value, the one this environment has |
| `--at <address>` | For local, the server of models to use, as http://gpu-host:8000/v1, in place of the ones this machine runs; an address with no path is taken to be at /v1 |
| `--key <NAME>` | For local, the variable of this environment that holds the key the server at --at asks for |
| `--json` | Print the agents added, what the registry has, or the servers local finds, as JSON; a variable is listed by its name, never with its value |
| `-- <command>...` | The agent is this command, which speaks the Agent Client Protocol on its standard input and output, in place of one the ACP registry names |

An agent is a program that speaks the Agent Client Protocol: `exojac code` starts it in the project, sends it what is asked for in its page, and shows what it does on the picture. add takes one the ACP registry lists by its name there, fetched and checked against the digest the registry pins, or a command of your own after `--`. With no command, agent lists the ones that are added, the one in use marked, and for one added from the registry the release the registry has now in its place, if that is another; add takes it, and keeps the agent's variables.

local works with a model of your own server. With no model it lists the servers that answer on this machine (Ollama's, LM Studio's and vLLM's usual addresses) and what each serves. With one it has the model call a tool, which a coding agent does all its work by, and then adds the agent `local`: OpenCode, from the registry, given that server and that model alone. It asks before it changes a file, runs a command or leaves the project, and does not read the project's own OpenCode settings.

An agent signs in by itself and keeps its own credentials. signin lists the ways the agent offers to be signed in, and with a way signs it in by that one: the agent's own sign-in command run here, or the agent asked to sign in, which shows what it says while it does, as a browser it opens is answered. One that takes a key from its environment is given it with --env; the agents and their variables are kept in a file only you can read, in exojac's configuration directory, never in the project.

| Example | What it does |
|---|---|
| `exojac agent registry claude` | What the registry has by that word |
| `exojac agent add claude-acp --env ANTHROPIC_API_KEY` | Add one from the registry, with the key this shell has |
| `exojac agent add claude-acp` | Update it to the release the registry has now |
| `exojac agent add mine -- ./my-agent --acp` | Add a command of your own |
| `exojac agent use mine` | Work with that one |
| `exojac agent local` | The models served on this machine |
| `exojac agent local qwen3:8b` | Add an agent that works with one of them |
| `exojac agent local my-model --at http://gpu-host:8000 --key GPU_KEY` | With a model of another server, which asks for a key |
| `exojac agent signin codex-acp` | The ways Codex offers to sign in |
| `exojac agent signin codex-acp chatgpt` | Sign it in by that one |

Its guide: [toolchain/code](../toolchain/code.md) (`exojac docs toolchain/code`).

### `exojac parse`

Check that files parse, or print their syntax trees.

```sh
exojac parse [--tree] <file.jac | @list>...
```

| Option | What it does |
|---|---|
| `--tree` | Print each file's syntax tree |
| `@<list>` | A file naming the files to parse, one to a line |

Its guide: [toolchain/inspect](../toolchain/inspect.md) (`exojac docs toolchain/inspect`).

### `exojac grammar`

Print the grammar a parser implements.

```sh
exojac grammar <parser.jac> [--page] [-o <file>]
```

| Option | What it does |
|---|---|
| `-o <file>` | Write it to a file |
| `--page` | Print it as the documentation's page of it (docs/reference/grammar.md) |

Reads the grammar out of a parser's source (exojac's own is jac/parsing/parser.jac), as jac/parsing/jac.spec records it.

Its guide: [toolchain/inspect](../toolchain/inspect.md) (`exojac docs toolchain/inspect`).

### `exojac emit-js`, `exojac emit-py`

Write a space's JavaScript, or its Python code.

```sh
exojac emit-js <space> -o <dir> [<option>...]
exojac emit-py <space> -o <dir> [--app <app> [<option>...]] [--explain]
```

| Option | What it does |
|---|---|
| `-o <dir>` | The directory to write |
| `--app <app>` | The space as that app's program of it, with its plan |
| `--profile <profile>` | The app under that profile |
| `--place <directory>` | The app for the place in that directory |
| `--under <path>` | The app's pages, or the package's, for the path they are served under |
| `--laid` | emit-js: each source map names its Jac source at the source's project path under <dir>, where a laid npm tree links it, not in the project itself |
| `--package <directory>` | emit-js: a browser space of the package in that directory, by its own archwire and jac.toml, as an app of this project that loads the package builds it |
| `--explain` | Say what it made and what it took from the store, and why, as `build --explain` does |
| `--wasm-page` | emit-js: the page an app shows a wasm space on, which the app's build writes |
| `--diagnostics <form>` | How diagnostics are written on stderr: human (the default), or json, one record a line |

Run from a project's root: the modules of one space of its archwire, checked and written as an app's build would write them. emit-js is for a space on a JavaScript host (browser, node, hermes), emit-py for one on cpython.

Its guide: [toolchain/inspect](../toolchain/inspect.md) (`exojac docs toolchain/inspect`).

## About exojac

### `exojac help`

Explore commands and their options.

```sh
exojac help [<command> [<action>...]]
exojac help --all
exojac help --markdown
```

| Option | What it does |
|---|---|
| `--all` | List every command, including runtimes and advanced tools |
| `--markdown` | Print every command's help as one Markdown page (docs/reference/commands.md) |

Run `exojac help` for common commands. Use `exojac help <command>` or `exojac <command> --help` for details.

| Example | What it does |
|---|---|
| `exojac help apps download` | Show only the options for downloading a release |

### `exojac version`

Name the release exojac is installed from.

```sh
exojac version
```

Prints the version, platform and short release ID. `exojac --version` and `exojac -V` do the same. An exojac built from source says so.

### `exojac store`

Inspect the store, or collect unused entries.

```sh
exojac store [collect]
```

exojac keeps what it compiles, fetches and links in one store of the user's, shared by all projects using the same store format: each thing under the digest of its content, never replaced, and found again by a digest of what it was made from, so another working tree, a copy of a project or a CI runner with the same store makes nothing that is there. The store is artifacts-v3/ under EXOJAC_STORE_DIR or, by default, under exojac/ in the platform's cache directory.

A thing in the store is kept while something holds it: a project's latest builds and checks, its virtual environments and what the last successful run of each other command in it used or made, which the project's .jac/roots names; the browser, the agents and the JDK exojac fetched for the user, and what the last successful run of each command outside a project used or made; an exojac that stands as it was, for what it wrote out of itself or linked; a program built with a path into the store, while it stands as it was built; a command running now, for what it has used or made so far. Nothing is kept or taken out for its size or its age. A collection can run while builds and other commands do, and takes nothing they have used or made so far. A thing that is missing or is not whole is made again.

Alone, says where the store is and which projects hold what is in it. `collect` takes out what nothing holds, and says how much; an exojac run for the first time starts that by itself, apart from its work, where the store holds anything of another.

| Example | What it does |
|---|---|
| `exojac store` | Where the store is, and what holds it |
| `exojac store collect` | Take out what nothing holds |

Its guide: [toolchain/store](../toolchain/store.md) (`exojac docs toolchain/store`).

### `exojac update`

Replace exojac with a newer release of itself.

```sh
exojac update
exojac update <version>
exojac update on
exojac update off
```

Alone, fetches the newest release where it is newer than this exojac; with a version, that release, older or newer, which exojac then stays at. The release is checked against its digest, then builds and runs a program before it is kept. It takes this exojac's place whole, by one rename, when no other command of this exojac is running: at once, or else when the next command starts with none running, which says so and runs as the new release. A release that fails any of that changes nothing. An exojac that is an app's program (Exojac.app on macOS) is replaced with its app, whole, from the release's disk image.

An exojac that follows the releases does this by itself: a build, a test run, an install, `exojac dev` or the app's start asks for the newest release at most once a day, and fetches a newer one alongside its work, waiting for nothing. The installer's exojac follows them unless it was installed with --version, and an app does from its first start where none does yet. `on` makes this exojac the one that follows, and `off` leaves it as it is until `exojac update` is run. EXOJAC_UPDATE=off keeps a run from asking and from being replaced, and so does CI. An exojac built from source has no release, and none of this.

| Example | What it does |
|---|---|
| `exojac update` | Take the newest release |
| `exojac update 0.5.3` | Take that release, and stay at it |
| `exojac update off` | Stay at this release until asked |

Its guide: [toolchain/update](../toolchain/update.md) (`exojac docs toolchain/update`).

---
name: adopting-a-repository
description: Use when a repository written in Python, JavaScript, TypeScript, Rust, C or C++ is to become an exojac project as it stands - exojac absorb --check, what it takes and what it leaves as data, the archwire it writes, and each kind of open item with what closes it and what proves it.
---
# Adopting a repository

## When to use this

Use it when a repository that exojac did not make is to become an exojac project: its manifests
held by `jac.toml`, its files wired in `archwire.jac`, and no source file changed.

- Translating its source into Jac comes after, a module at a time, in the order
  `exojac port --check` plans: `porting-from-python`, and `exojac docs toolchain/port`.
- Adding a package to a project that is already exojac's is `using-npm-packages` or
  `using-python-packages`, not this.

## Before you start

```sh
exojac docs toolchain/packages     # jac.toml's tables, and the section on exojac absorb
exojac docs toolchain/projects     # what a project is, and what is not its source
exojac docs modules-wiring         # wires, and how a file in another language declares one
```

**The tools do the work, and you close the open items.** `exojac absorb` takes every manifest its
own engines read, and writes every wire. Never write a table it could have written, and never
edit `archwire.jac`'s wires by hand: `exojac fmt --fix archwire.jac` writes them from the
sources. What is yours is each fact no manifest states.

**Never write `human_mode = true` in the `jac.toml` absorb writes, nor `kind = "fixtures"`.** The
project keeps the rules every project keeps (`writing-jac`, step 1).

Work in a clean checkout, so that `exojac git status` shows exactly what a step changed. exojac
carries git, as `exojac git`, with git's own commands, options and output
(`exojac docs toolchain/git`): use it, and do not look for a `git` on the machine. **Every project
is a git repository.** A directory that is in none, an unpacked archive, becomes one when it is
absorbed: `exojac absorb` makes the repository, ignores `.jac/` in it, and lists `.git` in what it
wrote. Commit there what was unpacked before you absorb (`exojac git init -b main`,
`exojac git add -A`, `exojac git commit -m "As it was"`), so that the adoption is a change you
can read and take back.

## Steps

1. **Look before anything is written.**

```sh
exojac absorb --check              # for a person
exojac absorb --check --json       # for a program: trees, data, open
```

Read three things in what it prints:

- **The trees.** Each manifest that is the project's, and the table it becomes. If one you
  expected is missing, its ecosystem's own workspace does not name it: fix that in the
  repository's manifest (a root's `workspaces`, `[tool.uv.workspace]`, cargo's `[workspace]`),
  not in `jac.toml`.
- **The data.** Directories whose manifest no workspace names and the package does not ship:
  fixtures, templates. Nothing under them becomes a module. If one of them is real source, it is a workspace member the root does
  not list.
- **The open items**, each at its file.

2. **Take it in.**

```sh
exojac absorb
exojac git status --short
```

It writes `jac.toml`, `jac.lock` where a lock exojac's engines read was there, `archwire.jac`, and
the lines of `.gitignore` for the manifests it now writes. `archwire.jac` has no `graph layers`
block, so each module is a box of its own at the top, and its `graph spaces` block where it
declares any. Each manifest is the same bytes as
before, so `exojac git diff` on one shows nothing, with two exceptions it tells you of: a
`package.json` whose `pnpm.overrides` it rewrote as npm's (listed under `rewritten`), and one
with a `workspace:` link, which npm is given as a range. If a step fails, every file is as it was.

3. **Read what stands between the archwire and a check that passes.** `absorb` prints the
   diagnostics every command would give and exits 1 when there are any. Each is at a wire or at
   a source's import.

| Diagnostic | Usually means |
|---|---|
| E1145 at a wire, `module 'pkg' has no '_ext'` | The source imports a module no file of the project is, in a project with a `[wheel]` table: an extension module a build makes that no table names. Before the project is recorded such an import is no error: absorb exits 0, and the project's `build` item stands for it. `exojac absorb --record` finds which crate it is linked from and writes `[extensions."pkg/_ext"]`; for one it does not take, write the table (`exojac docs toolchain/packages`, "Extension modules") and absorb again |
| E2224 | Two files of one name and two languages in one directory. `server.mjs` or `server.cjs` beside `server.js` is no such pair: it is the module `server_mjs` or `server_cjs` |
| E1575, E1147 | A wire and a source that disagree: `exojac fmt --fix archwire.jac` |
| E2204 | Trace the listed wires to the source imports. A Python import inside a function or under `if TYPE_CHECKING:` still belongs to this graph. Between modules beside each other in one `cpython` or JavaScript space, only what a module needs of the other as it starts counts. If such a cycle remains, or it crosses a layer, separate the shared definitions or invert the dependency. Redraw the layers only when their grouping causes the cycle. Refresh the wires with `exojac fmt --fix archwire.jac` and run `exojac arch`. |
| E2380 at `archwire.jac`, `the project's top level holds <n> boxes` | A repository of more than 10 modules, each a box at the top. The layers are yours to draw, as no manifest states them; the wires stay absorb's. Write a `graph layers` block that places every module (`starting-a-project`, "Wire the modules"): each module matched by `pkg.*` counts separately. A layer holds up to ten direct children. Projects with 17 to 64 modules allow one more level than those with 5 to 16. Then add the edge rule each E2099 gives. A Python, JavaScript, Rust or C file needs no docstring |

4. **Close each open item**, one at a time, and check after each.

| Kind | What it is | What closes it today |
|---|---|---|
| `lock` | Another tool's lock (`uv.lock`, `bun.lock`, `pnpm-lock.yaml`) | `exojac install`, which holds pip to a `uv.lock`'s pins (building from source a pin with no wheel for exojac's CPython) and npm to a `pnpm-lock.yaml`'s or a `bun.lock`'s. It removes the tree's `node_modules` to do so, and needs the network. Then `exojac absorb --check`: its `locks` lines count the pins reproduced, and the item names each one that was not, with the version installed. Say why each differs (for pip, the log the install named, `.jac/pins/<name>-<version>.log`; for npm, a peer its range does not admit, or one range given two versions); accept one only when the user agrees, in `jac.toml`'s `[lock.pypi]` or `[lock.npm]`, `accept = ["<name>"]`. Keep the file until the item is closed. A lock of another tool (`poetry.lock`, `yarn.lock`) is not read: keep it and report it. Once nothing of a lock is open, `exojac absorb` moves it to `replaced-by-exojac/` |
| `form` | A manifest form npm does not read and exojac does not rewrite (`pnpm-workspace.yaml`, `pnpm.packageExtensions`) | Do not hand-edit the table to make npm take it: say what you found. `pnpm.overrides` and `workspace:` links are no open item: absorb rewrites the first, and prints what it rewrote, and `jac.toml` keeps the second as written |
| `build` | A program that builds native code (`setup.py`, an in-tree build backend, `binding.gyp`), or a Python project that builds a wheel no record has said the files of yet: no space holds its Python until one does | For a Python project: `exojac absorb --record`, which runs the build and writes `[extensions."<path>"]` for a module linked from a crate or from C, with the C module's table, and `[wheel."<directory>"]`, what the project's wheel holds. For an npm tree with a `binding.gyp`: `exojac install`, then `exojac absorb --record`, which runs npm's node-gyp and writes each addon the same way, with the C module of every library it links. A record is of the platform it runs on, which each extension module lists (`recorded = ["macos-aarch64"]`): run it again on every other platform the project is built for, and it adds that platform's record to the same tables. Start each platform from a clean clone with `jac.toml`, `jac.lock` and `archwire.jac` carried over: what one system's build left behind (`build/`, `.jac/`) is not the next one's. On Linux an npm tree's record needs `make`. A build on a platform that is not recorded is refused (E5172); do not edit `recorded` to pass it. It says what of a build a table cannot hold: leave those programs in place and report what it said. A record that says all the build made moves the build's own files (`setup.py`, `MANIFEST.in`, `binding.gyp` and every other gyp file gyp loaded) to `replaced-by-exojac/`, and a later record puts them back for its run |
| `tests` | No manifest says how a Python project's tests are run (absorb writes `[test.pypi."<directory>"]` itself from a `[tool.cibuildwheel] test-command`, or as `pytest --import-mode=append` for a project that configures pytest or holds a `conftest.py` in its directory or one down, with the one dependency group that names it; and an npm tree's `[test.npm."<directory>"]` from its `test` script), or several dependency groups name pytest, or none does | Write `[test.pypi."<directory>"]` (below), from the command the repository itself uses: its CI, its `Makefile`; or its `groups`, the one the tests need |

An item exojac cannot close yet is reported, not worked around. Changing a manifest so that a
tool stops complaining changes what the repository builds.

5. **Say how each tree's tests are run**, and run them. A tree is tested only where `jac.toml`
   names its suite.

```toml
[test.pypi."."]                    # a Python project: its command
command = ["pytest", "tests", "--import-mode=append"]
groups = ["test"]                  # the [dependency-groups] the command needs

[test.npm."."]                     # an npm tree: a script of its package.json
script = "test"

[test.cargo."."]                   # a crate: exojac cargo test

[install.pypi."."]                 # what install adds beyond the dependencies, tested or not
groups = ["dev"]                   # absorb writes uv's default groups where a uv.lock describes it
extras = ["blobfile"]
```

```sh
exojac absorb --record             # every Python project: what its wheel holds, [wheel]
exojac install                     # its dependencies, and the groups and extras the tables name
exojac test                        # builds the project from the tables, then runs the command
```

- **Record every Python project**, one with no native code too: `exojac build` and
  `exojac test` need its `[wheel."<directory>"]`, and refuse without it (E5167).
- **The suite runs against the build**, not against the package's directory beside the tests,
  which holds no extension module. Where the tests' directory has an `__init__.py`, pytest puts
  the project's directory first on Python's path unless it is told `--import-mode=append` (or
  `importlib`): give it that.
- **What the tests need that no group or extra lists** (`pytest` and `hypothesis`, where a
  project names them only in its `[tool.cibuildwheel]`) goes in `[dependencies.pypi]`:
  `exojac install --pypi pytest hypothesis`.
- **A test group's package that depends on the project itself** takes the project as exojac
  builds it: `install` gives pip the repository's own Python projects as installed, so no
  release of the project is fetched beside it and `jac.lock` pins none.
- **A Python tree that ships no wheel** (a uv workspace's root, with no `[project]` table) is
  no Python project to record: its own scripts and hooks are a `<dir>_dev` cpython space absorb
  declares, and they are checked there, as Python.
- **An npm tree's addon is built from its recorded tables** before its suite runs: record it
  first (`exojac install`, then `exojac absorb --record`). Leave a script that needs a tool
  exojac does not ship (`bun`, `turbo`) unnamed, and report it.
- **Compare with the repository's own run.** The bar is the same tests passing. A test that
  fails the same way under the repository's own tools on this machine is not yours to fix:
  report it, and deselect it in the command only if the repository's own run does.
- **Programs the tests start** (`sysctl`, `ifconfig`) must be on `PATH` as they are for the
  repository's own run.

6. **Build what it publishes.**

```sh
exojac build                       # dist/<name>-<version>-<tags>.whl
```

`exojac absorb --record` declared, in `archwire.jac`, a `cpython` space that holds each Python
project and a `package` that ships it, named for the project. The wheel holds the files the
repository's own wheel does (`.jac/absorb/*/dist/` has that one, to compare), but for files only
its build backend writes into the metadata directory (setuptools' `top_level.txt`).

7. **Draw it.**

```sh
exojac arch
```

## When the repository is to stay on exojac

Only once every step above holds, and only where the maintainers mean exojac to be the build
from now on:

```sh
exojac git rm --cached pyproject.toml Cargo.toml     # the command absorb printed: exojac writes these now
exojac git add -A                                    # the moves into replaced-by-exojac/
exojac git commit -m "Build with exojac"
```

absorb has already moved what `jac.toml`, `jac.lock` and the record stand in for into
`replaced-by-exojac/`: each manifest as it stood, the build's own files (`setup.py`,
`MANIFEST.in`, `binding.gyp` and the gyp files it loads) once a record said all the build made, and another tool's lock once
each of its pins was reproduced or accepted.

- **Untrack a manifest; do not delete it.** npm, pip and cargo still read it, and exojac writes
  it again in a fresh clone.
- **Commit the folder, and delete it only when every platform the project is built for is
  recorded.** A record is of one platform, and the build's own files are the only description of
  the others until then: `exojac absorb --record` on another platform puts them back from the
  folder for its run. The `recorded` lists of `[extensions]` say which platforms are.
- **A file that did not move is not replaced yet.** Its open item says what is left: a pin to
  accept, a build the record could not say whole.
- **Prove it from a fresh clone** of the commit: `exojac install --frozen`, `exojac build`,
  `exojac test`, with the same tests passing.
- **Say what the repository gives up**: an install from its source by pip or npm, and tools
  that read its manifests without exojac.

## Porting it to Jac, after

Once the project is adopted and its tests pass on exojac, its source can move to Jac a module at a
time, each step leaving a project that builds:

```sh
exojac port --check --json         # preview the plan and unresolved sites
exojac port shop/mathx.py          # translate one module
exojac test                        # the same tests passing, after each step
```

Follow the plan's order, with each module after the project modules it imports. Read the
JSON `status` (`complete`, `partial` or `failed`). For a partial translation, inspect each
entry in `partial` for its `source`, `outputs` and `preserved` value. Its `sites` give
the original code, the reason for each unresolved translation and the `locations`
in the draft. If `blocked_by` names a dependency, finish that draft first. Even a
draft with no unresolved sites can need a module that has yet to pass its checks.
The preview writes no draft.

When a port exits with status 3, keep using the original source. Review the drafts
under `.jac/port/<source filename>/` in the output directory. Port preserves your edits.
Replace each `__port_unresolved__` call with equivalent Jac before checking and testing
the module. Any remaining marker blocks the build with E4057. Use `--strict` to
reject incomplete sources without writing drafts.

A completed module moves to Jac only if the project then checks (E4008). Run
`exojac check` first: while `archwire.jac` or `jac.toml` has an error, nothing ports (E4059). A C file the
rest of its C module still calls is called through the header beside its Jac, a C function
defined with `...` included. Commit after each verified step. A port that was killed leaves
its change journalled, and `check` and `build` refuse the project (E4013) until the next
`exojac port` in it undoes the change. An npm tree's own suite keeps running after a file of it is
Jac: `exojac test` runs its script on what the tree's space emits, where each ported
module stands in its source's place.

## What a correct result looks like

- `exojac absorb --check` and `exojac absorb` name the same trees.
- `exojac git status --short` shows `.gitignore` modified and `jac.toml`, `archwire.jac` (and
  `jac.lock`) new, and nothing else.
- No command warns with W2083: the project is in a repository, the one it was in or the one
  absorb made.
- `exojac test` passes the tests the repository's own run passes, for each Python project.
- A second `exojac absorb` prints `nothing changed`.
- `exojac arch` draws the project: each module a box at the top, or, past ten modules, the
  layers you drew.
- Every open item is either closed, or listed in your report with what the repository says
  about it.

## Mistakes to expect

| Symptom | Means | Fix |
|---|---|---|
| `absorb: ... holds no manifest to take into jac.toml` | No `package.json`, `pyproject.toml`, `Cargo.toml` or `cmodule.toml` in the directory or under it | Run it at the repository's root |
| The tables landed in a `jac.toml` above the repository | A `jac.toml` above it made that directory the project | Run it in a checkout that is under no other project |
| A fixture's files show up as modules | Its directory holds no manifest, so nothing marks it as data | Add it to `[project] exclude` in `jac.toml` |
| E5156 `... is null` | A `package.json` holds a `null`, which TOML has no value for | Take the `null` out of the manifest: npm reads an absent key the same way |
| E5157 | A manifest's text cannot be moved under a table's name as it is | Reformat that part of the manifest as plain tables |
| `cargo cannot read it` | `cargo metadata` refused the `Cargo.toml` | Fix what cargo says: exojac asks cargo which crates are the workspace's |
| After `--record` on macOS: `'IOKit/IOKitLib.h' file not found` at a C module's `cmodule.toml` | The C uses a framework the toolchain carries no headers of | Set `SDKROOT` to a macOS SDK, for every command in the project (`exojac docs interop/c-and-cpp`) |
| `--record` says `no run that was recorded linked it` | The build found the module already made, from before any record was kept | Remove what the build left in the repository (`build/`, `target/`) and record again |
| The suite fails with `cannot import name '_ext' from 'pkg'`, at a path in the repository | Python imported the package's directory, not the build | `--import-mode=append` for pytest; a test that starts `python -m` in the repository needs the build to hold that module |
| E5167 | A Python project has no `[wheel."<directory>"]` | `exojac absorb --record` |

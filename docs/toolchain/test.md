---
description: exojac test, how it finds test modules, the [test] table of jac.toml, -k, -j and -o, the runners it builds in .jac/test, each test as a run of its own with a directory of its own, its output, the slowest tests and exit statuses, and running tests as WebAssembly.
keywords: test runner, runner, deselected, slowest tests, manual tests
---
# test

`exojac test` builds and runs the `test` blocks of a project. Each module that has tests is built into one program, its test runner, and each test is a run of that runner by itself. Runners are built and tests are run in parallel: a module's tests start when its own runner is built, while others are still building, and tests of one module run at the same time.

This page is the command. The `test` block itself is in [Tests](../language/tests.md) (`exojac docs language/tests`).

## The shortest example

A module holds its tests beside the code they test:

```jac
obj Cart {
    has items: dict[str, int] = {};

    def add(name: str, count: int = 1) {
        self.items[name] = self.items.get(name, 0) + count;
    }

    def total -> int {
        return sum(self.items.values());
    }
}

test "an empty cart holds nothing" {
    assert Cart().total() == 0;
}

test "adding twice adds up" {
    c = Cart();
    c.add("pen");
    c.add("pen", 2);
    assert c.total() == 3;
}
```

```sh
exojac test cart.jac
```

```text
exojac test: 1 module with tests, 1 to build, on macos-aarch64
cart.jac: 2 passed

2 passed; 1 of 1 module passed in 1.22s
```

## Forms and options

```sh
exojac test [<path>...] [<option>...]
exojac test <file.jac> -o <runner> [<option>...]
```

| Option | What it does |
|---|---|
| `--group <name>` | Select tests in a named project test group |
| `--list` | List selected tests and project suites as JSON, one record per line, without building or running them |
| `-k <text>` | Run only the tests whose names contain `<text>`; a module with none is not built |
| `--changed` | Run only the tests whose code has changed since they last passed: those of each module whose runner has to be built again, and those that have not passed ([only what changed](#only-what-changed)) |
| `-j <jobs>` | Run on this many processors, which the runners' builds, the tests and the builds a test starts share (default: the run's [share of the machine's](#beside-another-run-or-an-app), one for each core when nothing else uses them, and no more runners building at once than memory has room for: [the memory a run has](#the-memory-a-run-has)). No more than `<jobs>` builds and tests run at once, and a build a test starts compiles on the processors nothing else is using ([the processors a run shares](#the-processors-a-run-shares)). A test is also told it has `<jobs>` processors ([`PYTHON_CPU_COUNT`](../reference/environment.md#set-by-exojac-for-what-it-runs)) |
| `-o <runner>` | Build the one module's test runner, and do not run it |
| `--explain` | With `-o`: say what the runner's build made and why, as `build --explain` does ([The store](store.md#what---explain-says)). A test run refuses it |
| `--target <platform>` | Build the runners for another platform ([build](build.md#--target-building-for-another-platform)) |
| `--place <directory>` | The place the runners are built for, which provides a plugin for each abstraction the project leaves open ([Plugins](../apps/plugins.md#the-place-a-program-is-built-for)) |
| `--diagnostics <form>` | How diagnostics and test results are written on stderr: `human` (the default), or `json`, one record a line ([check](check.md#diagnostics-as-json)) |

## Only what changed

`exojac test --changed` runs the tests an edit reaches, and those that have not passed:

```sh
exojac test              # 212 passed
# edit cart.jac
exojac test --changed    # 14 passed, 198 unchanged since they passed
```

A test is left out when it passed and its runner is the one it passed with. A runner is built
again when a file its build read has changed, one it looked for is there now, or the exojac that
builds it is another ([What a run does](#what-a-run-does)), and then every test
in it is run. The other ways to choose tests go with it: `exojac test --changed src -k price` runs
the tests under `src` whose names contain `price` that an edit reaches.

- **What a test reads as it runs is not looked at:** a data file, a service, the time. Run
  such a test without `--changed` when that is what changed.
- **Every run is remembered,** with `--changed` or without, by each test that passed in it, in
  `<runner>.passed`. A test that fails is forgotten there, so it is run until it passes.
- **The project's own suites** of Python, npm and Rust are run each time.
- **When nothing is left to run** it says how many tests are unchanged and exits with status 0.
- `--list` and `-o` run no test, so neither is given with it.

## Listing the selected tests

`exojac test --list` uses the same paths, excludes, annexes, target and name
filter as a run. It writes one JSON object per line. A Jac test has a target,
a project-relative module and its full test name. A project suite has a target
and the path of its manifest. Paths use forward slashes on every system. A target can be listed on a
different host. Discovery alone does not certify that a test will build or run
there. An empty selection writes no records and exits with status 5.

```sh
exojac test cart.jac --list -k "empty cart" --target wasm32-wasi
```

```json
{"target":"wasm32-wasi","module":"cart.jac","test":"an empty cart holds nothing"}
```

## Test groups

A project can name selections of its tests, such as those one platform runs.

```toml
[test.groups]
quick = ["src/cart.jac::*empty*", "tests/payment/receipt.jac"]
```

Each pattern matches a project-relative module or suite manifest, optionally followed by `::` and a test name pattern. Matching is case-sensitive. Use forward slashes. A `*` can span directories. A test that several patterns match runs once.

`exojac test --group quick -k empty` runs the matching subset, and `--list` shows it without running it. Paths and `-k` further restrict the selection. Choose the target separately with `--target`.

## Manual tests

A test declared `manual test` is left out of a run, and of `--list`, until it is asked for by its
name: by `-k <text>` that its name contains, or by a group with a pattern that picks tests by name
(`"tests/corpus.jac::every*"`). Naming its module, or a group's pattern that names the module
alone, does not ask for it.

```jac
def parsed(text: str) -> int {
    return int(text);
}

test "one input" {
    assert parsed("12") == 12;
}

manual test "every input" {
    for n in range(10_000_000) {
        assert parsed(str(n)) == n;
    }
}
```

```sh
exojac test corpus.jac              # 1 passed, 1 manual not run
exojac test corpus.jac -k "every"   # runs the manual one
```

When every test selected is manual, nothing runs and the status is 5.

## Which modules are tested

**With paths**, the modules there:

- A `.jac` file names its module. A test annex names the module it belongs to, so `exojac test src/cart.test.jac` tests `src/cart.jac`.
- A directory means every module under it that has at least one `test` block.

**With no paths**, the directories `jac.toml` lists, relative to the project's root (the nearest directory at or above the current one that holds a `jac.toml`):

```toml
[test]
directories = ["src", "tests"]
exclude = ["tests/reject/*"]
```

| Key | Meaning | Default |
|---|---|---|
| `directories` | The directories `exojac test` searches when it is given no paths | The project's root |
| `directory` | One directory, read when `directories` is absent or empty | |
| `exclude` | fnmatch patterns of paths, relative to the project's root, that a directory search leaves out | Nothing |

A directory search looks at every `.jac` file under the directory, in sorted order, and leaves out:

- files and directories whose names start with `.`;
- directories named `__pycache__`, `node_modules` or `fixtures`;
- impl annexes (`*.impl.jac`), which are part of their modules;
- what `[test] exclude` matches. `exclude` applies to directory searches only: a file named on the command line is tested whatever `exclude` says.

A module's tests are the `test` blocks in the module itself and in its test annexes, `<name>.test.jac` beside it and `test/<name>.test.jac`. A test annex is part of its module: it sees the module's names without importing them.

<!-- example: not checked: a test annex of cart.jac, which is compiled with that module -->
```jac
test "a cart counts each name" {
    c = Cart();
    c.add("pen");
    c.add("ink");
    assert len(c.items) == 2;
}
```

## What a run does

1. Finds the modules, and with `-k` keeps those with a matching test.
2. Builds each module's runner into `.jac/test/<platform>/` under the project's root, at the module's path: `src/cart.jac` becomes `.jac/test/macos-aarch64/src/cart.runner`. A runner is rebuilt only when something its last build read has changed; the header line says how many are built this time.
3. Runs every test of each runner that built, each as a run of the runner by itself (`<runner> --test <name>`), from the project's root. The tests that took longest the last time they ran start first, and a test that has not run before starts ahead of them. Each run has the environment variable `EXOJAC_TEST_DIR` set to [a directory of the test's own](#a-tests-own-directory), and `EXOJAC` set to the exojac that is running, whatever `EXOJAC` held before: `EXOJAC=<another> exojac test` still tests with the exojac that runs the tests, so to test another compiler, run its own `exojac test`. A test that builds programs of its own runs that compiler.
4. Shows each module's result, in the order the modules were found, then the summary.

Each test's run starts the module afresh: the module's own code (its globals and plain `with entry` blocks, its test annexes' included) runs first, then the one test. So no test sees what another did to a global or to anything else the program holds, and no test waits for another. Everything a test prints is captured; it is shown only for a test that fails, under the failure. What the module's code prints is not shown.

`with entry:__main__` does not run in a runner, so a module that is a program keeps its main code there: what it does when it is run, as opposed to the setup its tests rely on.

```jac
def greeting(name: str) -> str {
    return f"hello, {name}";
}

with entry:__main__ {
    print(greeting("world"));
}

test "greets by name" {
    assert greeting("ann") == "hello, ann";
}
```

```output
hello, world
```

`exojac build` makes the program, which prints its greeting; `exojac test` runs only the test. See [Tests](../language/tests.md#a-programs-main-code-and-its-tests) for which entry blocks run when.

Each runner keeps its build output in `<runner>.build.log` and the output of its n-th test in `<runner>.tests/<n>.log`. The next run uses the durations in `<runner>.times` to schedule tests. Automatic scheduling also keeps each successful test’s peak resident memory in bytes in `<runner>.rss`. A run with `-k` retains the measurements of tests it did not select.

### A test's own directory

Write temporary files under `os.environ["EXOJAC_TEST_DIR"]`. Each test starts with its own empty directory under `<runner>.tests/`. When the test finishes, `exojac test` removes that directory and its contents, even if the test fails. Print any details you need for diagnosis so they remain in the log.

Tests of one module run concurrently. Two invocations of `exojac test` that need the same module take turns. The second prints `exojac test: <module> waits for another run of its tests to end` before it runs.

```jac
import os;

test "a report is written" {
    out = os.path.join(os.environ["EXOJAC_TEST_DIR"], "report.txt");
    with open(out, "w") as f {
        f.write("done\n");
    }
    assert os.path.getsize(out) == 5;
}
```

A runner run by hand has no such directory unless it is given one: `EXOJAC_TEST_DIR=<directory> ./prices-tests`.

What tests share outside their directories they take turns on. A file of the project that only one program may change at a time, a port, a device: each test that uses it holds a lock while it does, and the others wait.

```jac
import fcntl;
import subprocess;

def migrated(args: list[str]) -> int {
    with open("schema.lock", "a") as turn {
        fcntl.flock(turn.fileno(), fcntl.LOCK_EX);
        return subprocess.run(["./migrate"] + args).returncode;
    }
}
```

## The processors a run shares

`exojac test` runs on a number of processors: the number `-j` gives, or its [share of the machine's](#beside-another-run-or-an-app). The tests are not the only things running. A test builds programs, and a build compiles C files, Rust crates and its own code on several threads. If every test's builds each took every core, a run of many tests would ask the machine for many times what it has.

So the run keeps its processors as slots, and everything in it draws on the same ones:

- Each build of a runner and each test that is running holds one slot.
- An exojac that a test starts (a build, a check, another `exojac test`) runs on its test's slot. For each further thing it runs at once (a C file or a crate compiling, a thread of code generation, a test of its own) it takes a free slot, and gives it back when that ends.
- When no slot is free it goes on with the one it has. Nothing waits for a slot it cannot do without.

Early in a run, when the tests outnumber the processors, each test's builds compile one thing at a time. As the tests end, the builds still running take the slots they leave.

The slots are bytes in a named pipe, one for each processor not in use, and `EXOJAC_SLOTS` names the pipe to everything the run starts. It is the pipe GNU make's jobserver keeps, so rustc and a crate's build script, which are handed it as `CARGO_MAKEFLAGS=--jobserver-auth=fifo:<pipe>`, share the same slots. A test that runs programs of its own at once can too: read a byte from the pipe, without blocking, before starting each one after the first, and write it back when that one ends.

On Windows the slots are a named semaphore, as GNU make's and cargo's jobserver keep them there: its count is the processors not in use, and `EXOJAC_SLOTS` names it (`exojac-slots-<pid>`). rustc and a build script are handed it as `CARGO_MAKEFLAGS=--jobserver-auth=<name>`. A slot is taken by a wait on the semaphore that does not wait, and given back by releasing it.

An `exojac test` started where `EXOJAC_SLOTS` is set draws on those slots and makes none of its own, so a test that runs `exojac test` adds no processors to the run.

### Beside another run or an app

Two agents, or you and an agent, may each start `exojac test` on one machine. The runs know of each other and divide its processors evenly, whatever projects they test:

- One run alone has every processor. When another starts, each has half, and the one that goes on when the other ends has them all again. A run gives up a processor as what is running on it ends: nothing is stopped.
- While `exojac dev` runs an app, as the App card of [`exojac code`](code.md#running-an-app) does, the runs divide half the processors, so the app and what you do beside it stay quick.
- A run told its number, by `-j` or [`PYTHON_CPU_COUNT`](../reference/environment.md), has that number. The other runs divide what is left. None has fewer than one.

A run with fewer than all of them says so, and says when its share changes:

```text
exojac test: on 15 of 30 processors, beside 1 other run
exojac test: on all 30 processors
```

The share is of the runs one user starts. Each holds a lock on a file while it runs (under `exojac/shares` in `XDG_RUNTIME_DIR` on Linux, and in the user's temporary directory elsewhere), which the system lets go of however the run ends.

## The memory a run has

A run has only so much memory, and a runner's build holds far more of it than a test does. As many builds at once as there are cores can ask for more than there is.

The memory a run may use is the machine's, or less: on Linux, the smallest limit among the control group the run is in and the groups above it (`memory.max`, or `memory.limit_in_bytes` in a version 1 hierarchy). That is what a container, a CI job or a `systemd-run` scope is given:

```sh
systemd-run --user --scope -p MemoryMax=2G -p MemorySwapMax=0 exojac test
```

Without `-j`, `exojac test` checks available memory before starting more builds or tests.

- The first runner build runs without another build beside it. Later builds reserve the largest peak recorded for a successful runner build in this run.
- Each test with a recorded peak reserves its own last successful measurement. A smaller test can start while a larger one waits for room.
- For tests without a measurement, the runner samples one test from the module before running more unmeasured tests from that module together. It reserves the largest peak among the module’s most recent successful samples, keeping one sample per worker slot. For example, with eight slots, a large test affects estimates until eight more unmeasured tests from that module succeed. Until the first sample finishes, the runner reserves the largest peak observed anywhere in the run.
- When no job is running, the runner starts one even if its earlier peak exceeds the memory available.

The operating system reports the peak resident memory of the process when it exits. On Windows this covers the process itself. On Unix the reported peak can also include a child process that it waited for. The peak does not add up the memory of concurrent processes.

`-j <jobs>` is taken as given: that many builds and tests at once, whatever the memory.

### A build killed for memory

On Linux the kernel kills a process when a limit is reached and nothing can be given back, and it counts the kill (`oom_kill`, in the control group's `memory.events`). A build that a `SIGKILL` ended while that count rose is reported as killed for memory, with the limit and a `-j` to try:

```text
tests/prices.jac: the test runner failed to build
exojac: its build was killed for memory (limit 2 GiB); try `-j 2`
```

- The `-j` it names is how many builds of the measured size the limit holds. It is `-j 1` when no build was measured, or when that many is no fewer than the run had.
- Under `-j 1` there is nothing fewer to try, and the line ends at the limit: one build alone needs more than the run may use.
- A test's runner killed so is reported the same way, in place of its status, with the same `-j` after it: `<module>::<test name>: its runner was killed for memory (limit 2 GiB)`.
- So is a command a build runs, in that build's output: `exojac: cargo was killed for memory (limit 2 GiB)`.

Where the system keeps no such count, as on macOS, a killed process is reported by its signal: `exojac: its build was ended by signal 9`.

## Reading the output

```text
exojac test: 4 modules with tests, 4 to build, on macos-aarch64
tests/reject/broken.jac:2:12: error[E1110]: '+' is not supported between int and str
 2 |     assert 1 + "a" == 2;
   |            ^^^^^^^
    in module 'tests/reject/broken.jac'

tests/reject/broken.jac: the test runner failed to build
src/cart.jac: 3 passed
tests/names.jac: 1 passed

tests/prices.jac:10:5: FAILED[rt AssertionError]: cents of nothing: expected no cents
 10 |     assert cents(0.0) == 0, "expected no cents";
    |     ^
    in module 'tests/prices.jac'
    Traceback (most recent call last):
      File "tests/prices.jac", line 10, in test cents of nothing
        assert cents(0.0) == 0, "expected no cents";
tests/prices.jac: 1 passed, 1 failed

5 passed, 1 failed; 2 of 4 modules passed in 1.19s
FAILED tests/reject/broken.jac (did not build)
FAILED tests/prices.jac::cents of nothing
```

- The first line: how many modules have tests, how many runners have to be built, and the platform.
- A runner that does not build is shown with its diagnostics, each noted `in module '<module>'`, then `<module>: the test runner failed to build`. It counts as a failed module.
- Each module that ran has one line, `<module>: N passed`, with `, N failed` when any did.
- Each failure is shown above its module's line as a diagnostic ([check](check.md#the-format-of-a-diagnostic)) at the line the test stopped at: `FAILED[rt <exception>]` for an assertion that failed and `ERRORED[rt <exception>]` for any other exception, then the test's name and the exception's message. Under it are the source line, the module, the traceback, and after `output:` what the test printed.
- The last lines: the tests' totals (`N passed`, with `, N failed`, `, N deselected` and `, N manual not run` when there are any), how many modules passed, how long the run took, [the slowest tests](#the-slowest-tests) when any took a second or more, and each failure by name: `FAILED <module>::<test name>` for a test, `FAILED <module> (did not build)` for a runner that did not build, `FAILED <module>::<test name> (its runner failed)` for a test whose run stopped before the test was done ([below](#a-runner-that-dies)), and `FAILED <module>::<test name> (its runner reported no test)` for one whose run ended with status 0 and sent no result, so nothing says the test passed.

With `--diagnostics json` each test's result, passed or failed, is a record a line on stderr instead, with the test's name and outcome in its `result`; the modules' lines and the last lines are still printed.

### The slowest tests

When a test took a second or more, the tests that took longest are listed under the totals, the
longest first and ten at most, each with how long it took:

```text
14 passed; 3 of 3 modules passed in 9.41s
slowest tests:
  6.02s  tests/shop.jac::an order is priced with its shipping
  1.37s  tests/prices.jac::every price rounds to a cent
```

Every test's time is in its record, as `seconds` in its `result`, with `--diagnostics json`.

### A runner that dies

A test whose run stops before the test is done, killed by a signal or ended by a crash, reports
no failure. Its module's line counts the tests that finished; then comes the test's name with the
status its run ended with, minus a signal's number when a signal killed it, and what the run had
printed. The module's other tests are runs of their own, so they are run and counted all the
same. The summary counts the module as failed:

```text
exojac test: 1 module with tests, 1 to build, on macos-aarch64
dies.jac: 2 passed

dies.jac::aborts: its runner exited with status -6

2 passed; 0 of 1 module passed in 1.22s
FAILED dies.jac::aborts (its runner failed)
```

Here the second of three tests, `aborts`, raised `SIGABRT` (`signal.raise_signal(signal.SIGABRT)`),
signal 6. An exception, `SystemExit` from `sys.exit` among them, is not this case: it fails its
test and the run goes on. When several tests of a module end the same way with the same output,
as they all do when the module's own code is what stops, the output is shown under the first.

To find out why the runner stopped, build it with `-o` and run it by hand, where its exit status
shows:

```sh
exojac test dies.jac -o dies-tests
./dies-tests; echo $?
```

```text
.134
```

In the shell, a status above 128 is a signal, numbered the status minus 128: 134 is signal 6, `SIGABRT`, and 139
is signal 11, `SIGSEGV`, a crash. Run the runner under a debugger (`lldb ./dies-tests` on macOS,
`gdb ./dies-tests` on Linux) to see where it stopped; `./dies-tests --test <name>` runs one test alone.
What the test's run printed before it stopped, as `exojac test` ran it, is in its log, `<n>.log`
in `<runner>.tests/` beside the runner in `.jac/test/`.

## -k: some of the tests

`-k <text>` runs the tests whose names contain the text, exactly as written. A module with no such test is neither built nor run.

```sh
exojac test -k rounds
```

```text
exojac test: 1 module with a test whose name contains 'rounds', 1 to build, on macos-aarch64
tests/prices.jac: 1 passed

1 passed, 6 deselected; 1 of 1 module passed in 1.18s
```

The last line counts the tests left out across the whole project.

## -o: one runner, not run

```sh
exojac test tests/prices.jac -o prices-tests
./prices-tests
./prices-tests -k rounds
./prices-tests --test "cents of nothing"
```

`-o` builds one module's runner to the file named and does not run it. The runner is an ordinary program: it runs the module's tests, prints a mark for each (`.` passed, `F` an assertion failed, `E` any other exception was raised), then the failures and the totals, and exits with status 1 when a test failed. Run with no option it runs every test of the module, one after another in source order, in the one process. Its options are `-k <text>`, the tests whose names contain the text, and `--test <name>`, the one test of exactly that name, which is how `exojac test` runs each. Run it from the project's root when its tests open files by relative path.

```text
.F.                                                                      [100%]

FAILED tests/prices.jac::cents of nothing
E   AssertionError: expected no cents

2 passed, 1 failed
```

This is how to build runners for a platform the tests cannot run on here, and to run a test under a debugger. With `--explain`, the build of the runner says what it made and took from the store, and why ([The store](store.md#what---explain-says)): `exojac test tests/prices.jac -o prices-tests --explain`. A test run, which builds its runners only to run them, refuses `--explain`.

## Exit statuses

| Status | Meaning |
|---|---|
| 0 | Every module's tests passed, and every suite of the project's own |
| 1 | A test failed, a suite of the project's own did, a runner did not build, or the command line was wrong |
| 5 | No tests: nothing under the paths has a `test` block, `-k` matches no test's name, or every test selected is [manual](#manual-tests) |

```text
exojac test: no tests found
exojac test: no test's name contains 'multiplies'
```

## --target wasm32-wasi

Runners for another platform cannot run here, with one exception. `exojac test --target wasm32-wasi` builds each runner as a WebAssembly module and runs it on exojac's own Node, which is a WASI runtime (`rt/node/wasi.mjs`), each test as `exojac node <rt>/node/wasi.mjs --env EXOJAC_DIAGNOSTICS_TO=<file> --env EXOJAC_TEST_DIR=<directory> <runner>.wasm --test <name>` from the project's root (`<rt>` is exojac's runtime directory). The project's files are therefore the runner's, and the file a test's result is sent to and the test's own directory are named to it: a program run that way has only the environment it is told to be given.

Nothing else needs installing.

For any other platform that is not this machine's, `exojac test` stops and says how to build a runner instead:

```text
exojac: test: linux-x86_64 test runners don't run on macos-aarch64; build one with `exojac test <module> -o <runner> --target linux-x86_64`
```

## A project's own suites

A project that holds trees of other ecosystems has their suites too, which `exojac test` runs
after the Jac tests where `jac.toml` names them. A tree with no table is not tested, whatever
its manifest says: a `test` script written for another tool is simply not named. `exojac absorb`
writes the table where the tree says how it is tested: an npm tree's `[test.npm."<directory>"]`
where its `package.json` has a `test` script, and a Python project's `[test.pypi."<directory>"]`
from its `[tool.cibuildwheel] test-command`, `{project}` and `{package}` read as the tree's own
directory (`pytest {project}/tests` is `command = ["pytest", "tests"]`). What cibuildwheel installs
for the tests, its `test-requires` and the packages of a `before-test` that is `pip install ...`,
becomes the tree's `test` dependency group (`[dependency-groups] test = ["pytest",
"hypothesis"]`) where it has none, which the table names in `groups`, so `exojac install` then
`exojac test` runs the suite with nothing written by hand.

| Table | The tree | What is run, in the tree's directory |
|---|---|---|
| `[test.pypi."<directory>"]` | A Python project | Its `command`, against what `exojac build` makes of the project ([Packages](packages.md#building-and-testing-a-python-project)) |
| `[test.npm."<directory>"]` | An npm tree | `exojac npm run <script>` |
| `[test.cargo."<directory>"]` | A crate | `exojac cargo test`, with its `args` |

```toml
[test.pypi.backend]
command = ["pytest", "tests"]
groups = ["dev"]

[test.npm."."]
script = "test"
```

```text
$ exojac test
exojac test: 2 modules with tests, 0 to build, on macos-aarch64
shapes.jac: 3 passed
main.jac: 1 passed

backend/pyproject.toml: pytest tests
...
============================== 12 passed in 0.41s ==============================

4 passed; 2 of 2 modules passed, 1 of 1 suite of the project's own passed in 1.2s
```

- **A Python project is built first** (`exojac build backend/pyproject.toml`), and its suite runs
  against that build, with `.jac/venv` first on `PATH`. The build is first on `PYTHONPATH`, and
  the environment names it too (`exojac-project.pth` in its `site-packages`), as an editable
  install does. A Python the suite starts with a `PYTHONPATH` of its own finds the project there.
- **A Python project some of whose modules are Jac runs its command over what its spaces emit.**
  Where a space holding the tree's modules holds a Jac module (one `exojac port` made), the
  command runs in the tree laid at its own place under its laid top (shown as
  `.jac/test/trees/backend/backend/` for `backend`, `.jac/test/trees/<the top's name>/` for a tree
  at the top): the Python that the tree's client space
  (`<space>_dev`, its tests and scripts) emits, with the tree's other files laid over it, and
  nothing of what the built package holds at its top. The package is the build's, first on
  Python's path, in the suite's process and in every Python the suite starts, and the client
  space shares the package's runtime, so a test and the package it imports are one program.
- **An npm tree's script and a crate's tests run as `exojac npm` and `exojac cargo` run
  anything**: the tree's manifest written first, with the toolchain's compilers. A tree's
  extension modules, its addons, are built first (`exojac build <directory>/package.json`).
- **An npm tree whose space holds a Jac module runs its script on what the space emits**, laid
  out so that the tree's own tools see what they saw. Once `exojac port` has made a file of the
  tree Jac, its tests still `require('../lib')`: the tree is laid, and shown as
  `.jac/test/spaces/<space>/<tree>/` (at `.jac/test/spaces/<space>/` for a tree at the project's
  root), its own files there as they are, with no `jac.toml` or `jac.lock` among them and
  `node_modules` linked, not copied. Each Jac file of the tree stands at its own place too, a
  link to the project's file (an annex directory with its files), and the source maps of what
  the space emits name it there: a test runner reports a failure at `tests/login.spec.jac:24:5`,
  relative to its own test directory, as it reported `tests/login.spec.ts:24:5` of the source.
  A runner's file filter is matched against both the module it loads and the Jac source its
  locations name, so it names a ported test by its stem: `exojac npx playwright test
  login.spec`, not `tests/login.spec.ts`, which matches no location.
  A link the tree holds is laid as the link it is, one to a directory included. Each ported
  module is emitted at its source's place, under the source's own name and extension
  (`lib/twice.js`, `lib/kinds.ts`, `src/main.tsx`, `tests/auth.setup.ts`), so that what the
  tree's tools find by a source's name (a test runner's pattern, an `index.html`'s script, an
  import by `./counter.mts`) is the module itself. It is a module of the source's own kind: an
  ES module, or CommonJS where Node reads the place so. It declares the source's functions,
  classes and constants under their own names, imports what the source imports by the
  specifiers the source has, and exports what the source exports, so a bundler reads it, and
  drops what a program does not use of it, as it would the source.
  A TypeScript source's module is TypeScript of ES syntax (a `.cts` source's is CommonJS). Its
  code carries the types the module's [face](../interop/npm.md#a-projects-own-javascript) gives:
  a function stands after its overloads, a constant has its type, an enum's type names its
  members, and an interface or a type alias stands as the source declares it. It opens with
  `// @ts-nocheck`: the project was checked as Jac, and what imports the module is still checked
  against its types. A `.cts` module, and one with an `export =`, carries no types.
  The declaration file beside a ported JavaScript module (`lib/index.d.ts` by `lib/index.js`)
  and any other the tree had (`env.d.ts`) stay.
  The runtime the modules import, and the Jac modules that replaced no source, stand in one
  directory, `jac-runtime/`, in the closest directory that holds every ported module of the tree.
  Where all of them are under `src/`, it is `src/jac-runtime/`, so a build of `src/` takes the
  runtime along: its name has no dot, since build tools leave out what a dot hides;
  a ported test outside `src/` moves it up to the tree's top. Where a ported module is
  TypeScript, each file there has a TypeScript twin (`core.ts` beside `core.js`), which a
  TypeScript build compiles and Node does not read. `exojac npm pack` and
  `exojac npm publish` pack the laid tree, with that directory beside the `files` the
  `package.json` lists.
  An emitted module imports a file of
  the tree (a stylesheet, a file that stays JavaScript) by its relative path to that file's place
  in the laid tree, not through an alias of exojac's own. The tree's configuration is not
  changed, and its own files are not touched. Where the package's dev space
  (`<space>_dev: node`, its tests and benchmarks) holds Jac too, the script runs in the dev
  space's laid tree, which holds the package's modules too: one copy of each module in the
  process, the one the tests import. A ported file that Node runs by its path (a test file)
  starts when it is required, not with the package.
  `exojac npm run`, `run-script`, `test`, `start`, `pack` and `publish`, and `exojac npx`, run in the same laid
  tree ([Running npm](packages.md#running-npm)), so `exojac npm run build` builds the tree its
  own way on the port.
- **A workspace is laid whole.** Where a tree of an npm workspace holds a Jac module, the root and
  every member are laid together, each at its own place, in the laid top of the first of their
  spaces that holds Jac (`.jac/test/spaces/core/`), whichever of them the command is run for. A
  `node_modules` that links a member links the laid member there, and every other package the
  project's own, so `import "core"` in one member, and `import "../packages/core/src/sum.js"` in a
  script of the root, both give the ported module, and one copy of it.
- **An installed package that depends on a laid one is laid too.** Where `node_modules` links a
  laid package, or the tree itself (`npm link`), each installed package whose `package.json` names
  it as a dependency or a peer, directly or through another, is copied into the laid
  `node_modules`, so what it imports is the ported package and not the project's own tree. Every
  other installed package is a link.
- **A laid tree is laid again in place.** Each command lays it anew from what the space emits now,
  and changes in the laid tree only the files whose bytes (or links whose targets) differ, and
  removes only what an earlier lay wrote that this one does not. What a tool wrote there, such as
  a test runner's `test-results/`, stays, as it would in the tree. That holds for a file git ignores
  that the project has as well: after `exojac npm run build` in the laid tree, the next command
  finds the `dist/` built from the port, not the project's older one, until the project's own copy
  changes. So a dev server serving the
  laid tree (`exojac npx vite`) sees a file change only where its source did, while another
  command runs in the same tree.
- **A laid tree stands outside the project, and `.jac` holds a link to it.** It is in your own
  directory of the machine's temporary one, `<temporary>/exojac-<user>/laid/<project>/`, where no
  name of its path begins with a dot: a program that serves its own files, a file watcher and a
  test runner's patterns leave such names out, and would treat the tree as they treat `.jac/`
  otherwise. Nothing of it is in the project but the links `.jac/test/spaces/<space>` and
  `.jac/test/trees/<name>`, by which this page names it. The system may clear its temporary
  directory: the next command lays the tree again. A command that lays a tree removes the laid trees of
  projects whose directory is gone.
- **The laid top stands for the project's top.** A tree is laid at its own place under a laid
  top: `.jac/test/spaces/<space>/` for an npm tree, and for a Python tree below the project's top
  `.jac/test/trees/<its directory, / written %2F>/`, a laid top of its own, so that no two trees
  share one. At each level from the laid top down to the tree, every entry of the project beside
  the tree's path is there as a link to the project's own entry: `.jac/test/spaces/frontend_dev/.env`
  is a link to the project's `.env`, so `path.join(__dirname, "../../.env")` from
  `frontend/tests/` reads the project's file, and writes it, as it did from the source tree. Two
  entries are not linked: `.jac/` and `.git`. Where the project is a directory of a larger git
  repository, one that tracks files of it, what stands beside it up to the repository's top is
  linked the same way, so a configuration above the project (`../tsconfig.base.json`) is found.
- **The laid tree is a working tree of the project's repository**, at its current commit and on no
  branch, with an index of its own: `git rev-parse HEAD`, `git describe`, `git log` and
  `git ls-files` answer in a script as they do in the project, and a script that stages or commits
  changes neither the project's index nor its branch.
- **Inside the tree nothing is linked** but `node_modules`, the Jac files and the tree's own links.
  On Windows a link is a symbolic link, of the directory kind for a directory, which needs Developer Mode or the privilege to make symbolic links.
- **Nothing walks the laid top following its links.** They lead out of the tree into the project
  itself: a walk that followed them would read the whole project as the tree's files, and one
  that wrote or removed through them would change the project. exojac lays the top again before
  each run by unlinking each link, never entering it, and the tree's own tools run inside the
  tree.
- **Its output is its own**, printed as it runs. exojac counts the suite, not its tests.
- **A suite that exits with another status than 0 fails the run**:
  `FAILED backend/pyproject.toml (its suite exited with status 1)`.
- **A path that is a tree's manifest runs that suite alone**:
  `exojac test backend/pyproject.toml`, `exojac test package.json`. Any other path, and `-k`,
  run no suite.
- **What the command needs is installed by `exojac install`**, which reads the table's `groups`
  and `extras`. A command that is not there is said to be:
  `'pytest' is not installed: exojac install installs what the project's tests need`.

## What goes wrong

| Message | Cause |
|---|---|
| `test: no such test module or directory: <path>` | A path that is neither a `.jac` file nor a directory |
| `[test] directory 'x' (resolved to '...') does not exist` | `jac.toml` lists a directory that is not there |
| `[test] directories must be a list of strings` | `directories` is not a list of strings |
| `[test] directory must be a string` | `directory` is not a string |
| `[test] is not a table` | `test` is a key with a value, not a table |
| `[test] exclude must be a list of strings` | `exclude` is not a list of strings |
| `--changed runs tests, and --list runs none` | Both given: leave one out |
| `-j takes how many modules to build and run at once: -j 4` | `-j` without a positive number |
| `--explain says what one runner's build made: name its module and the runner, -o <runner>` | `--explain` given to a test run, which builds its runners only to run them |
| `<module>: the test runner failed to build` | The module, or its tests, has errors. They are shown above the line; `exojac check <module>` reports the same |
| `exojac: its build was killed for memory (limit <size>)` | The run reached the memory it may use while the runner was building ([a build killed for memory](#a-build-killed-for-memory)). Run with the `-j` the line names, or give the run more memory |
| `exojac: its build was ended by signal <n>` | Something killed the runner's build: the signal is all that is known |

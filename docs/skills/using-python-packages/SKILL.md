---
name: using-python-packages
description: Use when Jac code needs a PyPI package (numpy, tabulate, requests...) or a CPython standard-library module exojac has no native version of (pickle, ast, tokenize...) - exojac install --pypi, importing, converting Python values, catching Python exceptions, and building the program.
---
# Using Python packages

## When to use this

Use it when native Jac code should call Python: a PyPI package, or a module of CPython's
standard library that the native library lacks.

- Load `writing-jac` first.
- Translating Python source into Jac is `porting-from-python`, not this.
- **A program that is mostly calls to Python,** such as one that paints or measures with NumPy,
  is still Jac: put it in [a `cpython` space](#a-program-that-lives-in-numpy).
- A space with `.py` files of the project's own is `exojac docs interop/python-modules`.

**Needing a Python package is no reason to write Python.** The code that calls it is Jac.

## Before you start

```sh
exojac docs library          # which imports are native, and the order an import resolves in
exojac docs Python           # imports, stubs, exojac install, the interpreter
exojac docs PyObject         # how values cross, both ways
```

**Prefer the native module.** `json`, `re`, `os`, `os.path`, `math`, `datetime`, `random`,
`csv`, `sqlite3` and the rest that `exojac docs library` lists are compiled Jac, faster and
checked; `import json` always gets the native one. Use CPython only for what is not native.
Do not name a project file after a module you import (`json.jac` shadows `json`).

## Steps

1. **Install the package** from the project's root (the directory with `jac.toml`):

```sh
exojac install --pypi tabulate      # adds tabulate = "~=0.10" to [dependencies.pypi], installs into .jac/venv
exojac install                      # later, or on another machine: install what jac.toml lists
exojac install --frozen             # exactly what jac.lock pins
exojac remove --pypi tabulate
```

Commit `jac.toml` and `jac.lock`, never `.jac/`. Name packages from PyPI only: avoid
`exojac install --pypi ./some/path` for now (a known defect writes an invalid `jac.toml`).

2. **Import and call it** as a Jac module. CPython's standard library needs no install:

```jac
import ast;
import importlib;
import pickle;

def port_of(data: bytes) -> int {
    conf = pickle.loads(data);
    return conf["port"];
}

with entry {
    (name, addr) = ast.literal_eval("('Ada', 'ada@example.org')");
    print(name, addr);
    print(port_of(pickle.dumps({"port": 8080})) + 1);
    pydecimal = importlib.import_module("decimal");
    cents: int = int(pydecimal.Decimal("7.80") * 100);
    print(cents + 1);
    try {
        pickle.loads(b"not a pickle");
    } except pickle.UnpicklingError as e {
        print("bad pickle:", type(e).__name__);
    }
}
```

```output
Ada ada@example.org
8081
781
bad pickle: UnpicklingError
```

A module the native library has (`decimal` above) is native when imported by name;
`importlib.import_module` reaches CPython's, whose values are Python's.

A PyPI package is imported the same way once installed:

<!-- example: not checked: needs tabulate installed in the project's .jac/venv -->
```jac
import from tabulate { tabulate }

with entry {
    table: str = tabulate([["pen", 3], ["pad", 2]], headers=["item", "qty"]);
    print(table);
}
```

3. **Convert at the boundary.** What Python gives is a `PyObject`; it becomes a Jac value where
   a Jac type is wanted (`words: list[str] = ...`), and is a `TypeError` there if it is not one.
   - A Python class written as a type (`-> ast.Module`) is `any` to the checker: nothing is
     checked of it. Return a Jac value (`str(t)`) where callers need one.
   - A Python number that is not an int (a `Decimal`, a float) does not fit where an `int` is
     wanted (`n: int = x` is a `TypeError`); convert it with `int(x)`, which truncates it as
     Python's `int()` does, as above.
   - A Python iterator or generator (what CPython's `difflib.unified_diff(...)` returns) is not
     a list: iterate it and convert each element, `lines = [str(l) for l in it];`, or convert
     Python's own list of it, `lines: list[str] = builtins.list(it);`. Jac's `list(it)` is a list
     of `PyObject`s, which a `list[str]` annotation refuses (E1001).
   - A Jac `list` passed to Python is shared (Python's changes show); a `dict` is copied.
   - Python's exceptions are caught by their Python class (`except pickle.UnpicklingError`)
     or by the builtin they derive from (`except ValueError`).

4. **Check, build, run.** To run a project's program, use an app. Its `archwire.jac` declares a native
   space with the program as its `entry`, and an app that runs it (`exojac docs graph spaces`):

<!-- example: not checked: an archwire is one file of a project -->
```jac
graph spaces {
    space cli: native { entry main; }

    app cli { run cli; }
}
```

```sh
exojac check main.jac
exojac run cli                      # build the app, then run it
```

5. **Ship it:** `exojac build cli` writes `dist/cli-<platform>/`, the program with CPython's
   library and the project's packages in `lib/`, which runs wherever it is moved.

6. **Try things in Python itself** with the project's environment:
   `.jac/venv/bin/python -c 'import tabulate'`. Avoid `exojac python` for that for now: it does
   not see the project's packages yet.

## A program that lives in NumPy

In a native program each value that crosses to Python and back is converted. A program whose work
is all NumPy's belongs in a `cpython` space: its Jac is checked as any is, and runs on Python
itself, so an array stays Python's from one line to the next. It is a project with an app:

<!-- example: not checked: an archwire is one file of a project -->
```jac
graph spaces {
    space tools: cpython { entry main; }

    app art { run tools; }
}
```

<!-- example: not checked: needs numpy and pillow installed in the project's .jac/venv -->
```jac
"""Paints a soft light: `exojac run art -- glow.png`."""
import sys;
import numpy as np;
import from PIL { Image }

def light(n: int) -> np.ndarray;

impl light(n: int) -> np.ndarray {
    (y, x) = np.mgrid[0:n, 0:n] / n - 0.5;
    return (np.exp(-(x * x + y * y) * 12.0) * 255.0).astype(np.uint8);
}

with entry:__main__ {
    Image.fromarray(light(256)).save(sys.argv[1]);
}
```

```sh
exojac install --pypi numpy pillow
exojac run art -- glow.png
```

- **Give one program one entry.** Where Python would have a script for each task, write a module
  for each and a `main` that runs the one it is asked for. The space holds what `main` reaches.
- **A local bound first to an int is an int.** `x = 4;` and later `x = x + r.uniform(0, 1);`
  passes `check`, because what NumPy returns could be an int, and is a `TypeError` as it runs.
  Write `x = 4.0;` or declare `x: float;`. A list that will take arrays is `pts: list[any] = [];`.
- **Seeds give what they give in Python,** since it is the same NumPy.

## What a correct result looks like

- `exojac check main.jac` prints nothing; the program prints what the example's output shows.
- `jac.toml` has a `[dependencies.pypi]` table, `jac.lock` pins each distribution, and
  `.jac/venv/lib/python3.15/site-packages/` holds the package.

## Mistakes to expect

```jac
# expect: E1030, E1001
import ast;

def statements(source: str) -> int {
    tree = ast.parse(source);
    ast.NodeVisitor().vist(tree);
    return len(tree.body);
}

with entry {
    label: int = ast.unparse(ast.parse("1 + 2"));
    print(statements("a = 1\n"), label);
}
```

| Code | Means | Fix |
|---|---|---|
| W1100 `cannot find module` | Not native, not CPython's, not in `.jac/venv` | `exojac install --pypi <name>`; check the spelling |
| E1030 | The stubs say the module or object has no such name | Read the package's API; mind the spelling |
| E1050, E1051, E1052 | A call the stubs' signature does not bind | Match the signature |
| E1001 | The stubbed result type is not the type annotated | Annotate what it returns, or convert |
| E5142 | A name the native module leaves out (`collections.namedtuple`) | Do what the message says (an `obj`), or `importlib.import_module("collections")` |
| E5143 | A submodule the native package lacks (`json.tool`) | `importlib.import_module("json.tool")` |
| E2191 | A class deriving from a Python class and something else | Derive from the Python class alone |
| `TypeError: expected int, found Decimal` at run time | A Python value that is not the Jac type wanted | Convert explicitly (`int`, `str`) |
| `TypeError: expected int, found float` at run time, where a local is set again | The local was first bound to an int | Bind it to a float first (`x = 0.0;`), or declare `x: float;` |

A package with no stubs is dynamic: nothing about it is checked, and a mistake is Python's
exception at run time.

## Where to look things up

- `exojac docs PyObject`: values both ways, `exojac.JacObject`, threads, `asyncio`.
- `exojac docs Python`: stubs, `jac.lock`, `--monitor`, C extensions.
- `exojac docs library`: the native modules, and how `import X` resolves.
- `exojac docs install`: the command's options.

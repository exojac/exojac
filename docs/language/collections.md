---
description: Lists, tuples, dicts and sets: their literals (displays), indexing and slices, comprehensions and generator expressions, and unpacking with * and **.
keywords: list, tuple, dict, set, frozenset, collection, display, comprehension, list comprehension, dict comprehension, generator expression, slice, slicing, span, index, indexing, subscript, unpacking, star
grammar: paren_expr, bracket_expr, brace_expr, list_or_compr, dict_entry, tuple_item, index_slice, slice_from, compr_clauses, compr_clause, unpack
---
# Collections

The four builtin collections are `list`, `tuple`, `dict` and `set`. Each has a literal form, called
a display, and a comprehension form that builds one from a loop.

| Type | Display | Empty | Changeable | Items |
|---|---|---|---|---|
| `list[T]` | `[1, 2, 3]` | `[]` | Yes | Ordered, by position |
| `tuple[A, B]` | `(1, "a")`, `(1,)` | `()` | No | Ordered, fixed shape |
| `dict[K, V]` | `{"a": 1}` | `{}` | Yes | Key to value, in insertion order |
| `set[T]` | `{1, 2}` | `set()` | Yes | Unique, hashable |

A collection has one element type (or, for a tuple, one type per position), known at compile time.
A display whose items have different types has elements of type `any`. An empty `{}` has no
element types of its own and takes them from an annotation: `d: dict[str, int] = {};` (W1051
without one). An empty dictionary inside a list, tuple or dictionary value can also take its
type from that display. With no other type information, `[{}]` holds a `dict[any, any]`.
See [Types](types.md).

## Lists

```ebnf
bracket_expr ::= "[" (filter_body | edge_ref_chain | list_or_compr)

list_or_compr ::=
    "]"
    | expression (compr_clauses "]" | edge_chain_tail | ("," expression)* ","? "]")
```

A list display evaluates its items left to right and makes a new list, each time it is evaluated:
a function returning `[1, 2, 3]` gives a fresh list at every call, whatever a caller did to the
last one. A global list (`glob table: list[int] = [5, 6, 7];`) is one list, changed in place by
every function that changes it. A trailing comma is allowed. A display of mixed items keeps each
item's own value: `[1.5, -2.0, True]` holds the bool `True`, not `1.0`.

- Storing past the end raises `IndexError: list assignment index out of range`; `append` grows a
  list.
- Lists and tuples compare item by item: the first pair of items that are neither the same object
  nor equal decides the order, and when one runs out first it is the smaller. Two items that are
  neither equal nor ordered (two objects of a class whose `__eq__` is identity, of one height)
  make `(a, 1) < (b, 2)` `False`, while `(a, 1) < (a, 2)` is `True`. A number is not an object,
  and a NaN equals nothing, itself included: two lists of a NaN are neither equal nor ordered.
(The other bracket forms, filters and edge references, belong to the object-spatial part of the
language: `exojac docs object-spatial`.)

```jac
with entry {
    xs = [3, 1, 2];
    xs.append(4);
    xs.insert(0, 9);
    xs.extend([5, 6]);
    print(xs, len(xs), xs[0], xs[-1], 3 in xs, xs.index(1));
    print(xs.pop(), xs.pop(0), xs);
    xs.sort();
    xs.reverse();
    xs.remove(1);
    xs[0] = 100;
    print(xs, xs + [0], [0] * 3, sorted(xs), sum(xs), min(xs), max(xs));

    alias = xs;
    copy = xs.copy();
    xs.clear();
    print(alias, copy, [1, 2] == [1, 2], [1, 2] < [1, 3]);
    nan = float("nan");
    print([nan] == [nan], [nan] <= [nan], [nan] >= [nan], [1.0, nan] < [2.0, nan]);
}
```

```output
[9, 3, 1, 2, 4, 5, 6] 7 9 6 True 2
6 9 [3, 1, 2, 4, 5]
[100, 4, 3, 2] [100, 4, 3, 2, 0] [0, 0, 0] [2, 3, 4, 100] 109 2 100
[] [100, 4, 3, 2] True True
False False False True
```

## Tuples

```ebnf
paren_expr ::= "(" (")" | yield_expr ")" | ability ")" | tuple_item (compr_clauses ")" | ("," tuple_item)* ","? ")" | ")"))

tuple_item ::= "**" expression | expression
```

| Written | Is |
|---|---|
| `()` | The empty tuple |
| `(e)` | The expression `e`, grouped. Not a tuple. |
| `(e,)` | A tuple of one item |
| `(a, b)` | A tuple of two items |
| `(e for x in xs)` | A generator expression (below) |
| `(yield e)` | A `yield` used as a value; see [Generators](generators.md) |

**A tuple is always written with its parentheses.** `a, b` without them is not a tuple: `x = 1, 2;`
and `return a, b;` are syntax errors. Write `x = (1, 2);` and `return (a, b);`.

A tuple cannot be changed (E1191 for an item assignment, E1030 for `append`). Its type lists the
type of each position, `tuple[int, str]`, or one type for any length, `tuple[int, ...]`. An index
that is a constant is checked against the shape at compile time (E1174).

A `tuple[T, ...]` is a tuple whose length is known only at run time: its items are read by an int
index (a `T`), a slice of it is a `tuple[T, ...]`, `+` with another tuple gives a tuple of any
length of the items' common type, and `*` by an int gives its own type. `len`, `in`, iteration,
comparison and hashing are a tuple's, and its methods are `count` and `index`. A `tuple[A, B]` is
given where a `tuple[T, ...]` is wanted when `A` and `B` fit `T`; a `tuple[T, ...]` is given only
where a tuple of any length of a type `T` fits is wanted (E1001 elsewhere). What a tuple does not
have is refused at compile time: a field or another method (E1030), an item assigned (E1191), an
index that is not an int (E1001), and an operator or a comparison with a value that is no tuple
(E1110).

```jac
with entry {
    t = (1, "a", 2.5);
    one = (1,);
    grouped = (5);
    print(t, t[0], t[-1], t[1:], len(t), one, grouped + 1);
    print(t + (4,), (1, 2) * 2, (1, 2) < (1, 3), "a" in t);
    (a, b, c) = t;
    print(a, b, c, tuple([1, 2]));
    for (x, y) in ((1, 2), (3, 4)) {
        print(x + y);
    }
}
```

```output
(1, 'a', 2.5) 1 2.5 ('a', 2.5) 3 (1,) 6
(1, 'a', 2.5, 4) (1, 2, 1, 2) True True
1 a 2.5 (1, 2)
3
7
```

```jac
# expect: E1191, E1030, E1174
with entry {
    t = (1, 2);
    t[0] = 3;
    t.append(4);
    print(t[2]);
}
```

## Dicts and sets

```ebnf
brace_expr ::= "{" ("}" | dict_entry ("," dict_entry)* ","? "}" | expression (":" expression (compr_clauses | ("," dict_entry)* ","?) | compr_clauses | ("," expression)* ","?) "}")

dict_entry ::= ("**" | expression ":") expression
```

Braces with `key: value` entries make a dict; braces with plain items make a set. `{}` is the empty
dict; the empty set is `set()`.

- A dict keeps its entries in the order their keys were first inserted. Assigning an existing key
  replaces its value in place; a key deleted and inserted again goes to the end. `popitem()` takes
  the last entry.
- A dict changed while a `for` loop (or an iterator from `iter(d)`) walks it, or walks its
  `keys()`, `values()` or `items()`: a change of size
  raises `RuntimeError: dictionary changed size during iteration` at the next step. Deleting one
  key and adding another in the same step raises `RuntimeError: dictionary keys changed during
  iteration`, unless the deleted key was the dict's last, when the loop walks on and reaches the
  new key (`{1: 1, 2: 2, 3: 3}`, deleting `3` and adding `9` at `1`, visits 1, 2, 9). A change
  followed by `break` raises nothing. (CPython and a JavaScript host walk on in every same-size
  case.) A set that changes size under a loop over it raises `RuntimeError: Set changed size during
  iteration`.
- Keys and set items must be hashable: numbers, strings, bytes, tuples of hashable values,
  enum members, and objects whose class defines `__hash__`. A list is not (a `TypeError` when the
  display runs); an `obj` without `__hash__` is refused at compile time (E1180). A borrowed
  key or set member uses the same hashability rule as the value it borrows.
  In a generic implementation copied for each type argument, the compiler
  checks a key of type `T` against the actual type used for that copy.
- `d[k]` raises `KeyError` when `k` is absent; `d.get(k)` gives `None`, and `d.get(k, default)` the
  default.
- A set display drops duplicates. Do not rely on the order in which a set's items are iterated.
- `frozenset` is a set that cannot be changed. It is not a `set`: `isinstance(fs, set)` is
  `False`.
- `s.pop()` of an empty set raises `KeyError: 'pop from an empty set'`.

```jac
with entry {
    d = {"a": 1, "b": 2};
    d["c"] = 3;
    d["a"] += 10;
    print(d, len(d), d["a"], d.get("z"), d.get("z", 0), "a" in d);
    print(list(d), list(d.values()), list(d.items()));
    for (k, v) in d.items() {
        print(k, v, end="; ");
    }
    print();
    print(d.pop("a"), d.pop("zz", -1), d.setdefault("q", 7), d);
    d.update({"b": 20});
    del d["q"];
    print(d, d == {"c": 3, "b": 20});
    try {
        print(d["nope"]);
    } except KeyError as e {
        print("KeyError:", e);
    }
}
```

```output
{'a': 11, 'b': 2, 'c': 3} 3 11 None 0 True
['a', 'b', 'c'] [11, 2, 3] [('a', 11), ('b', 2), ('c', 3)]
a 11; b 2; c 3; 
11 -1 7 {'b': 2, 'c': 3, 'q': 7}
{'b': 20, 'c': 3} True
KeyError: 'nope'
```

```jac
with entry {
    s = {3, 1, 2, 3};
    s.add(4);
    s.discard(1);
    print(sorted(s), len(s), 2 in s);
    print(sorted(s | {9}), sorted(s & {2, 3}), sorted(s - {2}), sorted(s ^ {2, 5}));
    print({1, 2} <= {1, 2, 3}, {1} == {1}, set("aab") == {"a", "b"});
    empty: set[int] = set();
    frozen = frozenset([1, 2]);
    print(len(empty), 1 in frozen, sorted(frozen | {3}));
}
```

```output
[2, 3, 4] 3 True
[2, 3, 4, 9] [2, 3] [3, 4] [3, 4, 5]
True True True
0 True [1, 2, 3]
```

## Indexing and slices

```ebnf
index_slice ::= "[" ((kw_arg | slice_from | expression slice_from?) ("," (kw_arg | slice_from | expression slice_from?))* ","?)? "]"

slice_from ::= ":" expression? (":" expression?)?
```

`x[i]` reads one item; `x[a:b]` and `x[a:b:step]` read a slice. They apply to `list`, `tuple`,
`str`, `bytes` and `bytearray`; `d[k]` reads a dict by key.

- **A `kw_arg` in brackets names an interface's type member in a type parameter's bound**
  (`G: Labeller[Node=N]`, see [Interfaces](interfaces.md#a-bound-that-names-type-members));
  an index of a value takes none (E1052).
- **Indexes start at 0.** A negative index counts from the end: `x[-1]` is the last item.
- **An index out of range raises `IndexError`.** The index's type is checked at compile time: a
  list takes an `int`, a dict its key type (E1001).
- **A slice `a:b:step`** takes the items from index `a` up to, not including, `b`, every `step`.
  Each part may be left out: `a` defaults to the start, `b` to the end, `step` to 1. A part that is
  `None` is left out too, so with `k: int | None`, `xs[:k]` is all of `xs` where `k` is `None`. A
  negative step runs backward. Bounds past the ends are clipped, so a slice never raises for its
  bounds. A step of zero raises `ValueError`.
- **A tuple's slice is taken at compile time**, since each item has its own type: its bounds and
  step are constants (E0033), and a step of zero is an error there (E1201).
- **A slice is a new collection** of the same type as the one sliced. A change to it does not
  reach the collection it was taken from. To lend part of a list where it is, write
  [`&xs[a:b]`](#spans), which copies nothing. A `&mut` of a `bytearray`'s slice is E1330.
- **A slice of a list may be assigned** (`xs[1:3] = [9]` replaces those items, changing the length)
  and deleted (`del xs[::2]`).

```jac
with entry {
    l = [0, 1, 2, 3, 4, 5, 6];
    print(l[2:5], l[:3], l[4:], l[-3:], l[:-2]);
    print(l[1:6:2], l[::-1], l[5:1:-2], l[10:], l[3:1]);
    print("abcdef"[1:4], (1, 2, 3)[:2], b"abc"[1:]);
    l[1:3] = [9];
    print(l);
    grid = [[1, 2], [3, 4]];
    print(grid[1][0], grid[-1][-1]);
    try {
        print(l[99]);
    } except IndexError as e {
        print("IndexError:", e);
    }
}
```

```output
[2, 3, 4] [0, 1, 2] [4, 5, 6] [4, 5, 6] [0, 1, 2, 3, 4]
[1, 3, 5] [6, 5, 4, 3, 2, 1, 0] [5, 3] [] []
bcd (1, 2) b'bc'
[0, 9, 3, 4, 5, 6]
3 4
IndexError: list index out of range
```

```jac
# expect: E1001 x2, E1201, E0033
with entry {
    l = [1, 2];
    d = {"a": 1};
    print(l["a"], d[1]);
    t = (1, "a", 2.5);
    k = len(l);
    print(t[::0], t[:k]);
}
```

## Spans

`&xs[a:b]` lends the items of a list from `a` up to `b`, where they are: a **span**. Its type is
`&span[T]`. `&mut xs[a:b]` lends them to be written, as a `&mut span[T]`.

- **A span copies nothing.** What is written through a `&mut span[T]` is written in the list. The
  plain slice `xs[a:b]` is a list of its own, a copy.
- **`span[T]` is a borrow, so it is always written with its `&` or `&mut`.** Alone it is E1299. A
  span follows the rules of [any borrow](ownership-borrows.md): the list can't be changed while a
  span of it is in use (E1302, E1303), and a span can't outlive its list (E1306).
- **Bounds out of range raise `IndexError`**, where a plain slice clips them. Either may be left out,
  be `None` or be negative, as in a slice. A span has no step (E1250).
- **A span is no list.** A function that takes a `&list[T]` is given `xs[a:b]`, and one that takes a
  `&span[T]` is given `&xs[:]` for a whole list (E1251).
- **A span equals a span of equal items**, never a list: `s == [2, 3]` is E1110. Write
  `s == &xs[1:3]`, or compare the copy, `s[:] == [2, 3]`.
- **To write two parts of a list at once**, take one span and split it: `(a, b) = s.split_at(n)`. Two
  `&mut` spans of one list are E1302, whatever their bounds.
- **A method that returns a span of its object's list** says `self: &Self`:
  `def head(self: &Self, n: int) -> &span[int] { return &self.rows[:n]; }`.
- **The name of a `for x in &mut s` loop is the item itself**, as in
  [a loop over a `&mut` list](ownership-borrows.md#reference-loops).
- **`flow for` walks no span** (E1313). Walk the indexes: `flow for i in range(a, b)`.
- `span` is not a reserved word. A class of that name is the one its module means, and a function
  may have the name beside the type.

| Written | Gives |
|---|---|
| `s[i]`, `s[i] = v`, `&mut s[i]` | An item, as in a list. `s[-1]` is the last |
| `&s[a:b]`, `&mut s[a:b]` | A span of part of the span |
| `s[a:b]`, `s.to_list()` | A list of its own, with copies of the items |
| `len(s)`, `v in s`, `s == t`, `for x in s` | As for a list. `for x in &mut s` lends each struct |
| `s.first()`, `s.last()`, `s.get(i)` | An item, or `None` where there is none |
| `s.split_at(n)` | Two spans: the first `n` items, and the rest |
| `s.chunks(n)` | A list of spans of `n` items each, the last of what is left |
| `s.swap(i, j)`, `s.copy_from(t)` | Exchange two items, or write those of a span as long (`&mut`) |

```jac
def raised(s: &mut span[int], more: int) {
    for i in range(len(s)) {
        s[i] += more;
    }
}

def total(s: &span[int]) -> int {
    n = 0;
    for x in s {
        n += x;
    }
    return n;
}

with entry {
    xs = [1, 2, 3, 4, 5, 6];
    raised(&mut xs[2:4], 10);
    print(xs, total(&xs[:3]));
    s = &mut xs[1:];
    (low, high) = s.split_at(2);
    low[0] = 0;
    high[-1] = 60;
    print(s, s[1:3], [len(c) for c in s.chunks(2)]);
    try {
        print(&xs[4:9]);
    } except IndexError as e {
        print("IndexError:", e);
    }
}
```

```output
[1, 2, 13, 14, 5, 6] 16
[0, 13, 14, 5, 60] [13, 14] [2, 2, 1]
IndexError: span bound 9 out of range for 6 items
```

A span can also be of memory that is no list's. On native and WebAssembly targets, `&row[a:b]` and
`&mut row[a:b]` of an [`array[T, N]`](../interop/c-libraries.md#bit-fields-and-arrays) lend a part
of the array, so one function takes a part of a list and a part of an array. For what C or Rust gave
the address of, `span_at(p, n, &owner)` from `jaclang.spans` lends the `n` items at the `ptr[T]`
`p`, and `span_mut_at(p, n, &mut owner)` lends them to be written. Both are
[`unsafe def`](../interop/pointers-and-native-memory.md#unsafe-code), as nothing checks `p` and `n`.
The result is a `&span[T]` or a `&mut span[T]` like any other:

```jac
import from jaclang.spans { span_at, span_ptr }

def raised(s: &mut span[u16], more: u16) {
    for i in range(len(s)) {
        s[i] += more;
    }
}

def total(s: &span[u16]) -> int {
    n = 0;
    for x in s {
        n += int(x);
    }
    return n;
}

with entry {
    row = array[u16, 4](1, 2, 3, 4);
    raised(&mut row[:2], 10);
    print(&row[:], total(&row[:]), total(&row[2:]));
    listed: list[u16] = [5, 6];
    again = unsafe { span_at(span_ptr(&listed[:]), 2, &listed) };
    print(again, total(again));
}
```

```output
[11, 12, 3, 4] 30 7
[5, 6] 11
```

- **`owner` is what keeps the memory.** The span is a borrow of it, with the rules above.
- **`p` and `n` are taken at their word.** The items must be there, and aligned as a `T` is, for as
  long as the owner is lent. Every index is still checked against `n`.
- **`span_ptr(s)` is the address of a span's first item,** as a `ptr[T]`, for a C function that takes
  a pointer and a count: `fill(span_ptr(s), len(s))`. It is good for as long as the span is.
- **Each item is laid out as an item of a `list[T]` is,** whatever `T` is: a number, a
  [struct](structs.md), a `str`, an object. A write drops the item it replaces, as a write to a list
  does. A C type whose size isn't known has no items (E1636).

## Comprehensions

```ebnf
compr_clauses ::= compr_clause+

compr_clause ::= "async"? "for" (":"? "shared")? atomic_chain "in" pipe ("if" walrus)*
```

A comprehension builds a collection from one or more `for` clauses, each with optional `if`
filters. A target with the same name as an outer variable leaves that variable unchanged,
including after the last item of a generator expression. The filters and items can contain
[`do` blocks](control-flow.md#do-blocks).

| Form | Builds |
|---|---|
| `[e for x in xs]` | A list |
| `{k: v for x in xs}` | A dict |
| `{e for x in xs}` | A set |
| `(e for x in xs)` | A generator |

- Clauses nest left to right: `[e for x in xs for y in ys]` runs the `y` loop inside the `x` loop.
- Each `if` filters the clause before it; several `if`s on one clause must all hold.
- The loop target may unpack: `for (k, v) in pairs`.
- **The loop variables belong to the comprehension.** They do not exist after it, and a variable of
  the enclosing function with the same name is untouched.
- **A closure made for an item captures that item's own variables**, in a generator expression as
  in a list comprehension and a `for` loop's body: `[f() for f in list(lambda -> int { return k; }
  for k in range(3))]` is `[0, 1, 2]`, where Python's closures all see the last.
- **Use `for shared k in range(3)`** in that expression to get `[2, 2, 2]`.
  In `for shared (k, v) in pairs`, each name has its own [shared variable](functions.md#nested-functions-and-closures).
  The clause `for shared in xs` simply names its target `shared`.
  The formatter rewrites the older comprehension spelling `for:shared k` to `for shared k`
  and keeps `for:shared` as a [loop label](control-flow.md) on statements.

```jac
with entry {
    xs = [1, 2, 3, 4];
    print([x * x for x in xs], [x for x in xs if x % 2 == 0]);
    print([x for x in xs if x > 1 if x < 4], [(x, y) for x in [1, 2] for y in "ab"]);
    print({x: x * x for x in xs if x < 3}, sorted({x % 2 for x in xs}));
    print([a + b for (a, b) in zip([1, 2], [10, 20])]);
    x = 99;
    ys = [x for x in range(2)];
    print(x, ys);
}
```

```output
[1, 4, 9, 16] [2, 4]
[2, 3] [(1, 'a'), (1, 'b'), (2, 'a'), (2, 'b')]
{1: 1, 2: 4} [0, 1]
[11, 22]
99 [0, 1]
```

### Generator expressions

`(e for x in xs)` makes a generator: nothing is computed until something iterates it, each item is
computed as it is asked for, and it can be iterated once. As the only argument of a call, it needs
no parentheses of its own: `sum(x * x for x in xs)`.

```jac
with entry {
    xs = [1, 2, 3];
    g = (x * 2 for x in xs);
    xs.append(4);
    print(list(g), list(g));
    print(sum(x * x for x in xs if x > 1), ",".join(str(x) for x in xs));
    print(any(x > 3 for x in xs), max(x for x in xs), tuple(x for x in xs));
}
```

```output
[2, 4, 6, 8] []
29 1,2,3,4
True 4 (1, 2, 3, 4)
```

`any` stops at the first true item and `all` stops at the first false one. An empty
iterable gives `False` for `any` and `True` for `all`. If you keep the iterator, its
next item is still available.

```jac
with entry {
    it = (x for x in [1, 0, 2]);
    print(any(it), next(it));
    it = (x for x in [1, 0, 2]);
    print(all(it), next(it));
}
```

```output
True 0
False 2
```

With `any(f(x) for x in xs)`, a call to `f` after the first true result never runs.
With `any([f(x) for x in xs])`, the list comprehension calls `f` on every item
before `any` starts.

An `async for` clause is allowed inside an `async` function; see [Async](async.md).

### Collecting into a typed destination

Use a comprehension for a list, set or dictionary. For a type with a static
`new()` constructor and a `push(item)` method, `collect` calls the constructor
once and pushes the remaining items in order. It borrows the iterator for
the duration of the call. No intermediate list is built.

```jac
import from jaclang.iteration { collect }
import from std.vec { Vec }

def positives(xs: list[i32]) -> Vec[i32] {
    return collect[Vec[i32]](&mut (x * 2 for x in xs if x > 0));
}
```

The result type is explicit. Jac infers the item type from the iterator.
The same operation works with a destination written entirely in Jac.

## Unpacking with `*` and `**`

```ebnf
unpack ::= "*" ref | ref
```

- **`*xs` in a list, tuple or set display** inserts the items of `xs`, which may be any iterable.
- **`**d` in a dict display** inserts the entries of the dict `d`. A later entry with the same key
  replaces an earlier one.
- **`*xs` and `**d` in a call** pass the items as positional arguments and the entries as keyword
  arguments; see [Functions](functions.md).
- In an [unpacking assignment](variables.md#unpacking), `(first, *rest) = xs;` collects the
  items after the first in a new list.
- A starred expression anywhere else is not a value (E0130).

```jac
def add(a: int, b: int, c: int = 0) -> int {
    return a + b + c;
}

with entry {
    xs = [1, 2];
    t = (3, 4);
    d = {"a": 1};
    print([0, *xs, *t], (*xs, 9), [*"ab"], [*range(2)]);
    print({**d, "b": 2}, {**d, "a": 100});
    print(add(*xs), add(*xs, 5), add(**{"a": 1, "b": 2}), add(*t, c=1));
}
```

```output
[0, 1, 2, 3, 4] (1, 2, 9) ['a', 'b'] [0, 1]
{'a': 1, 'b': 2} {'a': 100}
3 8 3 8
```

```jac
# expect: E0130
with entry {
    xs = [1, 2];
    ys = *xs;
}
```

## Differences from Python

- **A tuple needs its parentheses.** `x = 1, 2`, `return a, b` and `for k, v in items` are written
  `x = (1, 2);`, `return (a, b);` and `for (k, v) in items`.
- **Elements are typed.** A list display of mixed types is a `list[any]`, and a dict display's
  keys, and its values, join in the same way: `{1: 2, "a": 3}` is a `dict[any, int]`. A declared
  type holds each of them to it (E1001), and an empty `{}` needs an annotation.
- A set of unhashable `obj` values is a compile error, not a run-time one.
- A list or tuple holding a NaN is not ordered as equal to itself: `[nan] <= [nan]` is `False`,
  as `[nan] == [nan]` is. Python takes the one float object as equal to itself there.

The methods of each type follow Python's. For the complete list of builtins and methods, see the
library reference: `exojac docs builtins`.

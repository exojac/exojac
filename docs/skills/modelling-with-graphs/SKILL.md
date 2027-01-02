---
name: modelling-with-graphs
description: Use when designing or changing a Jac program whose data is things joined by relationships (people and teams, tasks and dependencies, pages and links, syntax trees): choosing between a graph and plain objects, declaring nodes and typed edges, choosing where a graph starts (a node of its own, or root for data that persists), and querying with walkers, abilities, visit, report and edge references.
---
# Modelling with graphs

## When to use this

Use it when the data is entities joined by relationships, or when the work is a traversal: follow links to unknown depth, stop at the first match, compute a tree bottom-up, behave differently per kind of thing. It assumes `writing-jac`. For a served app's graph that persists between requests, continue in `building-an-app`.

Choose the shape first:

| The data is | Model it as |
|---|---|
| Things joined by relationships, many to many, links that carry data | Nodes and typed edges |
| A tree or graph walked to unknown depth, with work that differs per kind | Node types per kind, and walkers with an ability per kind |
| A record, a flat list, a lookup table, a buffer of numbers | `obj`, `list`, `dict`: no graph |
| A tight numeric loop | Plain values; nodes add cost without clarity |

Nothing about nodes, edges and walkers can be inferred from Python, and the reference design's rules differ in places: read `exojac docs language/object-spatial` once, then `exojac docs graph-queries` for the idioms.

## Steps

1. **Declare a node type per kind of thing**, with `has` fields: `node Person { has name: str; }`. Kinds are types, not a `kind` field: a walker then picks its ability by type, with no `if kind == ...`. A shared base node (`node Expr {}`, `node Num(Expr) {...}`) lets one ability handle every kind.
2. **Declare an edge type per relationship**, with its endpoints and any fields: `edge Member: Team --> Person { has since: int = 2020; }`. An edge always names its endpoints.
3. **Choose the node the graph starts at, then build from it.** `root` is only for data that persists: in a served app, what is connected to `root` (the caller's) or `root.shared` (everyone's) is stored. Any other graph (a syntax tree, a scene, a plan, what one call works out) starts at a node of its own, such as `org = Org();`, held in a variable or a field and passed to the functions that need it. Hang top-level nodes off that node so they can be found again. A connect expression evaluates to its right operand, so `x = a +>:E(f=1):+> B(...)` makes, connects and returns the new node. Make each edge inside its connect expression, and connect it from its declared source to its declared target. `a del ->:E:-> b` removes the `E` edges from `a` to `b`; `del x;`, where the local `x` is typed as a node or an edge type, takes that node out with every edge it has, or that edge.
4. **Query a fixed number of hops with an edge reference.** `[a ->:Member:->]` is the nodes `Member` edges lead to from `a`, typed by the edge's target; `[a <-:Member:<-]` goes backward, so what points at `a` is one hop, never a scan of every node; `b in [a ->:Member:->]` tests one link; `[edge a ->:Member:->]` gives the edges with their fields (`[edge a ->:Member:-> b]`, the ones to `b`), and on such an edge `e`, `[e <--][0]` is its source and `[e -->][0]` its target (an edge has no `source` or `target` field); `[org --> [?:Team, name == called]]` filters by type and field.
5. **Walk to unknown depth with a walker.** Its fields are the walk's state and its result. Each `can name with T entry { ... }` runs when it arrives at a `T`; `here` is the node, `self` the walker. It goes only where `visit` sends it. An ability's `impl` repeats its trigger: `impl Payroll.at_team with Team entry { ... }`.
6. **Start it with `spawn`**: `w = start spawn Payroll();` runs the whole walk and returns the walker. Read the result from its fields, or from its `reports`.
7. **Check, format, build and run** as in `writing-jac`.

A complete program with each step:

```jac
node Org {}

node Team {
    has name: str;
}

node Person {
    has name: str,
        salary: int;
}

edge Leads: Person --> Team {}

edge Member: Team --> Person {
    has since: int = 2020;
}

"""The team of `org` named `called`, made the first time it is asked for."""
def team(org: Org, called: str) -> Team {
    found = [org --> [?:Team, name == called]];
    if found {
        return found[0];
    }
    return org ++> Team(name=called);
}

walker Payroll {
    has reports: list[Person] = [],
        total: int = 0,
        seen: set[str] = set();

    can at_team with Team entry {
        if jid(here) in self.seen {
            return;
        }
        self.seen.add(jid(here));
        visit [->:Member:->];
    }

    can at_person with Person entry {
        self.total += here.salary;
        if here.salary > 100 {
            report here;
        }
        visit [->:Leads:->];
    }
}

with entry:__main__ {
    org = Org();
    eng = team(org, "eng");
    ann = Person(name="ann", salary=150);
    bob = Person(name="bob", salary=90);
    cat = Person(name="cat", salary=120);
    eng +>:Member(since=2019):+> ann;
    eng +>:Member:+> bob;
    ann +>:Leads:+> team(org, "infra");
    team(org, "infra") +>:Member:+> cat;
    cat +>:Leads:+> eng;
    w = eng spawn Payroll();
    print(w.total, [p.name for p in w.reports]);
    print([e.since for e in [edge eng ->:Member:->]]);
    print(len([org -->]), [t.name for t in [org --> [?:Team]]]);
}

test "payroll counts every member and reports the well paid" {
    t = Team(name="t");
    t +>:Member:+> Person(name="dee", salary=200);
    t +>:Member:+> Person(name="eve", salary=50);
    w = t spawn Payroll();
    assert w.total == 250;
    assert [p.name for p in w.reports] == ["dee"];
}
```

```output
360 ['ann', 'cat']
[2019, 2020]
2 ['eng', 'infra']
```

`team` is find-or-create: the second `team(org, "infra")` finds the node the first made. `has reports: list[Person]` types the walker's reports, so `w.reports` items have their fields. `cat` leads `eng`, a cycle; the `seen` set keyed by `jid` stops the walk going round it. In a served app that keeps its teams, the same function is passed `root` or `root.shared` in place of `org`, with the parameter typed `Root`.

## The rules that matter in practice

- **A walker goes only where `visit` sends it**, and takes its queue first in, first out: breadth-first. `visit :0: [-->];` puts nodes at the front, for depth-first.
- **A walker does not remember where it has been.** On a graph with shared nodes or cycles, keep a `set` of `jid(here)` and return early when seen.
- **At each node the walker's abilities run, then the node's** (a node may have `can greet with Payroll entry`). A walker's abilities trigger on node and edge types; a node's on walker types. When several of a walker's abilities match one node (one `with Expr entry`, one `with Neg entry`), they run in the order they are declared, and one inherited from a base walker before the walker's own.
- **Exit abilities run after the queue is empty,** in reverse order of arrival: in a tree every child's exit runs before its parent's, which makes them the place for bottom-up work (`exojac docs graph-queries`, "Compute bottom-up"). Put `visit` in entry abilities.
- **`report x;` adds to the walker's reports and carries on; `disengage;` ends the walk; `skip;` ends this node's abilities.** A second spawn of the same walker adds to the same reports.
- **A walker has one set of fields for the whole walk.** Keep per-node values in a `dict` keyed by `jid`.
- **`root` means persistent data.** Connect a node to `root` only to keep it, in an app's served space. There, what hangs off it is stored after each call, so a working graph hung there is stored too. A native program has no store: its `root` is empty at every start and what hangs off it is lost at the end, so it uses a node of its own.
- **A command-line program that keeps its data in a file** loads it into nodes under a node of its own (`shelf = Shelf();`) when it starts, finds them with queries such as `[shelf --> [?:Item, name == called]]`, and writes the file back before it exits, rather than keeping its own `dict` of nodes.

## What a correct result looks like

`exojac check` is quiet, and the program prints what the walk collected. Test a walker with a `test` block that builds a small graph, spawns it, and asserts on its fields, as the program above does. `exojac test` passes.

## Mistakes to expect

```jac
# expect: W3040, E1030
node Org {}

node Team {
    has name: str;
}

node Person {
    has name: str;
}

edge Member: Team --> Person {}

def team(org: Org, name: str) -> Team {
    found = [org --> [?:Team, name == name]];
    return found[0] if found else org ++> Team(name=name);
}

with entry {
    t = team(Org(), "eng");
    t +>:Member:+> Person(name="ann");
    first = [t -->][0];
    print(first.name);
}
```

| Code | What it means | Fix |
|---|---|---|
| W3040 | `name == name` in a filter: the left is the item's field, the right the variable outside | Rename the variable: `def team(org: Org, called: str)` |
| E1030 | `[t -->]` is a `list[Node]`, whose items have no fields | A typed reference `[t ->:Member:->]`, or a filter `[t -->][?:Person]` |
| E2086 | `edge Leads {}` names no endpoints | `edge Leads: Person --> Team {}` |
| E1116 | `with root entry`: a trigger is a type, not a value | `with Root entry` |
| E5090 | `spawn W()` with no start, or `can` outside an archetype | `n spawn W()`, from the node the walk starts at; abilities belong to a walker, node or edge |
| E1136 | A connect from the edge's declared target to its source | Swap the ends: `team +>:Member:+> person` |
| E0026 | `del a --> b`, the Python order | `a del --> b`, or `a del ->:Member:-> b` |
| E2083 | `visit`, `report`, `skip` or `disengage` outside an ability | Move it into a walker's or node's ability |

## Where to look things up

| Question | Command |
|---|---|
| The model in one page | `exojac docs language/object-spatial` |
| Nodes, edges, endpoints | `exojac docs nodes`, `exojac docs edges` |
| `++>`, `+>:E:+>`, `del` | `exojac docs connect` |
| `[a -->]`, typed references, filters | `exojac docs edge-references` |
| `spawn`, walker fields | `exojac docs spawn` |
| The queue and its order | `exojac docs visit` |
| Ability order, `here`, `visitor` | `exojac docs abilities` |
| `report`, `skip`, `disengage` | `exojac docs report` |
| Find-or-create, collect, prune, bottom-up | `exojac docs graph-queries` |
| `root`, what persists, and when not to use it | `exojac docs root` |

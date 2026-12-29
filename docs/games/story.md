---
description: What happens in a game, written as assets instead of code - rules (.logic), conversations (.talk), how creatures behave (.mind) and tables of items and prices (.table), and the values they share.
keywords: visual scripting, game rules, dialogue, NPC, enemy AI, behavior, state machine, data table, items, shop, quest, no code
---
# Rules, talks and behavior

A game's code is [`Rules`](index.md#a-game-jacgamegame). Much of what happens in a game needs none: a gate that a key opens, what a shopkeeper says, a creature that chases, the price of a sword. Each of those is a text file in the [assets](index.md#assets). It is in force as soon as it is saved, and [Studio](../toolchain/code.md#making-things-by-hand) edits it on a board, as a person does and as an agent does.

| File | Says | Studio shows it as |
|---|---|---|
| [`.logic`](#rules-without-code) | When this happens, if that is so, do these | Cards that read as sentences |
| [`.talk`](#a-talk) | What is said, and the answers that lead on | Cards with a way from each answer to the next line |
| [`.mind`](#how-a-creature-behaves) | What a creature does, and what makes it do something else | States with turns between them |
| [`.table`](#a-table) | Items, foes, prices | A grid |

**They share the game's values.** `stage.values` holds numbers, words, and true or false by name. A rule sets `coins`, a talk asks `coins >= 5`, a [screen](screens.md) shows `{coins}`, and the game's own code reads and writes the same ones. A value nobody has set counts as 0.

What needs something to be so says it in the same words everywhere, joined by `and`:

| Written | Holds when |
|---|---|
| `met` , `not met` | The value is true, or a number other than 0; or it is not |
| `coins >= 5` | Also `<=`, `>`, `<`, `==`, `!=` |
| `weapon == sword` | The value is that word. If a value is named `sword`, it is compared with that |

## Rules without code

Every `.logic` file of the assets is in force.

```toml
# assets/gate.logic
format = 1

[[rule]]
name = "Find the key"
when = "near"
who = "hero"
what = "key"
reach = 1.2

[[rule.do]]
op = "hide"

[[rule.do]]
op = "set"
value = "keys"
add = 1

[[rule]]
name = "The key opens the gate"
when = "near"
who = "hero"
what = "gate"
reach = 2
if = "keys >= 1"
once = true

[[rule.do]]
op = "sound"
name = "creak"

[[rule.do]]
op = "move"
by = [0, 3, 0]
seconds = 1.5
```

`who` and `what` name an entity by its id. `coin*` is every id that begins so. The name of a component, such as `Mind`, is every entity that has it.

| `when` | Happens | Asks for |
|---|---|---|
| `begin` | When the game begins | |
| `near` | When one comes within reach of the other, and `if` holds | `who`, `what`, `reach` in metres, which is 1.5 |
| `leaves` | When it goes out of reach again | the same |
| `press` | When a key is pressed, by the name the game gives it. With `what`, only near it | `key`, `who`, `what`, `reach` |
| `every` | Again and again | `seconds` |
| `true` | When its `if` becomes so | |
| `chosen` | When a button of a [screen](screens.md) is pressed, or something tells the game a word | `word` |
| `said` | When a talk comes to a line. With no `line`, when it ends | `talk`, `line` |
| `mark` | When an act reaches [a mark](painting.md#what-happens-at-a-frame) | `who`, `mark` |
| `state` | When a creature begins a state | `who`, `state` |
| `gone` | When something was hidden | `what` |

`once = true` is for what happens one time in a game, and `off = true` leaves a rule out. The steps of `do` go in order. In them **`it` is what the rule happened to** and `who` the one that made it happen, and a step with no `what` is about `it`.

| `op` | Does | With |
|---|---|---|
| `set` | Sets a value | `value`, and `to`, or `add` for more or less, or `table` for the rows of a [table](#a-table). `keep = true` keeps it when the game is closed |
| `show`, `hide` | Puts something in the world or takes it out | `what` |
| `move` | Moves it, and what stands on it | `by`, in metres; `to`, an entity to go to; `seconds`; `ease`, one of `both`, `linear`, `in`, `out` |
| `act`, `film` | Plays an act or a clip, or a `Sequence` | `what`, `act` |
| `sound`, `music`, `sky`, `effect` | Plays or shows an asset | `name`, `what` for where, `volume` |
| `open`, `shut` | Opens or shuts a [screen](screens.md) | `name` |
| `talk` | Begins a talk | `name` |
| `make` | Puts a model there | `mesh`, `what`, `by` |
| `hurt` | Takes from a creature's `health` | `what`, `by` |
| `rumble` | Shakes the controller | `force`, `seconds` |
| `wait` | Waits before the next step | `seconds` |
| `tell` | Says a word to the game's code, which hears it in `chose(stage, name, row)`, and to other rules | `word` |

A step that cannot be done, such as one that names a sound the assets do not have, is left out, and the card in Studio says why.

## A talk

```toml
# assets/keeper.talk
format = 1
start = "hello"

[[line]]
name = "hello"
who = "Keeper"
text = "Cold night. You have {coins} coins."

[[line.answer]]
text = "Sell me a lamp"
next = "sold"
when = "coins >= 5"
sets = { coins = "-5", lamp = true }

[[line.answer]]
text = "Good night"

[[line]]
name = "sold"
who = "Keeper"
text = "Mind the oil."
```

| Of a line | Is |
|---|---|
| `who`, `text` | Who says it and what. `{coins}` writes a value |
| `answer` | What may be answered. Each has a `text`, the `next` line, and, if it likes, `when` it is offered, what it `sets`, and `once = true` |
| `next` | The line after one with no answers. With none the talk ends |
| `when`, `otherwise` | What must be so for the line to be said, and the line said in its place |
| `sets` | Values it changes. `"+1"` and `"-5"` add and take away |
| `sound`, `picture` | What is heard, and the face shown |
| `tell` | A word the game's code and its rules hear |

A talk is shown on the [screen](screens.md) named `talk`, or on the one its `screen` names. That screen shows the values `who`, `said`, `picture` and the rows `answers`, each with its `text`, and has a button that presses `answer`. Studio makes one with the first talk. While it has `stops = true`, the game waits.

Begin a talk with a rule, or in code with `stage.talk("keeper")`. `stage.talking()` is the talk that goes on, or an empty text.

## How a creature behaves

A `.mind` file is given to an entity by its component `Mind`. It then moves by itself, with weight and without going through walls, in a 3D game and in one seen from the side. No code moves it.

```toml
[entity.Mind]
mind = "guard"
```

```toml
# assets/guard.mind
format = 1
start = "wander"
speed = 1.5
sight = 7
health = 3

[[state]]
name = "wander"
does = "wander"
reach = 3

[[state]]
name = "aim"
does = "watch"
seconds = 0.5
act = "draw back"

[[state]]
name = "charge"
does = "dash"
speed = 8
seconds = 0.6
act = "charge"
tell = "charge"

[[state]]
name = "beaten"
does = "gone"
seconds = 0.3

[[turn]]
from = "wander"
to = "aim"
when = "sees and near < 5"

[[turn]]
from = "aim"
to = "charge"
when = "done"

[[turn]]
from = "charge"
to = "wander"
when = "done"

[[turn]]
to = "beaten"
when = "health <= 0"
```

| `does` | |
|---|---|
| `wait`, `watch` | Stands, or stands and faces whom it looks for |
| `wander` | Goes about within `reach` metres of where it was put |
| `chase`, `flee` | Goes after them, or away |
| `circle` | Goes round them, `reach` metres away |
| `dash` | Goes straight on the way they were as it began: a charge, a pounce |
| `home` | Goes back to where it was put |
| `gone` | Is hidden after `seconds` |

A state may also have a `speed`, an `act` or a clip to play, `jump = true` to jump at walls and at what is above, and a `sound`, an `effect` and a word to `tell` as it begins. A creature does not walk off a ledge unless it dashes.

**A turn is taken when what the creature knows fits.** A turn with no `from` may be taken in any state. The game's own values count too, so `night and near < 6` works.

| It knows | |
|---|---|
| `near` | How many metres away whom it looks for is |
| `sees` | Whether it sees them: within `sight`, in front of it, with no wall between. With `around = true` it notices them behind it too |
| `time` | Seconds in this state |
| `done` | Whether the state's `seconds` are over, or without them its act |
| `hurt`, `health` | Whether it was just hurt, and how much more it can take |
| `home` | How many metres it is from where it was put |
| `wall`, `ledge` | Whether a wall or a drop is ahead |
| `chance` | A number from 0 to 1, a new one each second: `chance < 0.3` |

The file also says `target`, whom it looks for, which is `hero`; `radius` and `height`, its size; and `flies = true` for one that moves through the air.

**The game's code decides what a blow does.** `stage.hurt(id, 1, hero.at)` takes from its `health`, pushes it away and gives back what is left. `stage.mind(id).state` is what it does now, so what a `charge` that touches the hero costs is a line of the rules. For a boss with phases of its own, write [a creature in code](characters.md#creatures).

## A table

```toml
# assets/items.table
format = 1

[[column]]
name = "cost"
kind = "number"
usual = 10

[[column]]
name = "picture"
kind = "image"

[[row]]
name = "lamp"
cost = 5
picture = "things/lamp"

[[row]]
name = "rope"
```

A column's `kind` is `text`, `number`, `yes`, `color`, `image`, `sound`, `mesh` or `talk`. A cell a row leaves out is the column's `usual` one.

<!-- example: not checked: these lines belong in a game's rules, whose stage they use -->
```jac
items = stage.table("items");
cost = items.number("lamp", "cost");
cheap = [row for row in items.rows if row["cost"] < 8];
```

`row(name)` is a whole row, `number` and `word` one cell of it, and `those(column, value)` the rows that have it. To list a table on a screen, a rule sets a value to it, `op = "set"`, `value = "shop"`, `table = "items"`, and the screen has [`rows = "shop"`](screens.md).

## Proving it

A [`Trial`](index.md#a-game-played-by-a-test-jacgametrial) plays all of these as the game does. Put the hero at the gate, play, and look at `trial.stage.values`, `trial.stage.talking()` and `trial.stage.mind("guard").state`. `trial.press("answer", 0)` gives the first answer. `trial.stage.director.faults` says which steps could not be done.

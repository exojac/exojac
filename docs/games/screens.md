---
description: Menus, health bars, titles, settings, inventories and maps for a game, laid out as text in .screen files that follow the game's values - items, pins, buttons, sliders, rows, and hearing what is pressed.
keywords: menu, health bar, pause, title screen, settings, inventory, slider, game UI, .screen
---
# Menus and meters

What lies over a game's picture is a `.screen` in the [assets](index.md#assets): a menu, hearts, a title, a shop. It is text, a saved one shows at once, and [Studio](../toolchain/code.md#making-things-by-hand) lays it out by hand. Each item hangs on a corner, an edge or the middle of the screen, so one layout fits a phone and a wide desktop.

```toml
# assets/pause.screen
format = 1
dim = "#0a0d1199"
stops = true
appear = "rise"

[[item]]
name = "panel"
kind = "box"
pin = "middle"
size = [360, 260]
round = 14

[[item]]
name = "title"
in = "panel"
pin = "top"
at = [0, 28]
text = "Paused"
tall = 40
align = "center"

[[item]]
name = "resume"
kind = "button"
in = "panel"
pin = "middle"
size = [260, 50]
text = "Go on"
shuts = true

[[item]]
name = "music"
kind = "slider"
in = "panel"
pin = "bottom"
at = [0, -32]
value = "music"
```

<!-- example: not checked: these lines belong in a game's rules, whose stage and pad they use -->
```jac
stage.open("hud");
stage.values["hearts"] = self.hearts;
if pad.pressed("menu") {
    stage.open("pause");
}
```

| Of `stage` | Is |
|---|---|
| `open(name)`, `shut(name)` | Shows a screen over those that are open, or takes it away. `shut()` takes all of them |
| `values` | What screens show, by name: numbers, words, true or false, and lists. Set them as the game goes on |
| `stopped()` | Whether a screen that stops the game is open. The rules' `tick` is not called meanwhile |
| `chose(name)` | Whether that button was pressed in this step |

A rule may do the same [without code](story.md#rules-without-code).

## The file

| Of the file | Is |
|---|---|
| `size` | The width and height it is laid out on, 1280 by 720 unless it says. It grows and shrinks with the screen |
| `stops` | The game waits while it is open |
| `dim` | A color over the game behind it |
| `appear` | How it comes in: `fade`, `rise`, `drop` or `grow` |
| `[[style]]` | Fields under a `name` that an item takes with `style = "..."`, so that six buttons say once how they look |
| `[[item]]` | What it shows, the first at the back |

| `kind` | Is | Of its own |
|---|---|---|
| `text` | Words. With a `size`, lines are broken to that width | `text`, `tall`, `align`, `color` |
| `picture` | An image or a drawing | `picture`, `tint`, `turn` |
| `box` | A panel, for others to be `in` | `back`, `edge`, `line`, `round` |
| `button` | Something to press | `press`, `opens`, `shuts` |
| `bar` | A meter | `value`, `most`, `low`, and `way` it fills: `right`, `left`, `up`, `down` |
| `pips` | Hearts, stars, ammunition | `value`, `most`, `shape` (`dot`, `heart`, `diamond`), or a `picture` and an `empty` one |
| `slider`, `toggle` | A value the player sets | `value`, `most`, `low` |
| `rows` | One of what is `in` it for each entry of a list | `rows`, `across`, `gap` |

| Any item | Is |
|---|---|
| `pin` | Where it hangs: `top left`, `top`, `top right`, `left`, `middle`, `right`, `bottom left`, `bottom`, `bottom right` |
| `at`, `size` | How far from there, and how large, in points of the file's `size` |
| `fill` | `wide`, `tall` or `all`: as large as what it is in, less what `at` leaves |
| `in` | The item it hangs in, which comes before it |
| `show` | [What must be so](story.md) for it to show: `hearts < 2` |
| `color`, `back`, `edge`, `over` | `"#rrggbb"`, with two more digits for how solid. `over` is laid on it under the pointer |
| `alpha` | How solid all of it is |

**`{hearts}` in a text writes the value.** `{time:clock}` writes seconds as `2:05`, and `{speed:1}` a number with one place.

## What is pressed

A click, a touch, **Enter** and a controller's first button press a button, and the arrows, the keys and the stick go from one to the next. `opens` shows another screen and `shuts = true` closes this one, with no code. `press = "restart"` begins the game again and `press = "fullscreen"` fills the screen or leaves it. Any other word goes to the rules:

<!-- example: not checked: a method of a game's rules -->
```jac
override def chose(stage: Stage, name: str, row: int) {
    if name == "buy" {
        self.buy(stage, str(stage.values["shop"][row]["name"]));
    }
}
```

A slider or a toggle sets its `value` itself, and the rules hear its name. What is pressed is part of the recording, so a replay presses it too, and `trial.press("resume")` presses it in a [test](index.md#a-game-played-by-a-test-jacgametrial).

## A list

```toml
[[item]]
name = "shop"
kind = "rows"
rows = "shop"
size = [420, 56]
gap = 8

[[item]]
name = "buy"
kind = "button"
in = "shop"
fill = "all"
text = "{name}: {cost} coins"
press = "buy"
show = "cost <= coins"
```

`stage.values["shop"]` is a list, such as [a table's rows](story.md#a-table). What is `in` the `rows` is made once for each entry, whose own fields its texts use beside the game's values. `across = 4` makes a grid of four to a line.

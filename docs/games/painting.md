---
description: Making a 2D game with jacgame - layers of painted art with depth, sprites and sheets of frames, puppets on bones, curved ground and tiles, water, light and haze on flat art, the side camera, one-way platforms, hit boxes, trails, custom looks, and importing from Aseprite, Photoshop and Spine.
keywords: 2D, 2D game, sprite, sprite sheet, spritesheet, tilemap, parallax, painted layers, puppet, skeletal animation, Spine, Aseprite, Photoshop, PSD, side-scroller, 2D platformer, Hollow Knight, Ori, hitbox, one-way platform, Side camera, Bank, Pool, Ribbon, Ambience, exojac create --game-2d
---
# 2D games

A 2D game is a scene of painted layers. Each layer is a picture that stands in the world at a depth of its own, so
what is far moves less as the camera goes, lamps light it, haze takes it, and it is drawn over what is behind it.
It has the scene file, the rules, the physics, the sound and the tests of [any game](index.md), and Studio
[edits it from the front](../toolchain/code.md#a-2d-game).

```sh
exojac create hollow --game-2d    # a small platformer to change into your game
cd hollow
exojac dev hollow                 # play it in a WebGPU browser
exojac dev window                 # play the same program in a desktop window
```

It has a hero cut in parts that hang on bones, a creature drawn as a sheet of frames, ground made of outlines, planks to
leap up through, water, an ability that opens the way to the last seed, and a stump that saves. Its files are
those of [the 3D starter](index.md), and its `rules` are 300 lines to read.

**The plane of play is z = 0.** x goes right, y up, and z away from the eye. What is at z = 6 is behind the hero, and what is at
z = -1.5 is in front of it.

## What an entity can be

These components are drawn as painted layers. Give any of them [the components of every scene](index.md#what-an-entity-can-be)
too: a `Light`, a `Speaker`, `Particles`, a `Body`, a `Sequence`.

| Component | Makes its entity |
|---|---|
| `Sprite` | A picture, or a [sheet of frames](#a-sheet-of-frames) that a clip or an `Animator` plays |
| `Puppet` | [Art cut in parts](#a-puppet) that hang on bones |
| `Bank` | [Ground drawn from an outline](#ground), curved or straight, with grass along its top |
| `Tiles` | [A map of tiles](#tiles) from one picture |
| `Pool` | [Water](#water) that waves, bends what is in it and rises in a splash |
| `Ribbon` | A trail behind it, or what the edge of a sword sweeps over |
| `Ambience` | The light, the haze and the wind on all of them |

They share these fields.

| Field | Is |
|---|---|
| `dots` | How many pixels of the picture a metre has. Art keeps the size it was painted at |
| `order` | What is drawn over what at the same depth: the higher later. Depth comes first |
| `color`, `alpha` | What its colors are multiplied by, and how solid it is |
| `lit` | How much of its light is the scene's. At 0 it is shown as it was painted, wherever it is |
| `shine` | Light it gives off, where its glow picture is bright |
| `haze` | How much of the haze reaches it |

A `Sprite` also has a `blur`, for what is out of focus near the eye, `add`, which adds light in place of covering, a `sway`
for the wind, `warp`, which bends what is behind it in place of being seen, `tiled` to repeat its picture over
`wide` and `tall`, and `pivot_x` and `pivot_y`, the part of it that stands where the entity is.

**A picture may have two companions.** `leaf_normal.png` beside `leaf.png` holds the shape of its surface, so a lamp that passes
lights the side it is on. `leaf_glow.png` is where it shines. Paint art in the light of an even day, and let the scene
color it.

### Light and haze

One entity has the `Ambience`. Its `light` multiplies every layer, `beam` is a light from afar, from `slant` degrees, on what has a normal picture, and
`haze` is the color that what is far fades into, `thick` of it for each metre past `start`. Haze is what makes twenty flat pictures a
place. The rules' `mood(scene)` gives another `jacgame.paints.Mood` for a picture, and `mixed` goes from one to
the next as the hero crosses from kingdom to kingdom. Every `Light` of the scene lights the layers too.

```toml
[entity.Ambience]
light = [0.5, 0.62, 0.72]
beam = [0.5, 0.7, 0.75]
haze = [0.24, 0.42, 0.46]
thick = 0.03
start = 12.0
```

A game with nothing solid drawn in it draws the lamps and the layers and leaves out the work of a 3D
picture. Return a `Sun` with no power from `sun()`.

## A sheet of frames

A `.sheet` is text that cuts one picture into frames. [Studio](../toolchain/code.md#one-asset-by-itself) writes it for you: open an image and
choose **Cut into frames**.

```toml
format = 1
image = "foes/burr"
cells = [6, 1]
dots = 100
pivot = [0.5, 0.05]

[[clip]]
name = "walk"
frames = [0, 1, 2, 3, 4, 5]
time = 0.08
marks = { "step" = [0, 3] }

[[box]]
name = "body"
at = [30, 24, 92, 98]
```

| Of the file | Is |
|---|---|
| `cells`, `count` | How many frames are across and down, and how many of those there are if not all |
| `rects` | In place of `cells`, the left, top, width and height of each frame |
| `pivot` | The part of a frame's width and height, from its lower left, that is where the entity is |
| `clip` | The `frames` it plays, each for `time` seconds or for its own of `times`. `loop = false` stops at the last |
| `marks` | [What happens](#what-happens-at-a-frame) at a place in the clip, counted from 0 |
| `box` | [Where it hits or is hit](#hitting-and-being-hit): left, top, width and height in pixels of the frame. `clip` and `frames` say when, and without them it is always there |

An `.aseprite` or `.ase` file in the assets is a sheet as it is. Its layers make the frames, its tags are the clips, its slices
the boxes, and the user data of a cel is what happens there.

An `Animator` beside the `Sprite` plays the clips, by itself, by its `clip` (once, if that says `loop = false`), or by the acts of [a moves file](characters.md#animation), as it does for a
model.

## A puppet

A `.puppet` is text too: bones, pictures that hang on them, and clips that turn them. Lengths are pixels of the art, y is up,
and angles are degrees that grow to the left.

```toml
format = 1
dots = 200

[[bone]]
name = "hips"
at = [0, 66]

[[bone]]
name = "head"
parent = "hips"
at = [2, 64]

[[part]]
name = "body"
bone = "hips"
image = "hero/body"

[[part]]
name = "head"
bone = "head"
image = "hero/head"
at = [0, -10]
pivot = [0.5, 0.0]

[[clip]]
name = "nod"
seconds = 1.2
turn.head = [[0.0, 0.0], [0.6, -8.0]]
move.hips = [[0.0, 0.0, 0.0], [0.6, 0.0, -3.0]]
marks.blink = [0.6]

[[box]]
name = "body"
bone = "hips"
at = [-34, -60, 68, 210]
```

- **Parts are drawn in their order,** the first at the back.
- **Keys** are rows of the second and its values: an angle for `turn`, x and y for `move`, and a scale of each for `size`. A
  word at the end of a row, or `ease` for the whole clip, says [how it goes on from there](characters.md#clips-of-its-own). A loop goes from its last key to its first.
- **A part several bones bend,** a cloak or a tail, has `spots`, an x and a y of the picture from 0 to 1 for each
  point, `corners`, three points for each triangle, and `binds`, for each point the bone's number, a place on it and its
  share, for each bone that holds it.
- **`show.lids = [[0.0, ""], [1.9, "hero/blink"], [2.0, ""]]`** in a clip changes the picture of the part `lids` at those seconds.
- The acts, blends, loose joints and goals of [a moves file](characters.md#animation) work on a puppet's bones as on a model's.

**From Spine:** import the `.json` that Spine exported, with its `.atlas` and pictures. Studio makes the `.puppet` beside it, and makes it
again when you export anew.

In Studio, [**Build**](../toolchain/code.md#making-things-by-hand) puts a puppet together from pictures, and **Animate** poses it.

## Drawn by hand

A `.draw` file is a picture kept as the strokes that made it. It is an image of the assets like a `.png`, and with several
frames a sheet too, so a `Sprite`, a `Puppet` or a screen shows it by its name. [Studio](../toolchain/code.md#making-things-by-hand) draws in it with a
pen or a mouse, and since it is text, an agent draws in it and changes one stroke of what a person drew.

```toml
format = 1
size = [256, 256]

[[layer]]
name = "color"

[[layer]]
name = "lines"

[[stroke]]
on = "color"
rings = ["60 200 128 40 196 200"]
color = "#e8533f"

[[stroke]]
on = "lines"
brush = "ink"
size = 7
path = "60 200 0.4 128 40 1 196 200 0.5"
```

| Of the file | Is |
|---|---|
| `size`, `dots` | Its pixels, and how many of them a metre has |
| `frames`, `pivot`, `clip`, `box` | Those of [a sheet](#a-sheet-of-frames). A clip's `frames` count from 0 |
| `pixel` | `true` for hard-edged pixel art |
| `wrap` | `true` for a picture that repeats: what leaves one side comes in at the other |
| `layer` | From the back to the front. Each has `alpha`, a `blend` (`normal`, `multiply`, `add`, `screen`), `shown`, `clip = true` to stay within the layer below, `still = true` for one drawing under every frame, and `image`, a picture of the assets that lies in it |

| Of a `[[stroke]]` | Is |
|---|---|
| `on`, `frame` | The layer and the frame it is in |
| `brush` | `pen`, `ink`, `pencil`, `paint`, `chalk` or `air` |
| `path` | An x, a y and how hard it presses for each point, from the upper left |
| `rings` | In place of `path`, closed outlines that are filled, each an x and a y for each point. One inside another is a hole |
| `color`, `size`, `alpha`, `soft` | Its color, its width in pixels, how solid it is and how soft its edge |
| `erase` | `true` takes away what is there |
| `within` | `true` paints only where the layer has paint already: shade that stays in its shape |
| `mirror` | `x` or `y` draws it on the other side too |

## Ground

A `Bank` is an outline of points, filled with one picture and edged with others laid along what faces up, sideways and down.
With a `Body` it is solid as it is drawn.

```toml
[entity.Bank]
points = [-19.0, 8.5, -16.6, 2.0, -13.0, 0.2, 2.0, 0.0, 11.0, 1.0, 13.0, -9.0, -19.0, -9.0]
fill = "ground/in"
top = "ground/top"
side = "ground/side"
dots = 110.0
grows = ["flora/grass1", "flora/grass2", "flora/fern"]

[entity.Body]
```

`smooth` curves it through its points. Without it, each square corner ends one brim and starts the next, and `top` overhangs there as a
capstone does, which suits walls and blocks. The `fill` repeats in both ways, so it must match at its edges. The brims repeat along
the line, and `lip` of their height lies outside it. `fade` is how many metres in the ground goes dark, which keeps its
repeats out of sight and the eye on the play. `grows` are pictures that stand along the top, one each `every` metres, and bend
from the wind and from what walks through them, which the rules' [`treads()`](index.md#a-game-jacgamegame) gives. With `closed = false` it is a line: a branch, a rope.

A platform to leap up through is `oneway = true` on its `Body`.

### Tiles

A `Tiles` is a map of squares of one picture, `cell` pixels to a side. `cells` has the number of the tile at each place, row by row
from the top left, and `across` is how many a row has. -1 is none. With a `Body` it is solid but for the tiles in `open`.

## Water

A `Pool` is `wide` metres of water, `deep` down from its entity. `stage.wet(at)` says how far under it a place is, a `Runner`
moves in it with `swim`, and `stage.splash(at, force)` throws its surface up.

## The hero and the camera

A [`Runner`](characters.md#a-hero) keeps to the plane with `lane`. `Side` in `jacgame.side` is the camera: it rests while the hero moves a
little, looks ahead of where it goes, waits for a landing before it follows a leap, and stays inside its `rooms`.
However fast a hero in one of those falls, the picture keeps them.

```jac
import from jacgame.camera { Perspective }
import from jacgame.game { Pad, Rules, Stage }
import from jacgame.runner { Runner }
import from jacgame.side { Room, Side }

obj Walk(Rules) {
    has hero: Runner | None = None,
        camera: Side = Side(),
        way: float = 1.0;

    override def begin(stage: Stage) {
        hero = stage.runner("hero", radius=0.26, height=1.1);
        (hero.lane, hero.nudge) = (0.0, 0.3);
        (hero.jump, hero.gravity) = (3.0, 42.0);
        self.camera.rooms = [Room(-18.0, -5.0, 51.0, 14.0)];
        self.camera.place(hero.at);
        self.hero = hero;
    }

    override def tick(stage: Stage, pad: Pad) {
        hero = self.hero;
        if hero is None {
            return;
        }
        if abs(pad.move_x) > 0.2 {
            self.way = 1.0 if pad.move_x > 0.0 else -1.0;
        }
        drops = pad.pressed("jump") and pad.move_y < -0.5;
        if drops {
            hero.drop();
        }
        hero.run(
            (pad.move_x, 0.0),
            1.0 / 60.0,
            pad.pressed("jump") and not drops,
            pad.held("jump"),
        );
        stage.place("hero", hero.at, (0.0, 0.0, 0.0), (self.way, 1.0, 1.0));
        self.camera.follow(hero.at, hero.velocity, self.way, hero.grounded, 1.0 / 60.0);
    }

    override def eye -> Perspective {
        return self.camera.eye();
    }
}
```

| Of a `Runner` | Is |
|---|---|
| `lane` | The z it keeps to |
| `nudge` | How far a corner above its head may push it aside in a leap, in metres |
| `drop()` | Falls through the one-way platform it stands on |
| `swim(wish, dt, pace, sink)` | One step in water: `wish` is right and up |

| Of a `Side` | Is |
|---|---|
| `away`, `fov`, `rise` | How far the eye is, how much it sees and how far above the feet it looks |
| `lead`, `zone_x`, `zone_y` | How far ahead it looks, and how far the hero goes before it follows |
| `rooms` | `Room(left, low, right, top, away)`: parts of the world it stays inside of, one at a time |
| `gaze`, `peek` | Where it looks in place of the hero, as at a boss, and metres up or down while the player asks |
| `shake(amount)` | Shakes it, less and less |
| `flat` | Every layer at the size it has in the plane of play, with no depth in how it moves |

## Making it hit

### What happens at a frame

A mark in a clip is a moment the rules can answer: a foot on the ground, the blade at its widest. `stage.happened("hero", "step")` is true in the step it
comes in.

### Hitting and being hit

Boxes move with the frame or the bone they are on. `stage.struck("hero", "blade", "Foe")` is the entities with the component
`Foe` whose box named `body` the hero's `blade` lies over now. `stage.boxes(id, name)` has the boxes themselves, as left, low,
right and top.

<!-- example: not checked: these lines belong in a game's `tick`, whose fields they use -->
```jac
for foe in stage.struck("hero", "blade", "Foe") {
    if foe.id not in self.hit {
        self.hit.add(foe.id);
        stage.halt(0.06);
        stage.rumble(0.3, 0.5, 0.1);
        stage.dye(foe.id, Dye(washed=1.0));
        self.camera.shake(0.25);
    }
}
```

| Of `stage` | Does |
|---|---|
| `halt(seconds)` | Holds everything still for a moment as a blow lands |
| `dye(id, dye)` | Colors it by a `jacgame.painted.Dye`: `washed` with white as it is struck, `alpha`, `shine`, a `look` |
| `ripple(at, reach, strength, seconds)` | Sends a ring through the picture that bends it |
| `rumble(low, high, seconds)` | Shakes the controller, where it can |
| `muffle(amount)` | Dulls every sound: under water, or for a second after a hard blow |
| `picture(id, parts, at)`, `erase(id)` | Shows a layer no entity stands for, such as the arc of a swing, and takes it away |
| `joint(id, bone)` | Where a puppet's bone is, for a flame on a head or a spark at a tip |

## A look of your own

A **look** is a kernel in Jac that is given the color of a pixel and gives back another: a leaf that burns from its edge, stone that
runs like water. It is woven into the pass that draws every layer, so layers of any look lie in one order. Name it in the
level's `looks`, and in the `look` of a `Sprite` with up to four `values`, or in a `Dye` from the rules.

```jac
import math;
import from accel { tensor, kernel }
import from jacgame.level { Level }
import from jacgame.looks { look }

def burnt(
    i: int,
    seen: tensor[f32, _, 4],
    place: tensor[f32, _, 4],
    values: tensor[f32, _, 4],
    out: tensor[f32, _, 4],
) {
    gone = values[i, 0];
    height = place[i, 1];
    keep = f32(1.0) if height > gone else f32(0.0);
    for lane in range(4) {
        out[i, lane] = seen[i, lane] * keep;
    }
}

glob world: Level = Level(
    "world.scene", looks=[look("burnt", kernel(burnt).code("portable"))]
);
```

`seen` and `out` are red, green, blue and alpha, with the colors multiplied by the alpha. `place` is where the pixel is on
the picture, `world` where it is in the scene, `values` the entity's own four numbers and `clock` the seconds. A
second kernel, `look(name, color, place)`, moves the place the color is read from.

## From other tools

Keep what you made in its own tool, in the assets folder. Studio reads it or turns it into what the game reads, and does so again each time
you save it there ([importing](../toolchain/code.md#assets-and-importing)).

| File | Becomes |
|---|---|
| `.aseprite`, `.ase` | A sheet of frames, read as it is |
| `.psd` | A scene of sprites, one for each layer, at its place, with its opacity and blend |
| Spine's `.json` with its `.atlas` | A puppet: bones, meshes, weights, clips, events and boxes |

Whatever else you draw with, export PNG with a clear background.

## Making it good

- **Depth sells it.** Use at least five: a far backdrop, haze-pale shapes, trunks behind, the plane of play, and dark, blurred leaves
  close to the eye.
- **Keep the plane of play the clearest.** The strongest contrast and the warmest color are the hero and what it can touch. What is behind
  is paler, what is in front is dark.
- **Edge the ground with life.** `grows`, a few plants by hand and stones, and no straight line longer than the hero can leap.
- **Give each blow four answers** in the same step: `halt`, a flash, sparks and a shake.
- **Stretch and squash** in the clips of the leap and the landing, and let cloth and hair follow late.
- **Let light move.** The hero carries a `Light`, embers drift, lanterns sway.

For a game of whole pixels on a small screen, or one drawn by code alone, use [a pixel canvas](canvas.md).

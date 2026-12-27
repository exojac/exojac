---
description: Sculpting a game's models from text - .clay files, their shapes and how they flow into one another, characters with joints and clips, trees and rocks, land with hills, terraces, shores, caves and arches, and what each costs.
keywords: clay, sculpt, model a character, blend, limb, joint, clip, cave, stylised, low poly
---
# Sculpting models

A `.clay` file in the [assets](index.md#assets) is a model written as text: shapes that are added to one another or cut away, and flow together as softly as you say. It is smooth, and it needs no other tool. `assets/hero.clay` is the mesh `hero`, as `assets/hero.glb` would be, so a `Model`, an `Animator`, a fitting and Studio take it in the same way. Save the file and the game shows it, with no code to compile.

```toml
format = 1
detail = 0.05

[[shape]]
form = "ball"
at = [0.0, 0.5, 0.0]
size = [1.0, 0.9, 1.0]
color = "#8d5fd3"

[[shape]]
form = "limb"
at = [-0.2, 0.85, 0.0]
to = [-0.35, 1.2, 0.0]
ends = [0.1, 0.02]
color = "#ffe2b8"
blend = 0.06
mirror = true
```

`detail` is how fine the surface is, in metres. Without it a model is 72 cells across. Halve it and the model has four times the triangles: a hero wants about 0.03, a tree 0.12, an island 0.8. A character ends up at 5,000 to 15,000 triangles.

A model stands on y 0, faces +z, and is as large in metres as it is in the game.

## Shapes

Shapes are taken in order. Each is added to what is there, or cut out of it.

| `form` | Is | Of its own |
|---|---|---|
| `ball` | A ball or an egg, of `size` | |
| `box` | A box of `size` | `round`, how far its edges are rounded |
| `drum` | A cylinder or a cone of `size`, standing up | `round`; `tip`, how wide its top is beside its bottom: 0 is a point |
| `limb` | An arm, a horn, a trunk: from `at` to `to` | `ends`, its radius at each end |
| `ring` | A ring lying flat, `size` across and as thick as its height | |
| `star` | A star that faces +z | `points`, `round` |
| `tuft` | Grass: thin blades that stand on `at`, within `size`. A blade is six triangles, so scatter it by the thousand | `blades`, how many |
| `land` | [Hills](#land) | |

| Any shape | Is |
|---|---|
| `at`, `turn`, `size` | Its middle, its yaw, pitch and roll in degrees, and its whole width, height and depth |
| `color` | `"#rrggbb"`, as it looks in full light |
| `top`, `steep` | Another color where the surface faces up, and how many degrees from level it still does: grass on a rock, light on a tree |
| `blend` | How many metres it flows into what is there. 0 leaves an edge |
| `cut` | `true` takes it away: a mouth, a cave. What it leaves has its `color` |
| `apart` | `true` keeps it a part of its own, finer than the rest: eyes, buttons, gloves. Nothing flows into it |
| `mirror` | `true` makes the same on the other side of x 0. A `joint` whose name ends in `_l` becomes `_r` |
| `joint` | The [joint](#a-character) it follows |
| `bumps`, `grain` | How deep the surface is rough, and how far apart its bumps are, in metres. Leaves, rock |
| `vary` | How much its color wanders, from 0 to 1. 0.1 is enough to look alive |
| `roughness`, `metal`, `glow` | From 0 to 1, and the light it gives off |
| `seed`, `name` | Another number is other bumps. The name is for you, and for what an error says |

Give one body `blend` from shape to shape, and what sits on it `apart`. Big simple shapes read best from a game's camera: a large head, thick limbs, two or three strong colors.

## A character

Joints make it move. Each has a `name`, a `parent` and the place it turns about, `at`, in the model as it stands. Shapes name the joint they follow, and where two flow into one another the skin bends between their joints.

```toml
format = 1

[[joint]]
name = "hips"
at = [0.0, 0.5, 0.0]

[[joint]]
name = "leg_l"
parent = "hips"
at = [-0.1, 0.45, 0.0]
mirror = true

[[shape]]
form = "ball"
at = [0.0, 0.7, 0.0]
size = [0.5, 0.6, 0.45]
color = "#1f9e96"
joint = "hips"

[[shape]]
form = "limb"
at = [-0.1, 0.45, 0.0]
to = [-0.1, 0.1, 0.0]
ends = [0.08, 0.07]
color = "#2b5d74"
blend = 0.04
mirror = true
joint = "leg_l"

[[clip]]
name = "run"
seconds = 0.5
opposite = true

[clip.turn]
leg_l = [[0.0, 0.0, -50.0, 0.0], [0.25, 0.0, 50.0, 0.0]]

[clip.move]
hips = [[0.0, 0.0, 0.0, 0.0], [0.125, 0.0, 0.07, 0.0], [0.25, 0.0, 0.0, 0.0], [0.375, 0.0, 0.07, 0.0]]
```

| Of a `[[clip]]` | Is |
|---|---|
| `name`, `seconds` | What a [moves file](characters.md#animation) calls it, and how long it lasts |
| `loop` | `false` stops at its end. A clip that loops goes back to its first keys by itself |
| `opposite` | `true` gives each `_r` joint what its `_l` does, mirrored and half a clip later: write one arm and one leg of a run |
| `[clip.turn]` | Keys of a joint: the second, then yaw, pitch and roll in degrees from how it stands. A positive pitch tips it forward, and swings what hangs down back |
| `[clip.move]` | The second, then how far it moves in x, y and z |
| `[clip.size]` | The second, then its size in x, y and z. Squash and stretch: `[0.0, 1.2, 0.8, 1.2]` as it lands |

An idle, a run, a rise, a fall and a strike are enough for a hero that feels alive, each of two to four keys. The starter's `hero.clay` and `hero.moves` have all five. Give loose things a joint of their own, a scarf or a leaf, and turn them against the run.

## Land

`form = "land"` is ground: hills over a square, terraces if you like, and a shore. The other shapes flow into it or are cut out of it, so a land has caves, arches and overhangs.

```toml
format = 1
detail = 1.0

[[shape]]
form = "land"
at = [0.0, -7.0, 0.0]
size = [300.0, 45.0, 300.0]
feature = 80.0
steps = 6.0
shore = 50.0
seed = 4
color = "#c98f5c"
top = "#6cb845"
steep = 34.0

[[shape]]
name = "arch"
form = "ring"
at = [60.0, 6.0, -40.0]
turn = [0.0, 0.0, 90.0]
size = [30.0, 7.0, 30.0]
color = "#c07f55"
top = "#6cb845"
blend = 4.0
bumps = 1.0
grain = 6.0

[[shape]]
name = "cave"
form = "limb"
at = [-20.0, 6.0, 0.0]
to = [30.0, 7.0, 40.0]
ends = [5.0, 6.0]
color = "#7b5a78"
cut = true
blend = 1.5
```

| Of a `land` | Is |
|---|---|
| `at` | The middle of its lowest level. Below 0 its low parts are under a sea at 0 |
| `size` | How wide it is, how high its highest hill can be, and how deep |
| `feature` | Metres from one hill to the next |
| `rough` | How much small shape there is on the large, from 0 to 1. 0.3 is smooth |
| `steps` | Metres from one terrace to the next. A hero that jumps 2.6 metres climbs steps of 2.5, and needs a way or an ability for 5. 0 has none |
| `shore` | Metres over which its rim comes down to its lowest level |
| `under` | How thick it is in the middle, for an island in the air. 0 is ground that has no underside |

The line between `top` and `color` is drawn sharp, however large the cells are. A land of 300 metres at `detail = 1.0` takes about two seconds to sculpt, [once](worlds.md#a-large-world). Build a larger world of [several](worlds.md#a-large-world).

## A mesh made by code

Code can make one too: a `jacgame.mesh.Mesh` given to the [`Level`](index.md#a-level-jacgamelevel) by name. Use it for what is worked out, not for what is modelled: each change is a build. A name that the program and the assets both use is refused.

| Of a `Mesh` | Adds |
|---|---|
| `box(x, y, z, width, height, depth, material)` | A box around that point |
| `ball(x, y, z, radius, material, sides=20)` | A ball around that point |
| `frustum(x, y, z, bottom, top, height, material, sides=24, caps=True)` | A cylinder or a cone that stands on that point, with the radius it has at its bottom and top |
| `vertex(x, y, z, nx, ny, nz, material)`, `triangle(a, b, c)` | Your own points and faces. The front of a triangle is the side its corners' cross product points to |
| `extend(part)` | Another mesh |

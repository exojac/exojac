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
| `tuft` | Grass: thin curved blades that stand on `at`, within `size` | `blades`, how many. 100 to a patch of 1.5 metres is a meadow |
| `leaves` | [Leaves](#what-grows) all over a ball of `size` | `blades`; `ends`, how long and how wide a leaf is; `stand`, from 0, lying flat, to 1, standing out like fur |
| `frond` | A stalk's leaflets, both sides of the way from `at` to `to`: a palm, a fern | `blades`; `ends`, a leaflet's length and width; `bend`, how high its middle rises over the straight line |
| `trail` | A trodden way. It adds nothing: it paints what faces up along it, `size[0]` metres wide, where that lies within `size[1]` of `at` in height | `path`, two or more places `[x, z]` |
| `stroke` | Clay laid along a path: `path` has an x, a y, a z and a radius for each point. `cut` carves it away | `path` |
| `dab` | Paint along such a path. It adds nothing and colors what it touches | `path`; `soft`, from 0 to 1, how its edge fades |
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
| `crag`, `blocks` | How far blocks stand out of its sides, and how wide and how tall a block is, `[wide, tall]`, all in metres: a cliff, a boulder, an arch. What faces up stays level, so it can be walked on. Tall blocks, `[7.0, 40.0]`, are a sheer wall; low ones leave ledges a hero climbs. A `land` has none |
| `ledges` | On a shape with a `crag`: layers of rock, `[tall, deep]` in metres. The soft foot of each layer is worn back by up to `deep` and its hard top stands over it, and each has a tone of its own: a mesa, a sea cliff. A layer taller than a hero jumps cannot be climbed |
| `texture`, `top_texture`, `wrap` | What it is covered with [from close by](#textures), what covers the part that faces up, and how many metres that covers |
| `vary` | How much its color wanders, from 0 to 1. 0.1 is enough to look alive |
| `roughness`, `metal`, `glow` | From 0 to 1, and the light it gives off. Gold is `metal = 1.0` with `roughness = 0.25`, and reflects what is around it |
| `coat`, `cloth`, `leaf`, `skin` | What it is made of, from 0 to 1: a clear lacquer, for paint, wet stone and ice; the sheen of fibers; light from behind shining through, for grass and petals; light spreading under it. The strongest of the four counts |
| `seed`, `name` | Another number is other bumps. The name is for you, and for what an error says |

The line between two shapes of different textures is ragged, as grass meets rock, and is worked out at each pixel.

Give one body `blend` from shape to shape, and what sits on it `apart`. Big simple shapes read best from a game's camera: a large head, thick limbs, two or three strong colors.

## What grows

Grass, leaves and fronds are thin leaves of geometry, not images. They are lit from both sides, sway with a [`Scatter`](worlds.md) and thin out with distance: far away a third and then a ninth of them stand, each wider, so a whole land can be covered. A character's follow its joints and keep all of them.

```toml
format = 1
detail = 0.14

[[shape]]
form = "limb"
at = [0.0, -0.6, 0.0]
to = [0.2, 3.2, 0.0]
ends = [0.45, 0.2]
color = "#6d5038"
texture = "bark"

[[shape]]
form = "ball"
at = [0.2, 4.6, 0.0]
size = [2.0, 1.5, 2.0]
color = "#1c3512"
apart = true

[[shape]]
form = "leaves"
at = [0.2, 4.6, 0.0]
size = [3.9, 3.0, 3.8]
ends = [0.46, 0.27]
blades = 1300
bumps = 0.3
color = "#35601f"
top = "#a3bd4c"
leaf = 0.6
```

- **A tree** is a trunk and three to five such balls, each with a dark ball of half its size inside, so that no sky shows through. A leaf half as long as a hand's breadth is lost at a game's distance: 0.3 to 0.5 metres reads well.
- **Fur and hair** are `leaves` with `stand` at 0.4 and `ends` such as `[0.1, 0.02]`, over a ball of the same color.
- `color` is the root of a blade and the shaded side of a crown, `top` its tip and its lit side. Take the grass's `top` close to the ground's own color, and the edge of a meadow does not show.

## Textures

`texture` covers a shape with one of the engine's own, or with a `.grain` file of the assets. It needs no UVs: it is laid on from three sides and keeps its size on a model drawn larger.

The engine's own are `grass`, `soil`, `rock`, `strata`, `sand`, `snow`, `ice`, `wood`, `planks`, `bark`, `leaves`, `cloth`, `wool`, `stone`, `metal` and `skin`. Each varies the shape's `color` and does not replace it, and adds bumps, roughness and shade in its hollows. `wrap` says how many metres one tile covers, and a small character wants less: 0.3 for skin.

A `.grain` is a texture written as text: layers over one another, each a pattern that raises or lowers the surface and tints it.

```toml
format = 1
size = 2.0
depth = 0.06
color = "#9a8a7c"
rough = 0.9

[[layer]]
pattern = "chips"
scale = 6
warp = 0.2
depth = 0.8
color = "#8b7a6c"
other = "#ab9c8e"

[[layer]]
pattern = "strokes"
count = 900
length = 0.06
width = 0.006
depth = 0.6
over = true
color = "#5f7a34"
other = "#8fa650"
patchy = 0.9
```

| Of a `.grain` | Is |
|---|---|
| `size`, `depth` | Metres the tile covers, and metres from its lowest point to its highest |
| `color`, `rough` | What it starts from |
| `hollow`, `wear` | How dark its hollows are, and how light its edges |

| Of a `[[layer]]` | Is |
|---|---|
| `pattern` | `noise`, `ridge`, `cells`, `cracks`, `chips`, `waves`, `strokes`, `weave`, `planks` or `bricks` |
| `scale`, `tall` | How many across the tile, and how many down it if that is another number |
| `octaves`, `warp` | How much small noise lies on the large, and how far the pattern is bent out of line |
| `low`, `high` | The part of the pattern that counts, from 0 to 1: `low = 0.85` keeps only the middle of a crack |
| `depth` | How much it raises the surface, beside the other layers. Below 0 it cuts in |
| `color`, `other` | Its color, or two between which each stone, plank or stroke takes its own |
| `share`, `rough` | How much of that color it lays on, and how rough it is |
| `patchy` | How much it comes and goes over the tile, from 0 to 1 |
| `over` | `true` lies on top, where it is higher: blades of grass, straw |
| `count`, `length`, `width`, `lean`, `spread` | Of `strokes`: how many, their size as a part of the tile, the way they lie and how much that varies, in radians |
| `seed` | Another number is another arrangement |

A [`.material`](index.md#assets) takes a `texture` and a `wrap` too, for a model made elsewhere.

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
| `ease`, `marks`, `from` | [How it goes from key to key, what happens at a second, and a clip it begins with](characters.md#clips-of-its-own) |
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

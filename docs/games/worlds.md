---
description: Building a large game world with jacgame - land with hills and caves, standing things on the ground, what is solid, water, grass and trees, areas that load near the camera, sky and light, skies painted from text, terrain from a height image, and what a world costs.
keywords: open world, land, island, terrain, water, sea, grass, trees, Scatter, Stand, Body, Instance, Water, biome, kingdom, sky, Sky, Weather, clouds, mist, sunset, stars
---
# An open world

A world is one or more [lands](sculpting.md#land), a sea, what grows, and what stands there. All of it is text: the shapes in `assets`, the places in the scene file.

## The ground

```toml
[[entity]]
id = "isle"
name = "Isle"

[entity.Model]
mesh = "isle"

[entity.Body]

[[entity]]
id = "bench"
name = "Bench"
at = [9.0, 40.0, -26.0]

[entity.Model]
mesh = "bench"

[entity.Body]

[entity.Stand]
```

- **`Body` makes an entity solid,** as its model is: the ground, a wall, a bridge, a crate. Without it things pass through. A `Terrain` is always solid.
- **`Stand` puts an entity on the ground.** Nobody knows how high a hill is at x 9, z -26. Place the entity well above and give it `Stand`: it goes down to the nearest `Body` below. `lift` holds it that many metres above, as a coin is. Use it for everything that stands on uneven ground, the hero first.

| `Body` | Is |
|---|---|
| `mass` | 0 stays where the scene, a [`Sequence`](characters.md#paths) or the rules put it, and carries who stands on it. More is a loose thing that is pushed about |
| `friction`, `bounce` | How much it grips, and how much of a fall it gives back |
| `passes` | `true` lets everything through, for a place the rules watch: `stage.within("gate")` is who is in it |

A model is solid by its mesh. Something that moves is solid as the hull around it. The model's [fitting](index.md#assets) can say `hull`, `box` or `ball` in place of its mesh, which is right for whatever is not walked on.

## What grows

A `Scatter` covers ground with a model. `ground` names the entity it grows on: a land, any other model, or a [terrain](#ground-from-a-height-image). On a model, `texture` keeps it to one [texture](sculpting.md#textures): grass on `grass`, and none on a stone floor. Nothing grows through what stands there with a `Body`. It grows on every floor there is, so also under an arch and in a cave, wherever the model has the room to stand. What should keep out of a cave says so with `texture` or `lowest`. `clump` gathers it into clumps with clearings between them, from 0, evenly spread, to 1, and `breadth` is how wide those are in metres. Two scatters with the same `seed` and `breadth` gather in the same places, such as ferns around bushes. Give a clumped one two or three times the `density`, since its clearings stay empty. `foot` keeps it within so many metres of the foot of something steep: chips and fallen slabs under a cliff, which also hide the line where the two meet.

```toml
[[entity]]
id = "woods"
name = "Woods"

[entity.Scatter]
mesh = "tree"
ground = "isle"
density = 0.5
lowest = 2.0
steep = 22.0
trunk = 0.7
sway = 0.05
```

| Field | Is |
|---|---|
| `radius` | How far from the entity it reaches. 0 covers all of the ground |
| `density` | How many there are on 100 square metres. Trees 0.5, tufts of grass 60 to 200 |
| `lowest`, `highest` | Between which heights of the world it grows. Above the beach, below the snow |
| `steep` | The steepest slope it grows on, in degrees |
| `tint`, `drift` | A color that whole patches turn toward, and how far, from 0 to 1: dry grass among green. They differ in height too |
| `trunk` | Metres across of the post in the middle that is solid. 0 lets things through |
| `seed`, `size`, `vary` | Another arrangement, how large each is, and how much they differ, from 0 to 1 |
| `sway` | How far the wind bends them, from 0 to 1. Grass 0.8, a tree 0.05. 0 for stones |
| `lean`, `sink` | How much each leans with the slope, and how deep it is in the ground |
| `grows` | On a terrain, the painted ground it grows on: `all`, `bare`, `red`, `green` or `blue` |

**Give what grows a `sway`.** A meadow that stands still reads as a model of one. The wind comes in gusts that cross the land, and bends a thing the more the higher up, from where its entity is: its foot stays. A `Model` has a `sway` too, for a flag, a sail or a tree placed by hand. Shadows and what is solid stay where they are, so keep a tree by 0.1.

**Mind the triangles of what is scattered.** A tuft of grass is under 100 as the form [`tuft`](sculpting.md#shapes), and thousands as limbs. A tree is 3,000 to 6,000. Studio shows how many a model has. Keep woods away from where the game begins and from paths, so that no crown comes between the camera and the hero.

One scatter has 20,000 things at most, and thins out beyond that. Grass over a large land wants a `radius` and one entity for each meadow.

## See it from above

Place nothing by guessing. A map shows the ground, the water, a grid in metres and everything the scene places, by its id:

```sh
exojac run isles_desktop -- --map map.png        # all of it
exojac run isles_desktop -- --map map.png 120    # 120 metres across the middle
```

It needs no window. `x` grows to the right and `z` upward, so what the camera sees at yaw 0 is up. A line closes each 5 metres of height. In a test, `trial.map("map.png", across=60.0, around=(40.0, -20.0))` draws one part. Look at it after each change to the land and before you place what stands on it.

## Water

`Water` is a flat sheet as wide and deep as its entity's `size`, at its height: a sea, a lake, a pool in a cave.

```toml
[[entity]]
id = "sea"
name = "Sea"
size = [2000.0, 1.0, 2000.0]

[entity.Water]
```

| Field | Is |
|---|---|
| `color` | Linear red, green and blue where it is deep |
| `clear` | Metres you can see into it. The bottom shows through where it is shallower |
| `waves` | From 0, a mirror, to 1 |
| `foam` | How deep it still is where it turns white at the shore |

Water reflects the sky, and the shore, the bridge and the boat that are in the picture. What lies under it wavers with the waves.

`stage.wet(at)` is how far a point is under water. What water does to the hero is the rules': the starter wakes it at the last bench.

## Can it be reached

A thing on a peak that no leap gets to looks like any other from above. `trial.reach` walks and leaps over the whole level, from where the hero stands, and knows every place they can get to. It takes a few seconds for 400 metres of land, and some more for a hero that swims. This is the starter's test:

<!-- example: not checked: these lines are in the starter's `trial.test.jac` -->
```jac
test "a hero can walk and leap to every shard but the last, which wants the wings" {
    (game, trial) = played();
    hero = game.hero;
    assert hero is not None;
    def missed(leaps: list[float]) -> list[str] {
        ways = trial.reach(hero, leaps);
        return [
            actor.id
            for actor in trial.stage.having("Shard")
            if not ways.holds(actor.at, up=sum(leaps) + 1.6)
        ];
    }
    assert missed([hero.jump]) == ["shard-8"], str(missed([hero.jump]));
    assert missed([hero.jump, hero.jump]) == [];
}
```

| Of `reach` | Is |
|---|---|
| `leaps` | The height of each leap the hero has in a row, in metres: `[2.6]`, or `[2.6, 2.6]` with a second one in the air |
| `dash`, `climbs` | How many metres a dash adds to a leap, and whether the hero climbs steep walls |
| `springs` | What throws a hero up: for each pad its place and how high it throws, `[(at, 13.0)]` |
| `swims` | How high the hero leaps out of the water, `2.6`. Water too deep to wade stops a hero that has none |
| `breath` | How many metres it swims before it must be out again. As far as it likes unless said |
| `across`, `around` | How wide a square of the level it covers and its middle, for one kingdom of several. All of what is loaded unless said |

| Of what it answers | Is |
|---|---|
| `holds(at, up, aside)` | Whether there is ground the hero gets to within that far below or above and beside a place |
| `hard(at)` | How much of the hero's best leap the worst one on the way asks for: 0 is a walk, 1 all of it |
| `way(at)` | The way there, a list of spots, each with `at` and whether it is `leapt` to, or `ridden` to on a lift |

Ask it twice for each ability: that what the ability opens is reached with it, and is **not** reached without. Then the lock holds. It rides what a playing [`Sequence`](characters.md#paths) moves, wherever that goes, and takes what the rules move to be where it is now. It knows no creatures. It finds sound ways, not a scramble up a slope that a lucky player makes. So look into each `no`: play it, lower the peak, or put a ledge or a spring on the way.

## Light and air

The game's `sun()` sets the time of day. Return one [`Sun`](index.md#what-a-rule-gives-back-or-paints-with) for noon and another for a cave or a kingdom at dusk, and mix them over a second as the hero crosses.

<!-- example: not checked: a method of a game's `Rules`, whose fields it uses -->
```jac
override def sun -> Sun {
    sun = super.sun();
    sun.elevation = 0.25;
    (sun.red, sun.green, sun.blue) = (1.0, 0.62, 0.36);
    sun.haze = 0.002;
    return sun;
}
```

`power` is the sun, `sky` how bright the sky is beside it, `fill` how light it is in the shade, `haze` how soon the distance fades, and `reach` how far from the camera shadows reach. A game starts with a `fill` of 1.8, which is cheerful: 1 is what the sky and the ground would do, for a night or a grave place. A hero who is lost to sight under an arch wants more of it, not a brighter `sky`, which pales the whole picture. A `color` in full light looks as it was written, so choose colors for noon and let the light change them. Give each kingdom three colors that no other has, and a landmark to see from afar.

## The sky

A `.sky` file in the [assets](index.md#assets) is the sky around the scene, painted from text. It lights the scene in its colors too. Give an entity the component `Sky` with the file's name as `panorama`:

```toml
format = 1
top = "#1358d0"
middle = "#3f9fff"
low = "#b4e4ff"
ground = "#8ccbe8"

[clouds]
cover = 0.45
size = 1.0
color = "#ffffff"
shade = "#b4cff2"
```

| Key | Is |
|---|---|
| `top`, `middle`, `low`, `ground` | Its colors overhead, halfway, at the horizon and below it |
| `bright` | How many times as bright all of it is. 1 |
| `stars` | From 0 to 1. They show best in a dark sky |
| `[clouds]` | `cover` from 0, a clear sky, to 1; `size`; their `color` in light and in `shade`; and a `seed` for others |
| `[sun]` | A sun to look at: where it is, as a `turn` from +z toward +x and a `height`, in degrees; its `color`, its `size` in degrees and its `glow`. Set the game's `sun()` to shine from there |

Change it while the game goes on, as the hero comes into another kingdom, falls into a cave or wins at dawn:

<!-- example: not checked: a line of a rule's `tick`, where the hero crosses into a kingdom -->
```jac
stage.sky("dusk", fade=3.0);
```

The sky and its light go over to the new one in that many seconds. `stage.sky("")` goes back to the scene's own. `Sky.light` is how much a sky lights the scene beside how bright it looks. An `.hdr` or `.exr` panorama is used in the same ways. Without a `Sky` the air itself is the sky, blue at noon and red when the sun is low.

## The weather

Without a `Sky`, give one entity the component `Weather` for clouds with volume. They drift, are lit through by the sun, redden with it and shade the ground:

```toml
[[entity]]
id = "weather"
name = "Weather"

[entity.Weather]
clouds = 0.45
thick = 1.0
mist = 0.003
```

| Field | Is |
|---|---|
| `clouds` | How much of the sky they cover, from 0 to 1 |
| `thick` | How dense they are: 0.4 for wisps, 2 for a storm |
| `base`, `height` | Where they begin and how tall they are, in metres |
| `breadth` | Metres across which their pattern repeats, and so how large each is |
| `wind` | Metres a second at which they drift, along X and Z |
| `mist`, `settles` | How thick the mist is at the entity's height, with shafts of light through it, and the metres above it over which it thins out |
| `tint` | What the sky's own red, green and blue are multiplied by: a violet night, a golden desert |
| `stars` | How bright the stars are, from 0 to 1, in a dark sky |

**A kingdom has an air of its own.** Give each a `Sun`, an `Air` and a `Look`, and mix them a little at every step toward the kingdom the hero is in. Nothing is prepared again, so the weather turns as the hero crosses:

<!-- example: not checked: methods of a game's `Rules`, whose fields they use -->
```jac
impl Wander.tick(stage: Stage, pad: Pad) {
    land = self.lands[self.nearest(stage)];
    self.sky = self.sky.mixed(land.air, 0.02);
    self.light = self.light.mixed(land.sun, 0.02);
    self.taken = self.taken.mixed(land.look, 0.02);
}

impl Wander.air(scene: Air) -> Air {
    return self.sky;
}
```

A `Sky` with clouds painted on it covers these. Its mist still shows.

`Light` and `glow` make a cave worth entering: glowing shards, a lamp by a bench, mushrooms.

## A large world

An `Instance` places a scene file of the assets: a lamp post, a house, a whole village. Its entities
come in under the entity that places them, as `post-2/bulb`, and are drawn and played as the scene's
own. A change to the scene's file shows in every place it is in. A scene may place others, but not itself.

```toml
[[entity]]
id = "village"
name = "Village"
at = [400.0, 0.0, 120.0]

[entity.Instance]
scene = "areas/village"
reach = 250.0
```

**`tweaks` is what one copy alone has,** over what its scene says. Each is a line of the entity in
the scene, a component and a field if it is one's, and the value:

```toml
[entity.Instance]
scene = "lamp_post"
tweaks = ["bulb.Light.power = 900.0", "pole.at = [0.0, 1.0, 0.0]"]
```

**`reach` makes a scene an area.** It loads when the camera comes that near and leaves when the
camera is a little farther away than that. Its models are read ahead of time while the game goes on.
Without `reach` it is always there. So a large world is a scene of areas, and
only those near the camera take memory.

A rule that keeps something for each entity hears of both:

<!-- example: not checked: two methods of a game's `Rules`, whose fields they use -->
```jac
override def arrive(stage: Stage, actors: list[Actor]) {
    for actor in actors {
        if "Coin" in actor.parts {
            self.coins[actor.id] = actor.at;
        }
    }
}

override def leave(stage: Stage, ids: list[str]) {
    for id in ids {
        self.coins.pop(id, None);
    }
}
```

Positions are single-precision numbers on the graphics card. At 10 km from the origin they are a
millimetre apart, and at 100 km eight millimetres, where fine motion starts to shake.

**Build it kingdom by kingdom.** One land of 200 to 400 metres is a kingdom. Put each in a scene of its own, `assets/areas/desert.scene`, with its land, its trees and what is in it, and place it by an `Instance` with a `reach` that is more than you can see of it. Lands a few hundred metres apart over a sea, joined by a bridge, a boat or an ability, feel larger than one land of the same size.

**Show the next kingdom from this one.** What is beyond its `reach` is not there at all, so say what stands in for it: the same shapes in a file of their own, `desert-far.clay` with `detail = 3.0`, named by `far = "desert-far"` beside the `reach`. It is some 50,000 triangles, it goes as the kingdom loads and comes back as it leaves, and it is what makes a horizon worth walking to.

What keeps it quick:

| Of | Stay within |
|---|---|
| Triangles in view | 1 to 2 million. A land draws fewer from afar by itself |
| A land's `detail` | 0.8 to 1.2 for one you walk on, 2 or 3 for one only seen |
| Different models | A few dozen. The same model many times costs little |
| Memory of a page | 2 GB, all that a browser gives a program. A land of 300 metres at `detail = 1.0` takes some 50 MB while it is loaded |
| Lights with `shadow` | Four near the camera |

`observe` and Studio's **Build** say what a frame costs.

A model is sculpted once, on threads beside the game, and kept until its text changes: among the
desktop's caches, or in the browser. So a large world opens slowly the first time, and in a few
seconds after that. A level also keeps how much room it has needed, so that the first way into a
kingdom may stop the game for half a second, and the next does not.

## Ground from a height image

A `Terrain` is a square of ground whose heights are an image: a 16-bit PNG, or a `.r16` or `.raw`
file of 16-bit little-endian numbers. Black is the entity's own height and white is its size above that,
so `size = [256.0, 40.0, 256.0]` is ground 256 metres across with hills up to 40.

```toml
[entity.Terrain]
heights = "land"
material = "grass"
paint = "land-paint"
red = "rock"
green = "sand"
repeat = 4.0
```

The `paint` image says where the `red`, `green` and `blue` materials are, and `material` is what is
left. Their images repeat every `repeat` metres. The ground is drawn with fewer triangles from
afar. [Studio's brushes](../toolchain/code.md#terrain) shape and paint it. In a rule,
`stage.ground(id).height(x, z)` is the height at a point counted from the terrain's middle.

Use a terrain when the heights come from another tool, or when a person will shape the ground with Studio's brushes. Use a land for everything else: it can have caves.

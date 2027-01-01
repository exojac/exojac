---
description: Making, testing and sharing a game with jacgame - one program played natively with Vulkan and in a page with WebGPU, its project, level, assets, components, rules, stage, input, display and saves, and the tests that play it.
keywords: game, engine, jacgame, player, assets, material, prefab, typeface, Level, Rules, Trial, stage, pad, tick, exojac create --game
---
# Making games

JacGame is exojac's game engine. It comes with exojac: a game imports `jacgame`, and nothing is
installed. A game is one program. A desktop runs it as native code and draws with Vulkan, and a
page runs it as WebAssembly and draws with WebGPU: the same rules, scene, shaders, physics and
sound. [JacGame Studio](../toolchain/code.md#jacgame-studio) shows a running game, edits its scene and replays
it.

```sh
exojac create isles --game    # a small island to change into your game
cd isles
exojac dev isles              # play it in a WebGPU browser
exojac dev isles_desktop      # play the same program in a desktop window
```

To look at it outside the desktop app, as a script or an agent does, open its address with
[`exojac browse open <url> --webgpu`](../toolchain/browse.md#the-browser), which needs no graphics card.

In the desktop app, choose **New project**, and **A 3D game** in **Start from**. For a game seen from the side and painted in layers, start with
`exojac create hollow --game-2d` or **A 2D game**, and read [2D games](painting.md) after this page.

It is a small game that shows most of the engine: a hero that runs, leaps and strikes, on an island with terraces, an arch and a cave, with things to gather, creatures, an ability that opens the way to the last shard, and a bench that saves. It is small enough to read whole:

| File | Holds |
|---|---|
| `world.scene` | What is where: the land, the sea, the hero, each shard and creature, the woods |
| `assets/` | What it looks like: [sculpted](sculpting.md) models, the hero's [moves](characters.md#animation), effects, a font |
| `parts.jac` | What an entity can be in this game, beside [the engine's own components](#what-an-entity-can-be) |
| `rules.jac` | The game |
| `main.jac` | The level, and the game that runs it |
| `page.jac` | Plays it in a page |
| `trial.jac`, `trial.test.jac` | Tests that play it |

| Next | Page |
|---|---|
| Models, characters and land from text | [Sculpting models](sculpting.md) |
| A large world: ground, water, forests, areas, light | [An open world](worlds.md) |
| Heroes, cameras, abilities, fights, bosses, animation | [Characters](characters.md) |
| Working on a running game | [JacGame Studio](../toolchain/code.md#jacgame-studio) |
| A game seen from the side, of sprites, puppets and painted layers | [2D games](painting.md) |
| Menus, health bars, titles, settings | [Menus and meters](screens.md) |
| Rules, conversations, behavior and tables without code | [Rules, talks and behavior](story.md) |
| A small screen of pixels | [A pixel canvas](canvas.md) |

## A level: `jacgame.level`

A `Level` is a scene file and the assets it is drawn with. It draws them and makes Studio's edits.

<!-- example: not checked: these lines are in the starter's `main.jac`, whose names they use -->
```jac
glob world: Level = Level(
    "world.scene", kinds=[schema[Shard](), schema[Gift](), schema[Bench]()]
);
```

| Field | Is |
|---|---|
| `file` | The [scene file](scene.md), from the project's root |
| `models` | Each mesh the program builds, by the name an entity's `Model` gives. A model file needs no line here |
| `kinds` | The schemas of the project's own components. [The engine's own](#what-an-entity-can-be) are always there |
| `checks` | Functions of the scene that say why an edit is refused, or nothing |
| `fog` | A `Fog` from `jacgame.deferred` |
| `looks` | [Looks](painting.md#a-look-of-your-own) of the game's own for painted layers |
| `quality` | How much work a picture is worth: `"low"`, `"medium"`, `"high"` unless said, or [`"ultra"`](rendering.md#choosing-a-quality) |
| `assets` | The [assets folder](#assets), `assets` unless said |
| `gravity` | How fast loose things fall, 24 metres a second each second unless said. A [`Runner`](characters.md#a-hero) has its own |

While `exojac dev` runs the game, in a window or in Studio, it follows its scene and its assets: a
saved `.scene`, `.clay`, `.moves`, picture or sound shows within a few seconds, with no restart. A land
is sculpted again under what stands on it. A file the game cannot read leaves what was there, and
Studio says what is wrong with it until it is mended. A file that changes while Studio has edits that are
not saved is taken, with those edits laid over it. A game starts without what its scene names and the assets do not have
yet, says so, and shows it once it is there; a test of the game refuses such a scene. Saved code is built, and the last version goes on running until it is.

The level stores each mesh once, however many entities draw it. What is added while the game runs
takes room kept for it: enough for the areas its scene names and that have not come yet, judged by
those that have. A level that outgrows it makes more in place, which holds a picture for a moment.
So the number of entities has no limit to set.

To let others play it, [publish](../toolchain/publish.md) it as a **Browser app**, or with
`exojac publish <app> --browser --game`. Its program and its files are all sent to the player, so it
needs no server. `exojac publish check <app>` says how long a player waits for the first picture and
what they download by then ([how fast it loads](../toolchain/publish.md#how-fast-a-browser-app-loads)).

To let others install it, publish its desktop app, `<name>_desktop`, or build an installer yourself:

```sh
exojac build isle_desktop                           # what this system installs, in dist/
exojac build isle_desktop --target windows-x86_64   # a setup program, from any system
```

The installer holds the program with its scene and its assets, so the game needs nothing else on
the player's system but a graphics driver. The starter's `jac.toml` says so in two places: the
desktop space's `files`, and `desktop = true` for the app. Give the app an `icon` and a `version`
there too ([Installing a desktop app](../apps/installing.md#what-names-the-app)).

### Assets

What a scene draws and plays is in the project's `assets` folder. An asset's name is its path there
without its ending: `props/crate` is `assets/props/crate.glb`. Each kind has names of its own, so a
model and its material may share one.

| Kind | Files |
|---|---|
| Models | `.clay`, which is [text](sculpting.md); `.glb`, `.gltf`. Studio turns `.fbx`, `.obj` and `.blend` into `.glb` ([importing](../toolchain/code.md#assets-and-importing)) |
| Images | `.draw`, which is [a drawing kept as its strokes](painting.md#drawn-by-hand); `.png`, `.jpg`, `.tga`, `.ktx2`, and `.r16` or `.raw` for heights |
| Skies | `.sky`, which is [a sky painted from text](worlds.md#the-sky); `.hdr`, `.exr` |
| Sounds | `.tune`, which is [music written as text](sound.md); `.wav`, `.ogg`, `.mp3`, `.flac` |
| Fonts | `.ttf`, `.otf` |
| Textures | `.grain`, which is [a texture written as text](sculpting.md#textures) |
| Sheets of frames | `.sheet`, which is [text](painting.md#a-sheet-of-frames); `.aseprite`, `.ase` |
| Puppets | `.puppet`, which is [text](painting.md#a-puppet). Studio turns what Spine exports into one, and a `.psd` into a scene |
| Clips for a model | `.clips`, which is [text beside it](characters.md#clips-of-its-own) |
| Menus and meters | `.screen`, which is [text](screens.md) |
| Rules, talks, behavior, tables | `.logic`, `.talk`, `.mind`, `.table`, which are [text](story.md) |
| Materials, effects, scenes, moves | `.material`, `.effect`, `.scene`, `.moves`, which are text |
| How a model or a sound is fitted | `.fitting`, `.mix`, which are text beside it |
| How loud groups of sounds are | `.mixer`, which is [text](sound.md#how-loud-each-kind-is) |

A KTX2 image is sent to the graphics card in the compressed form that card reads.

A page and an installed game find only the files their space ships, so `jac.toml` names the folder
for each, as the starter's does:

```toml
[spaces.web]
files = ["world.scene", "assets"]
exclude = ["*.blend", "*.blend[0-9]", "*.fbx", "*.obj", "*.mtl"]

[spaces.desktop]
files = ["world.scene", "assets"]
exclude = ["*.blend", "*.blend[0-9]", "*.fbx", "*.obj", "*.mtl"]

[apps.isle_desktop]
desktop = true
```

The game finds its scene and its assets by itself. A file your own code opens it finds with
[`shipped`](../apps/installing.md#the-files-it-is-delivered-with).

`exclude` leaves out what the models were made from, which a game does not read, so players aren't
sent it.

While Studio shows the game, a changed asset is read again within a second. A name that no file has is refused, with
the name.

A **material** is a file of the fields that are not at their usual values:

```toml
format = 1
base = "props/rust"
normal = "props/rust_bumps"
roughness = 0.6
metal = 0.5
```

| Field | Is |
|---|---|
| `color`, `alpha` | Linear red, green and blue, and how solid it is. The `base` image multiplies them |
| `roughness`, `metal`, `occlusion` | From 0 to 1. The `finish` image multiplies them by its green, blue and red |
| `light` | The light it gives off, which the `glow` image multiplies |
| `normal`, `relief` | An image of bumps, and how deep they are |
| `texture`, `wrap` | A [texture](sculpting.md#textures) in place of the images, for a model without UVs, and how many metres it covers |
| `cutoff` | Where alpha is below this there is a hole |
| `blended` | What is behind shows through, by its alpha |
| `twosided` | It is seen from behind too |
| `coat` | A clear lacquer over it, from 0 to 1: car paint, a glazed pot |
| `cloth` | The soft sheen of fibers at its edges, from 0 to 1: velvet, wool |
| `leaf` | How much light from behind shines through it, from 0 to 1: a leaf, a petal, paper |
| `skin` | How far light spreads under it, from 0 to 1: skin, wax, marble. Of these four a surface has the strongest |

An **effect** is a file of a stream of particles, `assets/fire.effect`. Its fields are those of
[`Particles`](#what-an-entity-can-be). Three of them are curves over a particle's life, each up to 11
values evenly spaced from its start to its end: `sizes` and `alphas` multiply `size` and `alpha`, and
`shades` multiplies `color`.

```toml
format = 1
rate = 110.0
life = 0.9
speed = 1.4
size = 0.18
sizes = [0.5, 1.0, 0.2]
color = [1.0, 0.45, 0.1]
glow = 6.0
```

**A model or a sound made elsewhere is fitted without changing its file.** What the game wants of
`hero.glb` is in `hero.fitting`, and of `bell.ogg` in `bell.mix`. The original can then be saved again
from its own tool, and the fit stays.

| File | Field | Is |
|---|---|---|
| `.fitting` | `scale` | How many times the size it was made at |
| | `turn`, `shift` | Yaw, pitch and roll in degrees, and how far its middle moves after that |
| | `materials` | A material for each of its parts, in their order. An empty name keeps the part's own |
| | `solid` | What is bumped into: `mesh`, `hull`, `box`, `ball` or `none` |
| `.mix` | `gain`, `pitch` | How many times as loud, and as fast |
| | `start`, `stop` | The seconds it begins and ends at, and where a loop goes back. `stop` at 0 is its own end |
| | `fade` | Seconds it fades in and out, and over which a loop's ends meet |

[Studio](../toolchain/code.md#one-asset-by-itself) shows each kind of asset by itself and edits all of these.

### What an entity can be

These components are in every scene. The fields of each are in Studio, with what they mean.

| Component | Makes its entity |
|---|---|
| `Model` | A model drawn there, with its own materials, or `material` over all of it, or a `color` over what it has. With `sway`, [the wind](worlds.md#what-grows) bends it |
| `Light` | A light. With `cone` above 0 it is a spotlight down its own Y axis |
| `Decal` | A material painted down its Y axis, onto everything in a box of its size |
| `Particles` | A stream of particles up its Y axis, of its own values or of an `effect` of the assets |
| `Speaker` | A sound that goes on there, and fades beyond its `radius`. The sixteen loudest are heard |
| `Sky` | [The sky around the scene](worlds.md#the-sky), a `.sky` file or a panorama, which lights it too. Its yaw turns it, and `strength` is how bright it is. `sun` above 0 lights the game from where the image's sun is, in place of the rules' `sun()` |
| `Weather` | [Clouds that drift, shade the ground and catch the sunset, and mist](worlds.md#the-weather) |
| `Body` | [Solid](worlds.md#the-ground): stood on, bumped into or pushed about |
| `Stand` | [On the ground](worlds.md#the-ground) under where it was placed |
| `Water` | [A sea, a lake](worlds.md#water) |
| `Scatter` | [A model many times over some ground](worlds.md#what-grows): grass, stones, trees |
| `Terrain` | [Ground from a height image](worlds.md#ground-from-a-height-image) |
| `Instance` | [Another scene, placed here](worlds.md#a-large-world) |
| `Animator` | [A character that plays its clips](characters.md#animation) |
| `Mind` | [A creature that behaves](story.md#how-a-creature-behaves) as a file says |
| `Sequence` | [A path it follows](characters.md#paths) |
| `Lens` | [A camera](characters.md#films), which sees `fov` degrees from top to bottom |
| `Shots` | [A film](characters.md#films) cut from cameras |
| `Sprite`, `Puppet`, `Bank`, `Tiles`, `Pool`, `Ribbon`, `Ambience` | [A painted layer of a 2D game](painting.md#what-an-entity-can-be), or the light on them |

## A game: `jacgame.game`

A `Game` opens the window or the page's canvas, runs the rules at a fixed rate, records the input,
draws, plays sound and answers Studio. What is left to write is a `Rules`.

<!-- example: not checked: the starter's `rules.jac` declares this with its imports -->
```jac
obj Wander(Rules) {
    override def begin(stage: Stage);
    override def tick(stage: Stage, pad: Pad);
    override def eye -> Perspective;
    override def goal -> str;
    override def hud(panel: Panel);
}
```

| A rule | Is called |
|---|---|
| `begin(stage)` | At the start, on a restart, on a rewind and after each edit of the scene. It sets everything play changes |
| `tick(stage, pad)` | Once for each step, 60 times a second unless the `Game` has another `hz` |
| `arrive(stage, actors)`, `leave(stage, ids)` | When an [area](worlds.md#a-large-world) has loaded, and when it has gone |
| `eye()` | After each step, for the camera. The picture is drawn between the last two |
| `sun()` | For each picture: the light, a `jacgame.camera.Sun`. A bright afternoon unless you say, from behind a camera that looks along +z, so that what faces the player is lit |
| `look()` | For each picture: [how the camera takes it](#the-look-of-the-picture), a `jacgame.deferred.Look`. Exposure, color, blur |
| `air(scene)` | For each picture: [the clouds, the mist and the sky](worlds.md#the-weather), a `jacgame.deferred.Air`. `scene` is what the scene's `Weather` gives, and is the air unless you say |
| `treads()` | For each picture: up to four places where something stands in the grass, each `(x, y, z, radius)`. What sways there bends away from it. The hero first |
| `mood(scene)` | For each picture of [painted layers](painting.md#light-and-haze): the light and haze on them, a `jacgame.paints.Mood`. `scene` is what the scene's `Ambience` gives |
| `chose(stage, name, row)` | When a button of [a screen](screens.md#what-is-pressed) is pressed or a slider moves, and when a [rule](story.md#rules-without-code), a talk or a creature says a word to the game |
| `goal()` | For what the player is to do now, which Studio shows |
| `hud(panel)` | For each picture. A `jacgame.hud.Panel` lies over it, `width` by `height` points of the window: `text(said, x, y, size, color, align)` writes on it in lines `size` points tall, `measure(said, size)` is the width and height that takes, `box(x, y, width, height, color, round)` fills a part, with corners of the radius `round`, `picture(name, x, y, width, height, tint, turn)` shows an image of the assets, and `canvas` takes any other shape. What is drawn later lies over what was drawn before. The game's look, its bloom and its shock waves leave all of it as it is |

**A rewind plays the recording again from `begin`,** so `begin` and `tick` must depend on nothing
but the level and the input: no clock, no unseeded random number, nothing read from the page.

`stage` is the level as the game has it.

| Of `stage` | Is |
|---|---|
| `actors` | Each entity by its ID: `at`, `turn` and `size` in the world, `mesh`, and `parts`, its components |
| `having(name)` | The entities with that component |
| `place(id, at, turn, size)` | Puts one there. `turn` is yaw, pitch and roll in degrees |
| `hide(id)`, `show(id)` | Takes one out of the picture, or puts it back: a model, a light, a sound, sparks. What is hidden is not solid |
| `paint(id, coat)` | Covers its colours with a `jacgame.objects.Coat`, or with `None` uncovers them |
| `light(id, lamp)` | Shines a `jacgame.objects.Lamp`, in place of the entity's own if it has one. `None` puts it out |
| `stamp(id, stamp)` | Marks what lies in a `jacgame.objects.Stamp`. `None` lifts it |
| `emit(id, emitter, at, turn)` | Streams particles from a `jacgame.particles.Emitter`, in place of the entity's own if it has them. `None` ends it |
| `puff(emitter, at, turn)` | Fires an emitter's `burst` once. Nothing in a replay |
| `create(id, mesh, at, turn, size)`, `destroy(id)` | Draws one more thing that no entity stands for, and takes it away |
| `perform(id)` | The [performer](characters.md#animation) of an entity with an `Animator` |
| `play(id, at)`, `stop(id)` | Starts an entity's [`Sequence`](characters.md#paths) or [`Shots`](characters.md#films) from that second, or leaves what it moves where it is |
| `playing(id)` | Whether that goes on |
| `view(id)` | The `Perspective` of a camera that stands where the entity does and looks along its z, with the `fov` of its `Lens`. Of an entity with `Shots`, that of the shot it has reached |
| `effect(name)` | The `Emitter` of an effect of the assets, for `emit` and `puff` |
| `ground(id)` | The [`Terrain`](worlds.md#ground-from-a-height-image) of the entity |
| `runner(id, radius, height)` | Makes it a [character](characters.md#a-hero) that runs and jumps |
| `near(at, reach, part)` | The entities within `reach` of a point, those with that component if one is named. Hidden ones are not |
| `below(at, depth)` | Where the ground is under a point, or `None` |
| `wet(at)` | How far under [water](worlds.md#water) a point is, 0 above it |
| `within(id)` | What is in the space of an entity with a `Body` |
| `body(id)`, `who(body)` | The number of an entity's body, and the entity of a body |
| `world()` | The [physics](simulation.md#simulating-rigid-bodies) of everything solid, for rays, pushes and joints |
| `saved`, `keep(values)` | [What the last visit kept](characters.md#a-place-to-rest-and-saving), and keeping it |
| `post_score(board, value)` | [Puts a score on a leaderboard](characters.md#leaderboards) of the game's page on exojac.app |
| `values`, `open(name)`, `shut(name)`, `stopped()`, `chose(name)` | [What screens show](screens.md), and which are open |
| `table(name)`, `talk(name)`, `talking()`, `mind(id)`, `hurt(id, amount, from)` | [Tables, talks and creatures](story.md) of the assets |
| `solid(besides)` | The triangles of everything that stands in the scene, but the ids in `besides`. [Finding a way](characters.md#finding-a-way) is made of them |
| `sound(name, at, volume, radius, pitch, room)` | Plays a sound of the assets once, at a place or, without `at`, at the listener. Silent in a replay |
| `music(name, volume, fade)` | [The score](sound.md#a-score): goes on until another is asked for, and fades into it |
| `halt`, `dye`, `ripple`, `rumble`, `muffle`, `happened`, `struck`, `picture` | [What makes a blow land](painting.md#making-it-hit). `halt`, `rumble` and `muffle` serve a 3D game as well |
| `tone(pitch, to, seconds, wave, volume, after)` | Plays a note, sliding to `to`. Silent in a replay |

`pad` is one step's input. `move_x` and `move_y` go from -1 to 1, from a stick or from the keys bound
to `left`, `right`, `ahead` and `back`. `look_x` and `look_y` are how far the mouse was dragged, or moved with `grab=True` of the `Game`, which holds the pointer from the first click until **Escape**.
`held`, `pressed` and `released` take the name of any other key.

<!-- example: not checked: these lines are in the starter's `main.jac`, whose names they use -->
```jac
with entry:__main__ {
    Game(
        Wander(),
        world,
        {"KeyW": "ahead", "KeyS": "back", "KeyA": "left", "KeyD": "right", "Space": "jump"},
        "Little Isle",
    ).run();
}
```

The keys are the codes a browser gives them (`KeyW`, `ShiftLeft`, `ArrowUp`), on a desktop too. A game controller works with no
code: its left stick moves, its right stick looks, and `buttons={0: "jump", 9: "pause"}` of the
`Game` names what its buttons do.

The picture has as many pixels as the window, or the element of the page that holds it, and follows
its size once it has stood still for 0.15 seconds. Until then the last picture is fitted into it. On a
display with several pixels to a point, `density=2.0` of the `Game` is the most it draws to one across
and down: `density=1.0` draws a quarter of the pixels, for a graphics card that is slow for its
display. `width=1280` and `height=720` are the points the window opens with.

A key bound to `pause` pauses, one bound to `restart` begins again, and one bound to `fullscreen`
fills the screen or leaves it. Positions are metres with y
up. Yaw 0 looks along +z and grows toward +x.

### In a page: `jacgame.player`

The page's own code is one call. `web` is the WebAssembly space of the game's program:

<!-- example: not checked: these lines are the starter's `page.jac`, in a browser space -->
```jac
import from jacgame.player { play }

with entry {
    await play(window, "web", document.getElementById("root"));
}
```

| Of `play` | Is |
|---|---|
| `window`, the space, the element | What plays, and what its canvas is put in |
| `args` | The program's arguments. `asked(window, ["race"])` takes them from the address: `?race=5` gives `["--race", "5"]` |
| `stick` | `True` makes a touch on the left half of the picture the controller's left stick, and a tap on the right half its first button |

`archwire.jac` gives the program two spaces, one for each target, and an app for each:

<!-- example: not checked: these lines are the starter's `archwire.jac` -->
```jac
graph spaces {
    space desktop: native { entry main; }
    space web: wasm { entry main; }
    space page: browser { entry page; }
    app isles { serve page, web; }
    app isles_desktop { run desktop; }
}
```

The canvas has the keys while it is focused, as it is when the game starts, so a field elsewhere in
the page can be typed in. A page inside another takes the keys only if it already has them, so a game
that starts again beside what somebody is typing leaves them there. When the game ends, a click plays it again from the beginning. A page that
does more than play hosts the player itself: `player = Player(window, element, titled=shown)`,
`await player.play("web")` and `player.stop()`, where `titled` is told each title the game gives its
window. `play` raises if the program stopped with an exception.

The program reads the files its project ships by their paths, as it does on a desktop, and finds
[a game server](simulation.md#hosting-a-native-race) by its address.

### What a rule gives back or paints with

Angles here are radians. `place` and the scene file take degrees. Colours go from 0 to 1.

| Made with | Its fields, with what they are unless said |
|---|---|
| `camera.Perspective` | `x`, `y`, `z`, `yaw=0.0`, `pitch=0.0`, `fov=1.0`, `near=0.1`, `far=1500.0`. A positive pitch looks up |
| `camera.Sun` | `azimuth`, `elevation`, `power=6.0`, `sky=1.0`, `fill=1.0`, `red`, `green`, `blue`, `haze=0.007`, `aerosol_depth=0.035`, `reach=400.0`, `softness=0.012`. Shadows reach `reach` metres from the camera and soften by `softness`, the sun's width in radians |
| `objects.Coat` | `red`, `green`, `blue`, `roughness=0.65`, `metal=0.0`, `emission=0.0`, `amount=1.0`. `amount` is how much of the mesh's own colours it covers, up to 1.0 |
| `deferred.Material` | `red`, `green`, `blue`, `roughness=0.65`, `metal=0.0`, `emission=0.0` |
| `objects.Lamp` | `x`, `y`, `z`, `reach`, `red`, `green`, `blue`, `radius=0.1`, `shadow=False`, `aim=(0.0, -1.0, 0.0)`, `inner=0.0`, `outer=0.0`. A spotlight has an `outer` angle above 0 |
| `particles.Emitter` | `rate=20.0`, `burst=0`, `life=1.0`, `speed=1.0`, `vary=0.25`, `spread=0.3`, `radius=0.0`, `pull=(0.0, 0.0, 0.0)`, `drag=0.0`, `size=0.1`, `sizes=[1.0]`, `color`, `shades=[]`, `alpha=1.0`, `alphas`, which fades it out, `glow=0.0`, `stretch=0.0`, `spin=0.0`, `bounce=-1.0`, `softness=0.2`, `surface=None`, `columns=1`, `lines=1` |
| `objects.Stamp` | `surface`, `matrix`, `opacity=1.0`. The matrix places a box from -1 to 1 that is painted down its Y axis |
| `deferred.Fog` | `distance`, `density`, `base_y=0.0`, `scale_height=10.0`, `albedo=0.9`, `anisotropy=0.55` |
| `deferred.Look` | `exposure=1.0`, `adapt=0.0`, `bloom=0.06`, `sharpen=0.35`, `contrast=1.0`, `saturation=1.0`, `warmth=0.0`, `tint=0.0`, `vignette=0.0`, `grain=0.0`, `focus=10.0`, `aperture=0.0`, `shutter=0.0` |
| `deferred.Air` | `clouds=0.0`, `thick=1.0`, `base=900.0`, `height=1100.0`, `breadth=5200.0`, `wind=(9.0, 4.0)`, `mist=0.0`, `level=0.0`, `settles=10.0`, `tint=(1.0, 1.0, 1.0)`, `stars=0.0`. `level` is the height the mist lies at |

### The look of the picture

`look()` is asked for every picture, so it can follow the play: a cave that darkens the edges, a film
that keeps a face sharp and the hills behind it soft, a dash that smears.

<!-- example: not checked: a method of a game's `Rules`, whose fields it uses -->
```jac
override def look -> Look {
    if self.talking {
        return Look(focus=self.away, aperture=0.06, vignette=0.25, warmth=0.1);
    }
    return Look(adapt=0.5, shutter=0.5);
}
```

[Each field](rendering.md#the-look-of-the-picture) says what it does. `aperture` and `shutter` cost
nothing at 0.

A level draws at `quality="high"`. A settings screen sets `game.level.quality` to `"low"`, `"medium"`,
`"high"` or `"ultra"`, and the next picture has it. With `game.level.eases = True` it goes down by itself
while the pictures of two seconds take longer than a step of the game, and stays where they no longer do. [What each one changes](rendering.md#choosing-a-quality)
is a table.

### Text

Until a game names a font, `text` draws with a small pixel font of letters, digits and basic
punctuation. `Game(..., font="fonts/Geist")` draws with `assets/fonts/Geist.ttf` or `.otf`, sharp at
every size. Use `jacgame.font.Typeface(data)` for the same letters on a canvas of your own.

- The pixel font raises `ValueError` for a letter it lacks. A font file draws its own empty box there.
  `Typeface.lacks(text)` is the letters of a text it has none of, and Studio says when a game writes one.
- One picture holds at most 512 different letters.
- Letters are drawn left to right with the font's kerning. Scripts whose letters join or change
  shape with their neighbours, such as Arabic and Devanagari, are not laid out.

## A game played by a test: `jacgame.trial`

A `Trial` plays the real level by the real rules with no screen, so a test can win a level, lose
it, and find a jump that cannot be made. A minute of play takes a moment. The starter's `trial.jac`
makes one:

<!-- example: not checked: these lines are in the starter's `trial.jac` -->
```jac
impl played -> tuple[Wander, Trial] {
    rules = Wander();
    return (rules, Trial(rules, world, KEYS));
}
```

Its tests are in `trial.test.jac`, and `exojac test` runs them:

<!-- example: not checked: these lines are in the starter's `trial.test.jac` -->
```jac
test "the wings are kept, and lift the hero to the last shard" {
    (game, trial) = played();
    hero = game.hero;
    assert hero is not None;
    hero.place(trial.stage.actors["wings"].at);
    trial.play(5);
    assert game.skills == {"wings"};
    trial.play(24, ["jump"]);
    trial.play(1);
    trial.play(30, ["jump"]);
    trial.restart();
    assert game.skills == {"wings"} and "shard-8" in game.found;
}
```

| Of a `Trial` | Is |
|---|---|
| `play(ticks, held, move, look)` | Plays that many steps with the named keys held. `move` and `look` are the pad's |
| `until(done, ticks, held, move, look)` | Plays until `done()` is true, for at most `ticks` steps. Answers whether it came |
| `restart()` | Begins again from the scene as it is now, with what the game kept |
| `map(path, across, around)` | [A map](worlds.md#see-it-from-above) of the level as it stands, as a PNG |
| `reach(hero, leaps, dash, climbs, springs)` | [Where a hero can get to](worlds.md#can-it-be-reached) with those leaps, and the way there |
| `stage`, `pad`, `tick` | The level as the rules have it, the input, and the steps played |

To test one part of a level, put the player there by setting the rules' own fields, and play on.

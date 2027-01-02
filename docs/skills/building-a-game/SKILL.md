---
name: building-a-game
description: Use for any game, simulation, 3D world or level editor, in 2D or 3D, for the browser or the desktop: JacGame is exojac's game engine, started with exojac create --game, played and edited in JacGame Studio. Never add three.js, Babylon, raw WebGL or another engine.
---
# Building a game

## When to use this

Use it for every game, and for anything that shows a 3D world. **JacGame is the engine.** It comes with exojac, so nothing is installed. A game is one program, which a desktop runs as native code and a page as WebAssembly, and it is what JacGame Studio can show, edit, pause and replay.

**Never bring another engine or draw 3D yourself:** no three.js, Babylon, PlayCanvas, Phaser, raw WebGL, no shader loop of your own on a canvas. In exojac's editor the `app` tool does not start a project that has just taken one in. If something seems missing from JacGame, look in the pages below, then say what is missing.

For a page of forms and lists use `pages-and-components`. For a server use `building-an-app`.

## Before you start

Read the first two whole. Read the others when you come to them. Each is short.

```sh
exojac docs games/index        # the project, the level, components, the stage, input, the display, tests
exojac docs games/sculpting    # .clay: models, characters with clips, and land with caves, from text
exojac docs games/worlds       # an open world: ground, water, forests, areas, light, what it costs
exojac docs games/sound        # .tune: music for each place, surf and wind, jingles, from text
exojac docs games/characters   # hero, camera, abilities, striking, creatures, bosses, saving, animation
exojac docs games/painting     # a 2D game: layers, sprites, puppets, drawings, ground, water, hits
exojac docs games/screens      # .screen: menus, hearts, a title, settings, a shop
exojac docs games/story        # .logic, .talk, .mind, .table: rules, talks, creatures and items as assets
```

The engine's source is not needed. If a page does not say how something is done, that is a fault of the page: say so in your last message.

## Steps

### 1. Start from the game that works

```sh
exojac create isles --game
```

That makes a small island to explore in `isles/`. For a game seen from the side, `--game-2d` makes [a painted one](#a-2d-game). In a project that was just made and still holds only its first `main.jac`, run `exojac create --game` with no name. Read its files before you change anything: `rules.jac` and its annex, `world.scene`, and one or two `.clay` files of `assets/`. They show how each thing below is done.

**Source files hold no comments and no docstrings**, except the one a module's `.jac` file may open with. Bodies go in the `impl/` annex. `exojac check` refuses anything else. `exojac fmt --fix .` lays the files out.

Keep the shape: what is where in the scene file, what it looks like in `assets/`, what an entity can be in `parts.jac`, and the game in the rules. When the rules pass 300 lines, give each part of the game an `obj` in a module of its own (`foes.jac`, `boss.jac`) that `rules` calls.

### 2. Run it where the person sees it

In exojac code, start it with the tool `app` (`do=start`). Studio opens on it. `look` at it, and check with `observe` that `studio.connected` is true and `studio.notice` is empty. Do this before you change anything, so that you know a later failure is yours.

With no exojac code open, run `exojac dev` and open the address it prints with `exojac browse open <url> --webgpu`. `exojac browse screenshot` then shows the game.

**The person watches the game being built, so build it in the project they have open.** A saved `.clay`, `.scene`, `.moves` or any other asset shows in the running game a second later, with no build and no restart. Saved code is built while the last version goes on running. A file with a mistake in it leaves what was there and says what is wrong. So nothing is spared by working in a copy: **never draft a land, a model or the rules in another folder**, where the person sees nothing for as long as it takes. Work in small steps that each show something, and leave the build passing after each:

1. **Change the ground under the hero first, within your first few minutes:** a new land with its colors, sky and sea, saved over the starter's. Then the hero on it, then what it finds there. Each new thing with its place in the scene, saved together, models before the scene that names them.
2. Say in a sentence what comes next before you do it. It is the caption the person reads.
3. `look` after each piece, and fix what looks wrong before you add more.

### 3. Make the world

- **Sculpt models as `.clay` files.** They are text, smooth, and show as soon as they are saved. Never build models from boxes and cones in code. A `.glb` the person has goes in `assets/` as it is.
- **The ground is a `land` in a `.clay` file:** hills, terraces, a shore, and caves and arches cut out of it or added. Paint it with `top` and `color`. Set the height of its `steps` by what the hero can jump.
- **Give the ground a `Body`, and whatever stands on it a `Stand`.** Place things well above the ground at the x and z you want. Never guess a height, and never compute one.
- **Look at the map** before you place things and after you change the land: `exojac run <game>_desktop -- --map map.png` draws the ground, the water, a grid in metres and every id. Read the picture.
- **Water is the component `Water`**, grass and trees are `Scatter` with a `sway` for the wind, light in the dark is `Light` and `glow`, sparks and smoke are `.effect` files, the surf and a waterfall's roar are `Speaker`s with a [`.tune`](../../games/sound.md). `exojac docs games/index#what-an-entity-can-be` lists them all. Use them before you write your own.
- **A large world is several kingdoms.** Each is a scene of its own in `assets/areas/`, placed by an `Instance` with a `reach` and a `far` model for the horizon, with its own land, three colors, light, creatures and landmark. Finish one before you start the next.
- What is placed more than once with the same parts is a scene too: a lamp post, a camp.
- **The person works on the same files while you do,** in Studio's editors: scenes, clips, clay, drawings, tunes, talks. Read a file again before you write it whole, change only the part you mean to, and look at `studio.yours` from `observe`. What the person has not saved is not in its file: `studio.scene.unsaved` names it and `studio.read` gives its text. Change such an asset with `studio.edit`, which works while they do too. When they take over, stop. When they hand back, read what they changed and go on from it: never put back what they changed.
- While the game runs, `studio.edit` places things at once, each edit with a `label` and a `why`. Finish with `studio.save`. `studio.asset` with `mesh:<name>` opens a model by itself, where the person sees it too: use it to judge what you sculpt.

### 4. Write the rules

- **Move the hero with `stage.runner`** and the camera with a `Follower`. Never write collision, gravity or a jump yourself. Tune `speed`, `jump` and `gravity` until running about is fun with nothing else there.
- **An ability is a word in a set** and one more thing `tick` allows. `exojac docs games/characters#abilities` has a second jump, a dash, a leap and a slide on walls.
- `begin(stage)` sets **everything** play changes. `tick(stage, pad)` advances one sixtieth of a second. Neither reads the clock, a random number without a seed, or the page. The same input then always gives the same game, which is what makes pause, scrub, replay and compare work in Studio.
- Keep what the player earned with `stage.keep`, and read `stage.saved` in `begin`.
- Give a character a `.moves` file, and tell it only what is so: `perform(id).values["speed"]`, a `cue` for a blow. Never write a blend yourself.
- Offer the player a quality: `game.level.quality` is `low`, `medium`, `high` or `ultra`, and changes in play.
- **Say as an asset what an asset can say.** A menu or a meter is a `.screen`, what a character says a `.talk`, how a common creature behaves a `.mind`, a gate with a key or a checkpoint a rule of a `.logic`, and items with prices a `.table`. The person can then change each of them by hand in Studio. Write code for what these cannot say, and join the two by `stage.values`, `tell` and `chose`.
- What a `.screen` cannot draw goes in `hud(panel)`, placed from the panel's edges. Name a font of the assets in `Game(..., font="fonts/name")`.
- With areas, `arrive(stage, actors)` and `leave(stage, ids)` add and drop what the rules keep for an entity.
- The world is metres, y up. Yaw 0 looks along +z, and yaw grows toward +x.

### 5. Prove that it can be won

Write tests in `trial.test.jac` and run `exojac test`. A `Trial` plays the real scene file by the real rules, with no screen, in a moment. **Never write a harness of your own.**

`trial.play(ticks, held, move)` holds keys (`["jump"]`) and a stick (`(right, ahead)`, turned by the camera). `trial.until(done, ticks, ...)` plays until something is true. Put the hero where the test begins with `hero.place(...)`. Write one test for each ability and the way it opens, one for each boss, one for losing, one that saves and comes back, and one that plays seeded random keys and checks that the hero is never under the ground. `print` shows in the report of a test that fails.

**Prove that everything can be reached.** `trial.reach(hero, leaps, dash, climbs, springs)` finds every place the hero can get to, in seconds. Test with it that each thing to find is reached with the abilities the hero has by then, and that what an ability opens is not reached without it (`exojac docs games/worlds#can-it-be-reached`). Putting the hero beside a moon proves nothing about the way to it.

### 6. Play it before you say it is done

With the tools of exojac code:

1. Use `observe` with `of=app` and `read=console`, then `read=errors`. Check both for errors.
2. Use `input` with `of=exojac`, `do=click`, `on=Play`. Once the game fills the view, use `input` with `of=app`, `do=hold`, `keys=w`, `ms=1500`, then `keys=w+Space`. Use `look` to verify movement and jumping.
3. Reach each new thing: find it, land on it, lose to it, win.
4. `observe`: `studio.notice` is empty and `studio.scene.problems` is too.
5. `exojac check` and `exojac test` pass.

**Look at the picture and judge it as a player would.** Is the hero in view and easy to see, does the camera show where to go, does each kingdom look like no other, is there always something in the distance worth walking to? Fix what is not good, then look again.

### 7. Publish it, when the person asks

Save a picture of the game as `cover.png` at the top of the project, and write the listing with `exojac draft <app> --title ... --about ... --tags ...`: it appears in the person's Publish form. They press the button. Read `exojac docs toolchain/publish` first.

A game for the browser starts in three seconds or it is left. `exojac publish check <app>` builds and opens it as publishing does, and prints what arrives before the first picture and how long that takes. Make the largest files it names smaller, or load them after the first picture ([How fast a browser app loads](../../toolchain/publish.md#how-fast-a-browser-app-loads)).

To give people an installer, `exojac build <name>_desktop` makes this system's in `dist/`, and `--target windows-x86_64` or `--target linux-x86_64` the others'. It carries what `[spaces.desktop] files` lists in `jac.toml`, so a new folder of files the game reads goes there and in `[spaces.web] files`. A file the game's own code opens is found with `shipped` of `jaclang.files`. Give the app an `icon` and a `version` ([Installing a desktop app](../../apps/installing.md)).

## Making it good

- **Moving comes first.** If crossing an empty field is fun, the rest will be.
- **Always something to see and something to find.** A landmark on each horizon, and a thing to gather every ten seconds of walking: beside the path, above it, behind it.
- **Show the locked way before the key.** A ledge just out of reach is a promise.
- **Answer every action** at once, with a sound, a squash, a puff, a flash.
- **A world without music is half a world.** Write a `.tune` for each kingdom, one for the boss and a jingle for what is found, put a `Speaker` with surf, wind or a stream where they belong, and call `stage.music` with the kingdom the hero is in. `exojac docs games/sound` has the notes, the instruments and chords for each mood.
- **The sky is half of every picture.** Write a `.sky` for each kingdom, with its colors and clouds, and call `stage.sky` as the hero crosses into one. `exojac docs games/worlds#the-sky` has the keys. For a natural sky leave `Sky` out and give an entity `Weather`: clouds with volume that shade the ground, and mist. Where kingdoms differ, let the rules' `air(scene)`, `sun()` and `look()` mix one mood into the next as the hero crosses.
- **Let things give light.** A lantern, a moon to find, a mushroom, a spell: `stage.light(id, Lamp(...))` for each. Thousands cost little, and a dark place is made of them.
- **Choose how the camera takes it.** The rules' `look()` sets exposure, color, vignette, a soft background for a talk or a film (`focus`, `aperture`) and motion blur (`shutter`), and may change at every picture. `exojac docs games/index#the-look-of-the-picture` has the fields. Give what is close a material that suits it: `coat` for paint and glaze, `cloth`, `leaf`, `skin`.
- **Teach by placing.** What is gathered marks the way; the first creature stands where there is room.
- **Cover what is seen from close by.** Give every shape of a `.clay` a `texture`, cliffs and boulders a `crag`, and a hero's hair or a sheep's wool `leaves` that `stand`. `exojac docs games/sculpting#textures` has the names.
- **Fill the ground.** A field is grass by the thousand patches, and over it flowers in drifts, ferns, bushes and stones, each a `Scatter`. Return the hero from the rules' `treads()` and the grass parts for them.
- **Give it weight.** Stretch the hero as it leaps and squash it as it lands (`stage.place` takes a size), lean it into a turn, stop everything for three steps when a blow lands, and widen the view a little in a dash.
- **Large shapes, few colors, soft edges.** A strong silhouette with three colors beats detail. Take greens, sands and skies from nature and keep the bright colors for what matters.
- **Original characters, names and places.** Make the kind of game that was asked for, never someone else's characters.

## A 2D game

A game seen from the side is painted in layers, with the same scene, rules, tests and Studio. **Read `exojac docs games/painting` whole first.**

1. Start with `exojac create hollow --game-2d`, or `exojac create --game-2d` in a project that holds only its first `main.jac`. Read its rules, its scene, one `.sheet` and one `.puppet`.
2. **Keep the plane of play at z = 0** and give depth to the rest: a far backdrop at 20 to 30 metres, two or three rows of shapes behind at 3 to 10, plants within half a metre of the hero, and dark blurred leaves at -1.5. One `Ambience` gives them light, haze and wind.
3. **Ground is a `Bank` with a `Body`,** drawn by its points. Use `Tiles` where the art is a set of tiles. A plank to leap up through has `oneway = true`.
4. **The hero is a `Puppet`** with a `.moves` file, or a `Sprite` with a sheet if its art is frame by frame. Move it with a `Runner` that has a `lane`, and look with a `Side`.
5. **Hits come from the art:** a box in the sheet or the puppet, `stage.struck` in the rules, and `halt`, `dye`, `puff` and `shake` in the same step.
6. Pictures that must exist and do not: ask the person for them, or draw them as text the engine reads, a `.draw` for a picture and a `.grain` for a texture. Where that is not enough, paint them with **a program of your own in Jac**, never in Python, that saves PNG with a clear background, at 100 to 200 pixels a metre. Keep it as a project of its own in `art/`, so that the game needs none of its packages. With NumPy or Pillow, its space is a `cpython` one (`using-python-packages`). `leaf_normal.png` beside `leaf.png` lets lamps shape it.
7. Look at it in Studio from the front, hide the depths one by one, and check that the hero is the clearest thing in the picture.

For a small screen of whole pixels, use `exojac docs games/canvas`.

## For the desktop

The same project runs on the desktop: `exojac dev <game>_desktop` opens it in a window of its own.

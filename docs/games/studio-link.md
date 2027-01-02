---
description: Joining a program with its own frame loop to JacGame Studio - the inspector, what it reports, the commands it answers and the wire contract.
keywords: Inspector, Studio wire, native viewport
---
# Joining a program to Studio

A [`Game`](index.md#a-game-jacgamegame) is joined by itself.

## Connecting a game

The app card runs ordinary apps too. A `jacgame.game.Game` is connected to Studio already. A game
with its own frame loop connects through `jacgame.studio.Inspector`, in a window and in a page
([Connecting a native viewport](rendering.md#connecting-a-native-viewport)). See `examples/perihelion/main.jac`
and its implementation for a complete connection.

1. Give `Inspector.poll` a callback that returns a serializable snapshot. Include `name`, `world`,
   `target`, `rules`, `mode`, `items`, `selection`, `layer`, `layers`, `commands`, `tick`, `fps`,
   `time`, `recorded`, `length`, `tracks`, `events` and `stats`, which `Inspector.stats()` gives.
   Even a fixed view needs a camera. For example, return `"camera": {"mode": "Canvas"}` and
   `"cameras": ["Canvas"]`. Include position and orientation in the camera for 3D play.
   Each item needs a unique nonempty string `id`, strings for `name`, `region`,
   `kind`, `behavior` and `file`, a numeric `position` array, a `materials` array of
   names and an integer `triangles` count. Set `selection` to an item id. Use
   `gpu.pipeline(task, file, behavior)` for a pass. Keep asset paths
   relative to the project. Expose only data intended for inspection.
2. Handle the advertised operations in the second callback. Validate the arguments in the game.
   Capture a JPEG or PNG and the input log only on request. For comparison, render from the
   supplied take and restore the live state.
3. Pass a third, `nudge`, in a game whose scene can be [dragged](#studio-wire-contract).

If the program stops with an exception, Studio shows **Game error**, stops sending scene commands
and includes the message in what you send the agent and in `studio.failure`.

### Studio wire contract

`jacgame.studio.Inspector` speaks this for a frame graph. For another host,
`jacgame.wire.Wire` carries the messages, from Studio's socket on a desktop and
from the page around a page's game, and `jacgame.studio.Viewport().read(wire.receive())`
decodes them. Keep one decoder per connection. What follows is what they say.

With `JAC_DEV_FRAMED=port:token`, a desktop game connects to
loopback, send the token and a newline, then announce a surface with a
newline-terminated JSON object such as
`{"does":"viewport","viewport":1,"window":1,"docked":false}`. The window
number is positive and unique within that connection. Studio addresses
the window with `heard: "viewport"` and a JSON string in `said`. Each
request line is at most 1 MiB, excluding the newline. Preserve a partial
line until the next read. The decoder ignores incompatible requests and
raises `ValueError` for oversized lines.

The inner request has `gameview: 1` and a string `op`. For native
`dock`, send the host, a Boolean `visible`, and `size` as integer pixel
coordinates and extents `[x,y,width,height]`. A separate window uses
`{"kind":"window","parent":0}`. Embedded `x11` and `win32` hosts use a
positive parent handle. Each extent is at most 65535 and must be
positive while visible. Placement works before inspection starts.

`rest` with a Boolean `value` stops a native game's drawing, time and lasting sounds, or starts
them again. It carries no `channel`, works before inspection starts, and has no reply. A resting
game still answers the other requests. The App card sends it while an agent tests in a browser of
its own.

`size` with a `value` of `[width, height]` in pixels tells a native game that waits for its turn how
large Studio will mirror it, so it loads at that size. It carries no `channel` and has no reply.

What concerns a game's page and not the game has `page` in the place of `op`, the `channel`, and
neither a `request` nor a reply. `Player` acts on it, and the game's own operations keep every name.

* `"page": "frame"` says a frame of the page around the game has begun. While they come, the game
  draws at each instead of at its own animation frames, which a browser holds back in another
  origin's frame nobody has clicked in.
* `"page": "yield"` says another build is about to take the game's place, so it stops looking for
  files that changed, and does not share the page's thread with the one that loads.
* `"page": "mute"` with a Boolean `value` keeps the game from being heard, or lets it be heard again.

When a game is built again, Studio loads the new one beneath the one that runs, muted, and puts it
in its place once it has answered and drawn some frames.

All other requests carry a nonempty string `channel` and a positive,
strictly increasing `request` within that channel. Start with `inspect`
to bind the channel. Use `read` to refresh state. Browsers exchange the
same objects directly with the parent window. Native games include
the reply under `gameview` in another surface announcement. Example
request and reply metadata follow. `have` is the `serial` of the last reply Studio took, or 0. A successful reply also includes
the scene in `state`. The inspector describes the device under
`state.stats.renderer`: `api`, `adapter`, `driver`, `software`, `bytes`
allocated, `upload` in bytes and `transfer` in milliseconds for the last
frame, `preparation`, the names of `reused` passes, and `passes` with each
one's `name` and `ms`, negative where the device gave no time. Its `software`
flag identifies a CPU renderer, which cannot demonstrate physical GPU coverage.
A game that draws without a frame graph omits `renderer`.

```json
{"gameview":1,"op":"inspect","channel":"session","request":1,"have":0}
{"gameview":1,"channel":"session","request":1,"serial":1}
```

Each reply advances `serial`. A browser game can publish a local change
with request zero. Counters and input samples must be integers that
JavaScript represents exactly. Studio ignores stale replies and replies
for requests it has yet to send.

A game with a scene file may answer with what changed in `state.scene` since the reply Studio
has, as `Inspector` does, so that an edit of a large scene costs what it changed:
`{"since": serial, "same": [...], "fresh": {...}, "rows": {...}}`. `same` names the fields that are
as they were and `fresh` holds the new values of others. `rows` has `entities` and `places`, each as
`{"gone": [ids], "put": [[id, row], ...]}`, where a row whose ID Studio has replaces it and
another goes after the row with that `id`, or first for `""`. `{"all": [...]}` replaces them all. A game that
no longer has that reply sends the whole scene. `state.items` may be `null` where the items are as
they were in that reply.

Optional records may be absent or JSON `null`. For example, a static mesh
can omit `rig` or send `"rig":null`.

For a scene item with material colors, `finishes` can describe each
color in the same order. A flat finish needs only a `type`, such as
`{"type":"Flat shaded"}`. For a physically based finish, send finite
`roughness` and `metalness` values together to show both in Assets.

* `capture` takes the width in pixels Studio has use for, or nothing for the whole
  frame. Return a JPEG or PNG data URL in
  `state.capture`; a wider one than asked is accepted, and costs its size. When supporting `recording`, return `state.inputs`
  with one integer per recorded tick. A cinematic without player
  input can omit this track. Studio checks live captures and imported
  takes before retaining them.
* `recording` loads the input array. `compare` renders a saved camera at
  `value.time` and `value.tick`, using `value.inputs` when present.
  A tick may equal the log length. Return the rendered tick, image,
  triangle count and target in `state.matched` as `tick`, `capture`,
  `triangles` and `target`. A reply for another tick cannot replace
  the comparison. The game still validates its own camera, input
  encoding and scene constraints.

* `edit`, `undo`, `redo`, `revision`, `drop`, `save` and `saved` edit the
  scene in `state.scene`, which `jacgame.editor.Editor` writes. Pass each
  to `Editor.command`, advertise `SCENE_COMMANDS` and return
  `Editor.state()`. `edit` takes `{"label": ..., "items": [...]}` with the
  operations `set`, `add`, `remove`, `copy`, `move`, `attach` and `detach`. A `set` with
  an `axis` from 0 to 2 gives one number of a field of three and leaves the others. Its
  optional `on` names the revision to start from, `join` merges a drag into one
  revision and `why` is the reason Studio shows with it. A refused edit changes nothing and gives its reason in
  `state.scene.refused`. With an assets folder, `new` makes a material or a terrain image, `pack` and
  `unpack` turn an entity into a scene file and back, and `sculpt` is one touch of a terrain brush.
  `reshape` works on a whole terrain: a `mode` of `rain`, `settle`, `smooth` or a paint, a `strength`, and for
  a paint the slopes and heights it goes on, `steep` and `high`. `redraw` changes an image, named in
  `entity` as `image:<name>`, by `crop`, `size` or `format`, and `weave` makes one, `name`, of a channel of
  others: `red`, `green` and `blue` are each `{"image": ..., "channel": ...}`. An asset of fields is edited as an entity,
  `material:<name>` with part `Material`, and so `effect:`, `fitting:` and `mix:`. Any other text asset is changed by
  `write`, with its `kind:name` in `entity` and `changes`, a list of steps, each with `at`, the path to what it changes:
  `{"op": "set", "at": ["clip", "run", "seconds"], "value": 0.6}`. A row is found by its name or its number, counted from 0, `add` puts
  one more in a list, `remove` takes one out, `unset` takes a key away and `move` puts a row at another number, `to`. The rest of the
  file stays as it was written. `new` with a `kind` and `value`, or the whole `text`, makes one. `strokes` changes strokes of a
  drawing and `frames` its frames, `pour` fills a part of it, and `bend` gives a puppet's part spots that bend. An operation on
  what a placed scene holds changes the scene, or with `only` that copy alone. `reset` gives a field of a copy back
  to its scene. An operation that makes no sense is refused like any other.
  `text` adds `told` to the state until the next command: the `asset` its value names, `scene` or a `kind:name`, with its
  `file` and its `text` as it stands, saved or not. `save` adds `files` to the state until the next command, one for each file that changed: its `path`,
  with its new `text` and the text it replaces in `was`, or for an image its `data` in base 64, and the
  SHA-256 digests `mark` and `was`. Studio writes them and answers with `saved` and the revision number.
  Give `Editor` a `Layout` so `places` says where each entity stands, as a
  row-major 3 × 4 matrix, and give it `shells`, the outline points of each mesh by
  name, from `jacgame.layout.shell`. Studio picks and outlines objects with them. Each line
  of `history` lists the entities its step `touched`.

* `nudge` shows a drag while it lasts. Its value is `{"entity": id, "field": "at" | "turn" |
  "size", "value": [x, y, z]}`. Draw the entity there, and what it carries with it, without
  editing the scene, and answer `{"moved": [{"id": ..., "matrix": ...}]}` in place of a
  state, with the matrices in the form of `places`. Studio sends one after another while the
  pointer moves and a single `edit` when it is let go. `jacgame.game.Game` answers it. A game that does not advertise `nudge` gets each move as an `edit` that
  joins the one before.

* `models` takes no argument. Return `state.models`, one record for each asset the game
  can show: its `name`, its `kind`, a `mark` that changes when it does, and a `picture` as a PNG or JPEG
  data URL. A model's has its `triangles` too. A component field of the form `mesh` that names
  one shows it. `jacgame.portrait` makes the records, and a `Level` gives them all while `exojac dev` runs it.
  `state.sketched` is false while some have no picture yet: Studio asks again.

* `cue` takes an `entity` with a `Sequence` or `Shots`, `at`, the second to show it at, `rate`, how fast it
  goes on from there, and `through`, whether to see a film through its cameras. Or it takes nothing,
  which lets it go. Return where that is in `state.scene.cue`.

* `bench` shows one asset by itself, by its `kind` and `name`, or with no value goes back to the
  world. The other fields say how, and those left out stay as they are: `look`, `body`, `clip`, `at`,
  `playing`, `pace`, `values`, `channel` and the rest of `jacgame.bench.View`. `again` starts it from its
  beginning, and with `steps` it goes on that many frames of 1/60 second and holds, so two versions of it can be
  pictured at the same moment. `state.scene.bench` says what is shown and `state.scene.subject` what it is made of.

* `chart` colors terrains by `height`, `slope` or `paint`, or with an empty string draws them as they are.

* `mirror` takes the pixels Studio shows a native game at, `[width, height]`. The game draws at that size
  and sends its next new frame by itself, as `mirror` with a JPEG data URL and the `sight` it was drawn with.
  With no value it draws at its window's size again.

* `hud` takes whether the game's own text and panels are to show. Studio hides them
  while its own controls are up, and shows them while the person is in the game and when it closes.

* `view` takes the camera. Its value is `{"eye": ..., "glide": seconds}`, where `eye`
  has `x`, `y`, `z`, `yaw`, `pitch` and `fov`. Without `eye` the game gets its camera
  back. It gets no reply. Report the camera each frame was drawn with in `state.sight`: the
  same fields with `near` and `aspect`. `jacgame.camera.Viewfinder` does both.
  `Inspector.finder` holds one and handles `view`. Studio offers **Direct** only to a game that reports `sight` and has a
  scene.

### What an agent sees of a game

An agent can use the viewer's `observe` operation to read the available
controls and what the game says of itself: `studio.game` has its mode, goal, commands and
frame times, and `studio.scene` its entities, component fields, models and last steps. With Follow enabled, `studio.screen` opens a
section of the drawer, `studio.inspect` selects or frames an object, changes camera or
runs a scenario, and `studio.seek` positions the simulation or sequence. In a game with a
scene, `studio.look` flies to an entity, `studio.asset` opens an asset by itself, `studio.edit` sends one undoable step of
operations on the IDs and fields in `studio.scene` with a `label` and a `why` the
person reads as it happens,
`studio.history` undoes, redoes or shows a revision, and `studio.save` writes the file.
`studio.scene.unsaved` names the assets that differ from their files, and `studio.read` gives the text of one as it
stands, in `studio.read` of the state. While the person works by hand, following is paused and the agent cannot move
their view, but `studio.read`, `studio.edit` and `studio.save` still work: a step lands beside what the person is doing.
`studio.take` keeps the current frame, then compares it with the edited scene at the same
tick, so the person sees both images side by side. The raw image and input log stay
out of the observation.

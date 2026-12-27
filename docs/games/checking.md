---
description: Checking what a jacgame game draws and what it costs - the same view on both targets, passes to look at, and packaging the engine apart.
keywords: capture, benchmark, frame budget
---
# Checking what a game draws

## A native game with a separate JacGame package

For a standalone native client, run `exojac build libjacgame` in the
`jacgame/` project. Copy the entire `dist/libjacgame-<platform>` directory
beside the game project as `installed`. Declare
`jacgame = { path = "../installed" }` under `[packages]` in the game's
`jac.toml`. Match the producer's compiler ABI and target. Import the
services you need, for example `import from jacgame.play { Clock, Tape }`.

Build the game with `--program --explain`. Verify its JacGame units say
`took package`, then run the executable without Studio and check a recorded
input sequence at a fixed tick. If the game also uses `jacgame.studio`, test
the same sequence through [Studio inspection](studio-link.md#studio-wire-contract).
Keep the [JacGame distribution](../toolchain/packages.md) intact when it moves.

## The passes, one by one

Look at the same view on both targets. `exojac browse open <url> --webgpu` and `exojac browse
screenshot` show the page's. Compare them at the same tick and with the camera's history reset, and
allow a step of rounding between two devices.

For a native GPU game, start with `examples/perihelion` and
[Connecting a native viewport](rendering.md#connecting-a-native-viewport).
Keep simulation buffers on the device across compute and draw passes. Inspect the
bindings and per-pass timings in Studio. Advertise only commands the game can
execute. Verify both standalone play and the desktop viewport, including pause,
resize, selection and stopping. Test shader output against known data before
measuring a release build on the target GPU.

For a scene of meshes, start with the game `exojac create --game` makes.
Build a mesh with linear colors and normals. Decode PNG or JPEG textures
with `jacgame.image.decode` and specify a decoded byte budget. Bind color
textures as sRGB and data textures with `srgb=False`. For a painted model
beside a streamed landscape, give the terrain `Mesh.charts` coverage on
the landscape alone. Check the model when a tile is evicted. Use `objects.light` for local
illumination. Inspect **Lamps** in World for the pass that adds them.
Use `shadow=True` for a light that needs shadows. Inspect the six
**Lamp shadow 1** passes and check their cost in Build. Verify light reach and color transfer with bloom disabled first.
Schedule deformation kernels in
`deferred` before the shadow and surface passes. Include each deformation’s
maximum displacement so culling covers the animated geometry. For a rigged
mesh, follow the [skeletal animation guide](simulation.md#skeletal-animation).
Expose the local pose with `jacgame.studio.joint_state`. Compare the inspector
with the rendered mesh after seeking between keys and returning to the
original frame. Check that parent indices, clip time and weights match.
Inspect the attachment formats in World. Check **Near shadows** against **Sun shadows**
as a caster crosses the inner map boundary. Test small camera moves with
a fixed light to catch shimmer. With `shadow_page` enabled, inspect
**Shadow page 1** and the other eight layers in Build. Move the camera
across a grid line under a fixed sun. Check for seams and measure the
additional passes with the actual animated scene.
For sunlit mist use `fog=Fog(distance=105.0, density=0.0038)` in
`deferred`. Check the air in a shadow, then hide the caster without
moving the camera. Compare distant silhouettes and nearby objects. Read
fog timings under **Build**. For a lamp check **Fog scattering** in World. With the sun off, place a blocker between
the lamp and mist, then hide it and compare the same camera. Decrease `Sun.haze` if the
combined extinction washes out distant landmarks.

For dense opaque scenes, try `occlusion=True` in `deferred`. Inspect
`gpu.drawn("Occluder depth")` and `gpu.drawn("Geometry")`, the clusters each draws, on
the same frame. Hide a blocker, move the camera past an edge and compare
each capture with culling disabled. Include all depth passes when deciding
if the saved shading work justifies the cost. For **Contact shadows**, check that a
small raised object darkens the floor opposite the sun, that turning
the sun moves the shadow and that hiding the object clears it. Use `Camera.bloom = 0.0` when testing
whether a material change stays within a particular surface. Restore the
lens settings for the final capture. To verify bounced light, pass
`probes=Probes()` to `deferred` and place an emissive panel beside a neutral floor.
Draw a few hundred frames so that the probes settle. Hide the panel and check that
the color cast disappears. To check **Screen reflections**, set
`reflection_length` to the desired reach in world units. Use a smooth
metallic plane, then a rougher one. Check that a hidden object leaves
the original sky reflection and that a visible reflected edge softens
with roughness. A source outside the viewport cannot contribute
to this screen-space pass. The probes see such a source: put a colored
wall in sunlight just beyond the camera frame, then hide the wall and
verify that the floor loses its tint. Close a room and verify that it goes dark. Check saved views from more than one camera position and capture the
same poses on each device with the built program's `--capture` option.
Use `jacgame.play.Clock` to advance simulation independently of rendering
and `Tape` to replay inputs. Verify the final state after rewinding through
a checkpoint. Render comparisons offscreen with `present=False`.
For [rigid bodies](simulation.md#simulating-rigid-bodies), use
`jacgame.dynamics.World` in the native game or simulation service. Advance
it once per fixed tick, drive rigid mesh transforms from body poses and
check a fast impact against thin geometry with continuous collision.
When rendering between ticks, use `Motion.blend` for the displayed pose.
Record the exact sample position with the camera and check that replaying
a take between ticks reproduces its pixels without moving the playhead.
For temporal rendering, give each camera its own `Temporal()` and advance
it once per submission. Reset the history on both the camera and the GPU
at a cut. Compare fixed sample counts at the same simulation tick. Move
a foreground object away and check the exposed background for trails.
For [cooked meshes](rendering.md#cooking-and-loading-meshes),
capture matching frames from generated and packed assets. Compare them on
each target. Inspect mesh sizes and swatches in Assets, and budget for the
largest decoded entry and any caller-held references. Partition opaque
parts before giving them levels of detail. Inspect the clusters of each level in
Assets. Leave order-sensitive triangles in their authored order.
For [multiple levels of detail](rendering.md#selecting-detail-on-the-gpu),
check the geometry and shadow at the exact transition and from both sides.
For adaptive static geometry, partition with a positive `max_error`
before cooking. Inspect **Adaptive geometry** in Assets. Compare patch
edges at different zoom levels and match the cooked and source views.
Verify that the combined buffer cost fits the device budget. For
[hierarchical detail](rendering.md#combining-distant-objects),
check both zoom and distance. Verify that parent geometry never overlaps
active child draws in the main view or the shadows.
For a [streamed landscape](rendering.md#streaming-a-landscape),
inspect the queue and both page counts in Build while crossing cells.
Check the proxy before a load, after eviction and when the pool fills.
Wait for residency before offline captures and compare them to the fully
loaded scene. Include staging memory in the device measurement.
For a [moving mesh](simulation.md#moving-a-mesh-along-a-route),
verify the route against the actual terrain, include hull clearance, and
check cinematic camera clearance throughout the shot.
For a [network race](simulation.md#hosting-a-native-race), run
a headless server and two clients on loopback. Compare authoritative
checkpoint ticks with both clients. Check the lobby, disconnect during a
run and use **Leave race** to replay confirmed input. Hide absent actors
in both the camera and shadow passes and check the cockpit at close range.
For a [skinned model](simulation.md#skeletal-animation), load the
glTF with `jacgame.assets.import_figure`. Inspect the parent
order, then check a pose between keys against the source animation.
Compare positions, normals and the previous pose on Vulkan and WebGPU.
For painted meshes, supply sidecar images by URI or embed them in the
GLB. Compare the **Base color maps** previews with the layer numbers
on the materials in **Assets**. Inspect UV seams, check a plain triangle alongside
two different layers and verify the cooked appearance on both targets.
For [sequences](simulation.md#scrubbing-a-native-sequence), use
`jacgame.animation.Track` with an independent clock. Check that a frame
exported offline matches its Studio take at the same tick.
For [spatial audio](simulation.md#playing-spatial-audio), update
the listener from the active camera. Reset the mixer on seek and keep
offscreen comparisons silent. Test placement with offline stereo samples.

---
description: Drawing a 3D scene with jacgame's frame graph - placed objects, culling, timings, following the window, a native viewport, cooked meshes, levels of detail and streamed landscapes.
keywords: frame graph, deferred, culling, occlusion, MeshPack, level of detail, streaming, shadows, probes, fog
---
# Drawing with your own frame graph

A [`Game`](index.md#a-game-jacgamegame) does all of this. This page is for a program with a frame loop of its own.

## Placing objects

`jacgame.objects.Objects` holds what the deferred renderer draws. A *shape*
is a mesh stored once. An *object* draws a shape at a place, and any number
of objects may draw the same one.

```jac
import from jacgame.mesh { Mesh, Material }
import from jacgame.objects { Objects, Coat, placement }

def quarry(count: int) -> Objects {
    rock = Mesh();
    rock.ball(0.0, 0.0, 0.0, 0.5, Material(0.4, 0.38, 0.35));
    objects = Objects();
    objects.shape("rock", rock);
    for k in range(count) {
        objects.add(
            f"rock {k}",
            "rock",
            placement((float(k), 0.5, 0.0), (15.0 * k, 0.0, 0.0), (1.0, 1.0, 1.0)),
        );
    }
    objects.paint("rock 0", Coat(0.8, 0.3, 0.1));
    return objects;
}
```

| Of an `Objects` | Does |
|---|---|
| `shape(name, mesh, travel=0.0)` | Stores a mesh. `travel` is how far a compute pass may move its vertices |
| `add(key, shape, matrix, coat)` | Draws a shape. The matrix is three rows of four |
| `put(key, mesh, matrix, coat)` | Both at once, for a mesh one object draws |
| `move(key, matrix)`, `jump(key, matrix)` | Move an object, and move it with no motion blur or trail |
| `paint(key, coat)`, `show(key, shown)`, `wear(key, shape)` | Tint it, hide it, or draw another shape in its place |
| `remove(key)`, `drop(name)` | Stop drawing an object, and free a shape no object draws |
| `reserve(vertices, clusters, objects, candidates)` | Keeps room for what comes later |

Call `deferred(gpu, objects)` once, and `gpu.place(objects)` before each
frame. Only the rows that changed are uploaded. When `objects.outgrown` is
set, call `gpu.restart()` and declare the passes again with `deferred`. The window and the
device stay, and so do the compiled shaders. A `Game` does all of this.

Each frame, **Placed clusters** moves the bounds of every object's clusters
to where the object is. A cluster is up to 64 triangles. Each view then
tests the clusters, lists the ones it sees and draws them with one indirect
draw. A cluster drawn by one object is a *candidate*, and a scene has at most
2,097,152 of them.

## Culling hidden geometry

Set `occlusion=True` in `deferred` to test clusters against a
hierarchical depth buffer. **Frustum visibility** selects candidates
by distance, view and mesh detail. **Occluder depth** draws those candidates
at the current pose, with the current jitter.
**Depth 2x** through **Depth 128x** repeatedly take the farthest depth in
each 2 × 2 region. Odd edges retain the final row and column. An empty
pixel contributes the far plane.

**Camera visibility** tests the projected bounding sphere against four
neighboring cells at each of three scales. A cluster is rejected if the
cells cover its entire projected extent and even the farthest sample
lies in front of the nearest point on the sphere, allowing for depth
precision. Near-plane crossings, oversized bounds and uncertain coverage
stay visible. Give moving geometry bounds that include its full travel.
Shadow casters use independent views.

This option reserves texture slots 67–74 and adds nine passes. Compare
the clusters the two draws cover and the combined GPU times for depth, culling
and **Geometry** with the option off and on. For an open landscape the
extra draw can cost more than the work it removes.

## Measuring a frame

Run `exojac dev observatory` in Perihelion and open the local URL in a
WebGPU browser, or `exojac dev perihelion` for its window. For Studio, run
**observatory** and inspect the passes in **Assets**. In the transport,
pause, step one frame and try **Polar**. Open **Build** to see the adapter,
draw passes, candidate triangles, buffers and frame time. One measurement
covers each compute dispatch or group of draws to a single render target.
GPU times need a device with timestamp queries. A page's browser rounds them.

**Device allocations** totals the memory the frame graph has taken for
geometry, uniforms, culling scratch, transfers and textures, with every mip
level, array layer, depth attachment and history image. Passes of the same
width and height share one depth attachment. Each pass clears it, and its
contents expire at the end of that pass. To sample depth later, write it to
a color attachment. The driver, the window's images and shader code are
outside the total.

If only the frame interval is high, check the display's refresh rate and,
in a page, the browser's scheduling. **Pipeline setup** measures the time to
prepare shader modules and pipelines when the graph is built. Two passes can
share a pipeline if they use the same shaders and render state, even with
different targets or uniform values.

A page draws with the adapter's own limits. A texture, storage buffer or
dispatch beyond one raises a `RuntimeError` that names the limit, as Vulkan's
does on a desktop.

## Following the window

A plan is drawn at the size it was made with, and the picture is fitted into the window. Call
`gpu.follow(dt)` once a frame, with the seconds since the last, to draw at the window's own size:

```jac
import from jacgame.render { FrameGraph }

def play(gpu: FrameGraph, dt: float, values: dict[str, float]) {
    gpu.follow(dt);
    gpu.frame(values);
}
```

It resizes the picture once the window has stood still for 0.15 seconds, and returns whether it did.
Buffers and pipelines are kept, so a simulation goes on where it was. `gpu.share` is how many pixels a
point has, at most the `density` given (2.0): lay an overlay out in `gpu.width / gpu.share` by
`gpu.height / gpu.share` points, which is what the rows of `Rectangles` are in.

`gpu.resize(width, height)` sets a size of your own the same way. Both are for a plan that draws to
its display alone. One with targets of its own, as `deferred` has, is made again: `gpu.wanted(dt)`
gives the size to make it at, or `None`, for `gpu.restart(width, height)` and the passes again. A
`Game` does all of this itself.

## Connecting a native viewport

On Linux and Windows the machine needs a Vulkan 1.1 driver with graphics and compute
support. On a Mac nothing is installed: the program holds
[MoltenVK](https://github.com/KhronosGroup/MoltenVK), which draws Vulkan with Metal, and
`MVK_CONFIG_LOG_LEVEL=3` in its environment says what that does. In a page the same program
draws with WebGPU.

`jacgame.studio.Inspector(width, height, title)` opens a window, or takes the page's canvas. Its
`gpu` field is the frame graph. Give `Inspector.poll` the elapsed seconds,
a callback returning a scene snapshot and a callback handling an operation
and its argument. Call it on the window thread, once per frame after
`gpu.poll()`. Leave the loop if either returns false. Close the inspector
and the graph when the loop ends.

While Studio is connected, `Inspector.stats()` reports the latest 120
frame intervals in milliseconds. Its `gpu` entry reports the latest 120
observed GPU durations. Each series includes `samples`, `history`,
`frameIds`, `p50`, `p95`, `p99` and `max`. Percentiles use nearest rank.
Pair each duration with its frame ID when combining snapshots. A gap
in the IDs means a frame is missing from the sample. Two consecutive
frames can have the same duration.

For native measurements outside Studio, `gpu.timed_frame()` returns the
most recently measured submission number and GPU milliseconds for
uploads and passes. Submission numbers start at one. The result stays
`(0, -1.0)` until a timestamp result is available. Reading it never waits
for the GPU. The result can lag the submitted frame and excludes window
presentation. Call `gpu.finish()` to wait for the last submission at the
end of a run.

The native window uses FIFO presentation by default. For a benchmark, pass
`vsync=False` to `FrameGraph` to request immediate presentation. This can
tear. If the surface lacks immediate mode, window creation reports the
missing capability. Offscreen rendering has no presentation queue.

Use `gpu.set_fullscreen(True)` for a standalone window and
`gpu.set_fullscreen(False)` to return to its previous position and size.
`gpu.lock_pointer(True)` captures the mouse for continuous aiming.
Release it with `gpu.lock_pointer(False)`. Both calls return whether the
request succeeded. A docked native window cannot switch to fullscreen.
A page grants either only while it handles a key or a click, so ask on a press.
Read `gpu.fullscreen()` and `gpu.pointer_locked()` for the current state.
The browser can release either when the player presses Escape.

For input, import `ActionMap` from `jacgame.play` and bind keys by the codes a
browser gives them, standard gamepad buttons and stick axes. For example,
`actions = ActionMap({"Space": "jump"}, {0: "jump"}, {0: ("left", "right")})`.
Call `gpu.controls(actions)` once after polling. Use `actions.pressed("jump")`
for a new press and `actions.axis("left", "right")` for signed travel.
A stick's travel beyond `dead_zone` (default 0.18) scales to full range.

`gpu.gamepad()` reads the first mapped controller in the focused window,
or returns `None`. Pass the joystick index to `gamepad(index)` or
`controls(actions, index)` to address a particular device. The snapshot
contains a bit mask of standard browser button indices, left and right
stick x/y pairs in `axes`, and `left_trigger` and `right_trigger` in [0, 1].

A Studio launch connects the game over the app's local window channel. The desktop
can embed the surface on X11 and Win32. A browser uses a separate native window
on the machine running the game, and Studio shows its picture while you direct it. Vulkan draws directly into the game surface.
The viewer asks for serializable state and sends commands through the channel.
Keep snapshots compact. Use `gpu.pipeline(task, file, behavior)` to expose a pass and its
reflected bindings. The inspector adds frame and pass statistics. The device
allocation count covers memory allocated by the graph, including transfer
buffers. Driver and swapchain allocations are outside that count.
**Build** counts draw passes in the frame graph, bound
storage buffers and candidate triangles across all passes. The triangle
count includes every detail level and shadow caster before GPU culling.
It does not measure the triangles that reach the rasterizer.

**Pipeline setup** sums the time spent generating shader code and
preparing pipelines. **Shader modules** counts distinct
programs. Compatible passes can reuse one pipeline across different
resolutions. Each pass keeps its own resources and GPU time. Read these
counts with `gpu.preparation()` after building the graph.

For a native take, submit the desired view with `gpu.frame(values, present=False)`
and return `Inspector.image()` as the snapshot's `capture` field. This reads
a PNG from the GPU without swapping the live display. Include the recorded
inputs only on request. For comparison, replay them in an independent game
state and render its camera at the requested tick.

See `examples/perihelion/README.md` for the native controls
and shader interface. For a lit mesh, supply positions, normals and
linear base colors with `Mesh.vertex`, then connect indices with `Mesh.triangle`.
Draw one mesh with `deferred(gpu, single(mesh))`, with `single` from `jacgame.objects`,
or [place many objects](#placing-objects). Pass `camera.parameters(gpu, sun)` to
`gpu.frame` each frame. A camera at zero yaw looks along positive Z, with
positive Y up. Angles are in radians. Geometry outside the sun's orthographic
volume receives direct light without shadows.

To paint a mesh, put same-sized sRGB `Image` objects in `mesh.images`.
Supply one `(u, v, layer)` triple per vertex in the flat `mesh.mapping`
list of `f32` values. UVs start at the top left and repeat. All three
corners of a triangle must select the same zero-based layer. Use -1 for
plain vertex colors. The renderer multiplies the linear base color by
the sampled RGB and treats the surface as opaque. Reflected sunlight
uses the same material. `mesh.extend` rebases layers and shares repeated
references to the same image. To layer a repeating detail texture over a
mesh, fill its flat `charts` list with one `(u, v, coverage)` triple per
vertex and pass the `jacgame.streaming.PageGrid` of a virtual texture at
slot 10 to `deferred` as `surface_pages=`. A coverage of zero leaves a
vertex plain, and so does a mesh with no charts. The detail map multiplies
the surface color according to coverage and texture alpha.

Use `texture = gpu.virtual_texture(10, grid, root_tile, srgb=False)` to
allocate the physical pages and their address table. The root tile covers
the entire surface. Each RGBA8 tile includes a one-texel gutter on every
side. To follow a camera, create a `jacgame.streaming.Clipmap` with the
texture, a function that returns a tile for `(level, x, y)`, a radius and
an upload budget. Call `clipmap.update(u, v)` each frame with the camera
position in texture coordinates. Use `settle=True` for a still image or
a seek to load every missing page before drawing.

The **Atmosphere** pass computes a daylight sky in linear HDR. The
lighting pass samples the same sky for distant haze and reflections.
A smooth nonmetal surface reflects more sky at grazing angles. This
Fresnel response depends on the view direction and the surface normal.
The sun direction determines which part of the sky is bright.
`Sun.aerosol_depth` controls the vertical optical depth of airborne
particles from 0 to 2. The default is 0.035. Increase it to spread
more light around the sun. `Sun.haze` mixes surfaces with sky color as
distance increases. The sky uses single scattering for a ground-level observer.
The light color and power remain art controls. For a metallic mirror
test, start with low roughness, zero bloom and no local fog.

For a sky from a photograph, read an HDR or EXR file with `panorama(data)` from `jacgame.image` and
pass it as `deferred(gpu, objects, sky=...)`. It surrounds the scene, lights it and shows in
reflections, in place of the computed sky. `turn` in radians and `strength` are arguments of
`panorama`. In a `Level`, a [`Sky` component](worlds.md#the-sky) does this.

Lamps belong to the scene's objects. For example,
`objects.light("porch", Lamp(0.0, 2.0, 3.0, 6.0, 8.0, 3.0, 1.0))` with `Lamp` from
`jacgame.objects` places a warm light at (0, 2, 3) with six world units of reach. The last
three values are linear red, green and blue intensities. Light falls off
with the square of distance and fades to zero at the boundary. Set
`radius` to limit intensity close to the source. Call `light` again with the same key to move or
change the lamp and `dim` to remove it, then `gpu.place(objects)`. A scene holds up to 256 lamps.
Set `outer` for a spotlight. It is the angle in radians between `aim`, the direction the light
points, and the edge of its beam. The light starts to fade at `inner`.

The renderer divides the view into 3,456 cells and lists the lamps that reach each one, so a pixel
is only lit by the lamps near it. Both backends include lamps in direct shading, bounced light, bloom, fog and transparent surfaces. Select **Lamps** in Studio to inspect their pass and
**Lamps in each cell** for the pass that sorts them.

A lamp with `shadow=True` casts shadows in every direction while it is among the lamps that matter
most to the camera, by reach over distance. `deferred` draws shadows for four lamps at a time.
Change the number with `lamp_shadows`, up to 42, and the size of each square face with
`lamp_shadow_size`, 256 pixels unless said. Each shadowed lamp costs one visibility pass and six
depth passes, which are kept from frame to frame until the lamp or a caster near it changes. Check
their GPU time and texture memory in **Build**. Casters within the first 0.1% of
the light’s reach along a face axis are clipped. The maps store raw face
depth. To avoid self-shadowing, surfaces offset the lookup along their
normal according to slope and texel size. Mist uses the cell diagonal
to smooth the transition across a shadow boundary. In Studio select
**Lamp shadow 1 visibility** to inspect culling and **Lamp shadow 1 +X** to
inspect the map looking along the positive X axis.

A `Stamp` paints a surface onto whatever lies inside its box: a poster, a scorch mark, a road line.
`objects.stamp("scorch", Stamp(surface, matrix))` projects the surface's color, finish, normal map and
glow down the box's own Y axis. The box runs from -1 to 1 on each axis before `matrix`
places it. `opacity` fades it, and `objects.lift` removes it. A decal marks solid surfaces that face
its projection, before they are lit.

An `Emitter` from `jacgame.particles` starts particles: smoke, sparks, rain. Give it a place with
`objects.emit("fire", emitter, matrix)`. Particles start at the matrix's origin, or in a ball of
`radius` around it, and leave along its Y axis within `spread` radians. `pull` adds to their speed each
second and `drag` takes from it. A particle goes from `size` and `color` to `size * grow` and `tail`
over its `life`. With `glow` above zero it adds light, which suits fire and sparks. Without, it is lit by
the sun and the lamps and covers what is behind it by `alpha`, which suits smoke and dust. A `surface`
gives it an image. With `columns` and `lines` the image is a sheet of frames played over its life. With
`bounce` of zero or more, a particle stops at or bounces off the solid surfaces in the picture.

Call `objects.drift(dt)` once a frame to let time pass, then `gpu.place(objects)`. The device moves the
particles in **Particles moved**, which runs only in a frame that time passes in. An emitter with a `burst` and
a `rate` of zero ends by itself. `objects.quench` ends any emitter at once. The first emitter of a scene, and one
that needs more room than there is, plans the passes again and drops the particles in the air. To avoid that
during play, call `objects.reserve(0, 0, 0, 0, particles=4096, emitters=16)` first.

A `Surface` with `blended=True` is drawn as glass, after the solid scene is lit. Its `alpha` says how
much of its own color covers what lies behind. Highlights and reflections of the sky stay
bright on clear glass. Transparent surfaces need no sorting: overlapping layers are weighted by their
distance from the camera, so the order of two layers close together is approximate. They cast no
shadows. A surface with `cutoff` above zero drops the texels whose alpha is below it, in the picture
and in every shadow map.

The renderer retains visibility results and directional and local shadow
maps while their inputs stay unchanged. It compares the uniform values
each pass actually receives. A change to a culling parameter also
refreshes each map that uses its draw list. Moving, hiding, adding or removing an object
reruns culling and refreshes the maps. Painting one does not. If a simulation writes to the positions buffer, the renderer
redraws the faces every frame. Hover over **Reused passes** in **Build**
for the names or select a pass in **Assets** to see **Last frame**.
A reused pass has no new GPU timestamp.

For temporal reconstruction, create one `Temporal()` from `jacgame.deferred`
per view. Pass it as the third argument to `camera.parameters` once per
submitted frame. Each call advances the subpixel sample and stores the
camera pose and lens. Reset it on a cut or a seek.

```jac
import from jacgame.render { FrameGraph }
import from jacgame.camera { Sun }
import from jacgame.deferred { Camera, Temporal }

def draw(gpu: FrameGraph, camera: Camera, sun: Sun, history: Temporal, cut: bool) {
    if cut {
        history.reset();
    }
    values = camera.parameters(gpu, sun, history);
    gpu.frame(values, reset_history=cut);
}
```

With `deferred(gpu, mesh, render_scale=0.75)`, geometry and direct light
use 75 percent of the display width and height. The scale is fixed when
building the plan and defaults to 1.0. **Previous positions** runs before
position modifiers. **Geometry** projects the current and previous vertices
into their respective views. Slot 8 carries motion in UV units, previous
view depth and shadow visibility. Reflections, fog, glass, water, smoke and
sparks are drawn at that size too, each over what came before. **Resolve**
comes after them, so that a shoreline is as smooth as a hill. It reads previous HDR
color and depth in slot 19 and reconstructs slot 85 at display resolution.
It checks visibility against nearby depths and clips old colors to the
current neighborhood. Calling `camera.parameters` without a history gives
a single unjittered view.

**Sun shadows** covers the light volume. **Near shadows** follows the
camera at four times the linear texel density. The center moves in whole
light texels. Each pass culls its own casters, including objects off camera.
The surface shader blends the two filtered results near the edge of the
inner map. Set `Sun.radius` to cover the scene and `shadow_size` in
`deferred` for the width and height of **each** map. Each stores an
`r16f` distance and a depth attachment. For custom passes, allocate
`span = gpu.index(vertex_count, mesh.indices)` once per mesh and use
`indices=span` on all draws in that frame plan.

For a higher density near the viewer, pass `shadow_page=1024` to
`deferred`. This replaces the inner map with a moving window over a
16 × 16 grid, equivalent to 16,384 texels along each axis. Nine pages
stay resident. Each has a one-texel border for filtering. The fine
region spans one eighth of the sun volume's width. In **Assets**, inspect
**Page 1 visibility** and **Shadow page 1**. These numbers identify
physical layers. Moving the window by one cell replaces one row or
column. Unchanged pages can be reused when the light, casters, detail
and visibility inputs are stable. Moving the sun or animating the shared
positions invalidates the maps.

Each page needs a visibility dispatch and a depth draw, adding 16 passes
over the single inner map. Budget for the extra work in **Build**.
The parameter is the interior size of a page, from 16 to 4096 texels.
Use zero for the single inner map.

Set `contact_length` in `deferred` to the length of a short ray toward the
sun in world units. Zero disables contact shadows. **Contact shadows**
checks six projected points against the visible surface positions, fading
at the screen boundary and toward the end of the ray. It writes a single
`r16f` mask in slot 23 at the surface resolution. **Lighting** uses the
darker of this result and the directional shadow maps for direct sunlight.
Use a short distance for fine details. Offscreen and hidden blockers are
absent from this pass and long rays can miss thin objects.

To light mist between the camera and the scene, import `Fog` from
`jacgame.deferred` and pass `fog=Fog(distance=105.0, density=0.0038,
scale_height=5.5)` to `deferred`. The distance caps integration along each
view ray in world units. Density is extinction per world unit up to
`base_y` (zero by default). Above that height, density falls by a factor
of e for every `scale_height` units. `albedo` sets the fraction scattered
from 0 to 1. Positive `anisotropy` concentrates light toward the sun.
Use 0 for isotropic scattering. The accepted range is −0.95 to 0.95.
`Sun.haze` still mixes distant surfaces with the sky. Reduce it when
adding mist or set it to zero to examine the volume alone.

In **Assets**, inspect **Fog scattering** for sunlight filtered by the
wide shadow map, light from the sky and the probes, and the lamps
that reach each cell. A shadowed lamp’s six depth
maps say how much of a cell receives its light. Lamps add light
without changing extinction. The camera grid has 64 depth slices spaced
more closely near the eye. The volume models single scattering. **Fog integration 4**, **16** and **64** combine scattered light
and opacity front to back. **Volumetric fog** samples the result at the
visible surface or the end of the volume for the sky, before bloom and
tone mapping. Thin shafts can be smaller than a grid cell.

Budget five passes and texture slots 75–79. At 1280 × 720, the four
80 × 45 × 64 grids and the full-size result use about 14.1 MiB together.
Cells span 16 surface pixels per axis, coarsened as needed to keep the
slice stack at most 8192 rows tall.

**Surface** stores linear base color and metallic weight in a half-float
attachment. This keeps dark colors through the lighting pass, including
emissive materials with color values below one 8-bit step. Budget 32 bytes
per surface pixel for the four color attachments, plus depth.

Light from the sky and from other surfaces needs no setting to begin with. **Sky light** sums the sky
once a frame, so shade takes the color of the sky at that hour and goes dark at night. For light that
bounces, and for rooms that are dark because no sky reaches them, pass probes:

<!-- example: not checked: these lines are in a game that has its `gpu` and `objects` -->
```jac
import from jacgame.probes { Probes }

deferred(gpu, objects, probes=Probes(spacing=1.5))
```

Probes lie in three nested grids of 16 × 8 × 16 around the camera. `spacing` is the distance in world
units between those of the finest grid, and each grid is three times as wide as the one before, so 1.5
reaches 12, 36 and 108 units to each side. Pick a spacing a little under the size of a room's features.
A wall thinner than a tenth of the spacing may let some light through. Levels use 1.5.

Each frame an eighth of the probes send 64 rays each into the scene's triangles. **Probe rays** finds
what each ray meets, **Probe hits** lights it with the sun or one of the lamps, with what the surface
gives off and with the light the probes already hold, and **Probe shadows** traces back to that light.
**Probe sight** keeps how far each probe sees in 64 directions, by which a surface leaves out the
probes behind a wall. **Probe light** blends the result into the grid. A change of light shows at once
and settles over about two seconds. **Light around** gathers the probes at half resolution for solid
surfaces. Glass, smoke and mist read them directly.

Objects take part with their coarsest level of detail and the average color of their textures. Skinned
meshes, blended glass and foliage that is mostly holes receive bounced light but do not send any. The
probes, their rays and the trees over the triangles use about 9 MB of buffers for a small scene. At
1280 × 720 a scene of 5,000 moving spheres took 1.5 ms more on an Apple M5 Ultra.

For reflections of visible objects, set `reflection_length` on `deferred`
to a positive distance in world units. Zero leaves sky reflections alone.
**Screen reflections** projects the reflected ray into the current view.
It checks twelve positions along the ray and refines the first crossing
five times. Hits replace the reflection
of the sky and the probes with light from the surface. Misses retain it. Thin objects may fall between samples.
Hidden objects, offscreen geometry and reflections of reflections are
outside the scope of this pass.

Slot 66 holds the signed reflection adjustment and receiver depth in
`rgba16f` at the surface resolution. At 1280 × 720 this costs about 7 MiB.
**Reflections** filters the adjustment across nearby depths according
to material roughness, and adds it to the light before fog and glass. Use a smooth metallic
plane with bloom off to check placement. Increase roughness to soften the
reflected edge. Screen reflections fade out by roughness 0.52.

The deferred renderer filters linear HDR light at half, quarter, eighth
and sixteenth resolution. `Camera.bloom` is the fraction of light spread
by this filter before tone mapping. The default is 0.06. Set it to zero
to inspect a material without light from adjacent pixels. The four
intermediate targets occupy slots 13 through 16. Inspect their dimensions
and texture offsets in **Assets**.

To animate vertices before drawing, pass a list of `(name, count, shader)`
tuples as `modifiers`. State how far a vertex can move from the stored mesh
as the shape's `travel`. A bound that is too small can clip the motion or its
shadow at the edge of the image. Every object that draws the shape shows
the same animation.

`shape.first()` is the row of the shape's first vertex. Bind `POINTS`,
`NORMALS` and `COLORS` of `jacgame.objects` from that row to change its
positions, normals and colors. If a modifier writes position coordinates,
the renderer keeps the previous ones for motion vectors. For a modifier's own data, `first = objects.attach(rows)` stores
rows of three numbers, which the kernel reads from `ATTRIBUTES` at `first`.

### Cooking and loading meshes

Call `jacgame.assets.partition(mesh)` on an individual opaque part to
group nearby triangles into clusters. It reorders the indices in place.
Each cluster has at most 64 vertices and 64 triangles. Vertex order,
normals and materials stay intact, so a deformation kernel can keep
using the same vertex IDs. Partition each level before adding it to the
scene. Keep the original ordering for surfaces
where triangle order matters, including intentional depth ties.

`mesh.layout()` returns the number of indices in each cluster. Without
partitioning, the renderer groups consecutive triangles in clusters of up
to 64. The camera and sun each test the bounds of every cluster.

Use `jacgame.assets.cook(path, meshes)` to write a ZIP of named meshes from
a dictionary. Names accept letters A–Z and a–z, digits, dashes and underscores.
Each independently compressed entry stores little-endian float32 position,
normal and material data, losslessly delta-coded 32-bit indices and
one byte per cluster recording its triangle count. The pack accepts
up to 2³⁰ vertices per mesh. Cooking sorts names,
uses fixed timestamps and replaces the previous pack only after a successful
write. Build packs on a little-endian machine and load them on little-endian
targets. The ZIP directory includes each entry’s mesh header. Rebuild
older packs before opening them. `pack.shapes[name]` gives the vertex and
index counts without decoding a mesh. The loader checks the header again
when it reads the entry.

Open a `MeshPack(path, budget=67108864)` in a loading phase. Call
`pack.load(name)` for a shared mesh. Loading a new entry reads it
synchronously and evicts the least recently used entries until it fits.
The budget charges the larger of the inflated entry and the decoded
payload, including the 40-byte header, 32 bytes per adaptive detail range,
48 bytes per static vertex or 80 per skinned vertex, four bytes per index
and one byte per cluster. Skinned meshes add four unsigned 32-bit joint IDs
and four normalized float32 weights to each vertex. A textured mesh adds
12 bytes per vertex and four bytes per image pixel across all layers.
It excludes decoder scratch space, runtime containers, caller references
and GPU allocations. A single entry larger than the budget is rejected.
Use `pack.release(name)` to drop a cached reference and `pack.close()` in
a `finally` block to empty the cache. To assemble
a scene without changing the cached meshes, start with an empty `Mesh`
and call `mesh.extend(part)` for each part. This rebases the triangle indices.

For the Assets panel, add `jacgame.studio.mesh_item(name, mesh, source_file,
"Cooked", pack.compressed[name])` to the snapshot items before combining
parts. Give each item a unique name. The panel reports the vertex and
triangle counts, index, vertex and decoded image cost, compressed payload,
and the first twelve distinct vertex materials converted to sRGB for
display. They describe the mesh before any animation or shader writes.
For painted meshes, **Base color maps** shows the total decoded RGBA
cost and an opaque sRGB preview of each layer used by those materials.
Match the layer number to the **Base color** row beside a material.
Layers are local to this asset. Studio counts a shared image once across
its detail levels. Prepare each mesh item at load time and reuse it in
subsequent snapshots.

### Selecting detail on the GPU

Use `partition(mesh, max_error=1.5)` on a static mesh to build adaptive
geometry. The limit is in world units. The simplifier groups nearby
clusters, keeps patch borders fixed and estimates the error of progressively
simpler triangle sets using positions, normals, UVs and material data. Levels
reuse the same vertices. All their indices occupy memory. Use the default
`max_error=0.0` to build clusters at the original detail only.

Both shadow views and the camera choose detail independently for each
patch using the same lens, distance to the patch bound and output height.
`Camera.detail_pixels` defaults to one pixel. Reduce it for finer detail.
The estimate describes the source geometry. Use a fixed topology for
surfaces that deform independently of that shape. An object with a range of
distances keeps its internal patch selection.

Cook meshes again after moving to an exojac that reports an unsupported cooked mesh format. **Assets** reports
stored triangles and the counts at the two extremes of patch selection.
The number actually visible also depends on the view and culling.

For an object with several meshes, provide them in
order of increasing camera distance. Start at zero. For example,
`objects.levels("Grove", pivot, [(0.0, trees), (48.0, silhouettes)])`
adds both and returns their keys, `Grove:0` and `Grove:1`.
The camera and sun passes select the same level by squared
camera distance. Exactly at 48 metres the second level takes over.
The two views still test each cluster against their own frustums.

Both meshes are resident. Budget for their **combined** vertex and
index buffers. For inspection, pass `trees` to `mesh_item` with
`alternatives=[(48.0, silhouettes)]`. Assets lists the triangle count
at each distance. Expand a shared color to find other items that use it.

For a part that can disappear, call `objects.show(key, False)`. Every view
leaves it out, and its room stays taken. `objects.remove(key)` gives the
room back.

### Combining distant objects

Use `jacgame.world.Hierarchy` when several objects can share a distant
representation. Give each one a distinct name. Register the bounds
of each fine one with `tree.leaf(name, center, radius)`, then group
two or more roots with `tree.combine(name, children, error)`. Add an
object for each group with its simplified geometry. You can
group those again to form a larger district.

Choose a positive geometric error in world units that includes the error
of every child. Call `plan = tree.plan()` after grouping. The walker
records each group before its children so a view can hide a whole branch
in one pass. Each frame, use `hidden = plan.hidden(camera, gpu.height, pixels)`.
The hierarchy
estimates error in pixels from vertical field of view, frame height and
distance to the nearest point of the group's bounding sphere. A smaller
pixel budget retains finer geometry. Call
`objects.show(name, name not in hidden)` for each name to apply the selection to every view. Children and parents never draw
together. These grouped meshes stay in memory.

When combining the result with a `Landscape`, show or hide both
`land.key(name)` and, once resident, `land.key(name, True)`. Pass `minimum=land.reach` to `plan.hidden` and enclose
each streaming pivot in its leaf sphere so the combined mesh never takes
over while a fine page can be active.

### Streaming a landscape

Use `jacgame.assets.MeshStream(path, limit)` for background reads. Its
worker owns the archive. `limit` uses the same byte accounting as `MeshPack`, including
completed jobs until collection. `request(name)` queues a mesh once and
returns false if the queue budget is full. Pass `max_jobs` to cap the
number of outstanding reads. Lowering the cap preserves queued work and
blocks new requests until enough results are collected. The landscape
uses `land.batch` for this cap during interactive frames, with a default
of four reads. `collect(name)` returns
`None` while the read is pending. Use `load(name)` for synchronous
startup loads and call `close()` on exit to join the worker.

For a deferred scene, create a `jacgame.world.Landscape` with the stream,
switch distance, prefetch distance beyond the switch and a unique prefix.
For example, `Landscape(stream, 48.0, 3.0, "Forest")` sizes the pool at
reservation. It projects each mesh's 51-metre prefetch radius onto the
horizontal plane, rounds out to grid cells and counts overlapping page
requests. This conservatively covers every camera position. The pool stays
fixed during play. To impose a hard budget, pass `pages=(vertex_pages,
clusters)`. If the budget fills, farther meshes keep their proxies.
Each vertex page holds 64 vertices, and `stream.pack.clusters[name]` is the
number of clusters of a mesh.
For an inspection item with only the proxy loaded, pass
`streamed=(vertex_count, index_count, cluster_count, switch_distance)`
to `mesh_item` with the fine mesh’s counts from `stream.pack.shapes` and
`stream.pack.clusters`. Studio shows triangle and cluster counts at each distance.

1. For each fine mesh in the pack, call
   `land.proxy(objects, name, center, distant_mesh)`.
2. Call `land.reserve(objects)` before `deferred`.
3. Before each frame, call `land.update(objects, camera)` and then
   `gpu.place(objects)`. For a still image, use `settle=True`
   on the update. Close the landscape in a `finally` block.

A spatial grid finds nearby meshes. The nearest meshes that fit receive
pages first. Both views keep drawing the distant mesh until the fine
mesh is available. The GPU then selects detail by distance. When the
camera moves away the pages become available for reuse. Send
`land.stats()` as `pages` in the inspection state to show the pool in
**Build**. The pool size covers vertex attributes, triangles and bounds.
**Device allocations** also includes render targets, staging memory and
other resources.

For a draw that changes size, allocate enough storage for its largest
frame and use that capacity in `draw`. Call `gpu.set_draw_count("sparks", n)`
to draw the first `n` vertices of the named direct pass. For a direct
indexed draw, `n` counts indices from the start of the pass's index range.
For example, `gpu.set_draw_count("quads", 6)` draws one indexed quad
using four shared vertices. A draw with an `amount` takes its count from the GPU.
The count
stays in effect until changed. Zero skips the draw and still clears its
target. Set both counts with `gpu.set_draw_count("sparks", 6, instances=n)`
to draw `n` copies of six vertices each. Omitting the instance count
restores the declared instance capacity. For `topology="lines"`, each
pair of vertices draws one independent, one-pixel line. Line counts must
be even and triangle counts must be multiples of three vertices. Vulkan and
WebGPU both check the count against the original capacity.

For custom rendering, `gpu.patch(binding, first_row, values)` queues
complete rows.
Transfers run before the next frame's
passes. `gpu.uploads()` returns bytes and GPU milliseconds for the last
completed frame. A negative time means no measurement is available.

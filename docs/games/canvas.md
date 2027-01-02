---
description: Drawing a 2D game or a display with jacgame - the canvas, sprites, text, layers, dynamic boxes and lines.
keywords: 2D canvas, pixel art, pixels, HUD, bitmap font, shapes
---
# A pixel canvas

A canvas is a small screen of whole pixels that a program draws on itself. For a 2D game with a scene, layers and
characters, make [a painted one](painting.md).

## A 2D canvas

Build **Hold the Light** with an installed compiler and a Vulkan device.
Keep the moving light inside the green bar for 60 consecutive ticks to
score a point. A miss clears your progress toward the next point.
Move the mouse to steer and press **Esc** to quit.

Start in an empty directory. Save the project name in `jac.toml`.

```toml
[project]
name = "light"
```

In `archwire.jac`, give the native app a single entry module.

<!-- example: not checked: an archwire is one file of a project, beside its jac.toml -->
```jac
graph layers {
    main;
}

graph spaces {
    space game: native { entry main; }
    app light { run game; }
}
```

Save the game as `main.jac`.

```jac
"""Follow the light for a full second to score."""
import time;
import from jacgame.canvas { Canvas }
import from jacgame.draw { Layer }
import from jacgame.play { Clock }
import from jacgame.render { FrameGraph }

with entry:__main__ {
    gpu = FrameGraph(640, 360, "Hold the Light");
    try {
        sky = Canvas(640, 360);
        layer = Layer(capacity=64);
        layer.install(gpu);
        clock = Clock();
        last = time.monotonic_ns();
        (x, speed, held, score) = (320, 2, 0, 0);
        while gpu.poll() and not gpu.key("Escape") {
            now = time.monotonic_ns();
            (mouse, _) = gpu.cursor();
            bar = max(64.0, min(576.0, mouse * 640.0));
            for tick in range(clock.advance(now - last)) {
                x += speed;
                if x <= 12 or x >= 628 {
                    speed = -speed;
                }
                held = held + 1 if abs(x - bar) <= 64.0 else 0;
                if held == 60 {
                    score += 1;
                    held = 0;
                    gpu.title(f"Hold the Light   /   Score {score}");
                }
            }
            last = now;
            sky.reset();
            sky.rect(0.0, 0.0, 640.0, 360.0, 0x10112aff);
            sky.rect(bar - 64.0, 160.0, 128.0, 40.0, 0x207d6fff);
            sky.circle(float(x), 180.0, 12.0, 0xffd761ff);
            sky.rect(20.0, 320.0, held * 10.0, 8.0, 0x59fce2ff);
            layer.submit(gpu, sky);
            gpu.frame({});
        }
    } finally {
        gpu.close();
    }
}
```

Run `exojac build light --program --release -o light` and start
`./light` (`light.exe` on Windows). The bar at the bottom fills as you
track the light. The window title shows your score. The clock converts
elapsed nanoseconds into 60 Hz simulation ticks. Frames can contain zero
or several ticks. Only the simulation updates the score.

Call `gpu.poll()` before reading input. `gpu.cursor()` returns both coordinates
from one pointer sample. The top left of the game image is `(0.0, 0.0)` and
the bottom right is `(1.0, 1.0)`. A pointer in the margins after a resize
can fall outside that range. Hold the Light clamps the paddle to the play area.

For a second game, open `examples/starcatch` and run `exojac dev starcatch`
for Vulkan or `exojac dev starlight` for WebGPU. Move the mouse to catch
the falling star. The first catch comes at tick 105. Each catch speeds
up the next drop until the star moves nine pixels per tick. A miss resets
the streak. Press **Esc** to close the desktop window.

To measure 2D rendering, build with
`exojac build starcatch --program --release -o starcatch` and run
`./starcatch --benchmark`. The paddle follows the star for one simulation
tick per frame. After 60 warmup frames the benchmark times 600 frames,
including the final GPU wait. It renders offscreen, so the result excludes
display refresh and presentation. Add `--hardware` to require a physical
GPU and a mean frame time of at most 1/60 second.

In a page you can also steer by touch. **Space** pauses or resumes
and **R** starts over. In JacGame Studio choose **starlight** and **Run**.
In the transport, pause and step to watch the paddle and falling star. Save
a capture to inspect the 640 × 360 frame. Run `exojac test` in the example directory to check
the first catch, miss and paddle limits.

The example uses `Canvas` from `jacgame.canvas` to build triangles in logical
pixels, starting at the top left. Positive Y goes down. Supply colors as
`0xRRGGBBAA`, with `ff` for full opacity. Use `rect`, `circle`, `line`,
`triangle` and `convex` in drawing order. `rect` takes a corner radius as `round`. `convex(points, color)` fills
an outline without dents. Circles, round corners and convex outlines have smooth edges, and shapes that must
meet without a seam are triangles. `save()` and `restore()` bracket a local
`translate(x, y)`, `scale(sx, sy)` or clockwise `rotate(radians)`.
`camera(x, y, zoom, radians)` replaces the transform and centers that world
point.

For a reusable outline, import `Path` from `jacgame.canvas`. Start at
`path = Path(x, y)`, append straight segments with `path.line_to(x, y)`
and cubic Bézier segments with `path.cubic_to(x1, y1, x2, y2, x, y)`.
The first two pairs are control points. The last pair is the endpoint.
The optional `tolerance` bounds the distance from the curve to its line
segments in local coordinates and defaults to 0.25. Use a smaller value
if the camera magnifies the path. `canvas.fill(path, color)` closes the
outline and triangulates it once, reusing the triangles until the path
changes. The outline can be concave and run in either direction. Use a
single contour with positive area and no crossings or doubled-back edges.

Use `clip(x, y, width, height)` to restrict later drawing to a rectangle
in the current coordinate system. The clip stays fixed on the screen
when the transform changes. Nested clips intersect, including those
set under rotation or reflection. A collapsed rectangle clips everything.
For a scrolling panel, call `save()`, clip to the panel, translate the
content, draw it and call `restore()` to recover both the transform and
the previous clip. `reset()` clears the geometry, clips and saved states
and restores the identity transform.

Install a `Layer` from `jacgame.draw` on the frame plan once. Its capacity
counts triangles. A rectangle or thick line uses two, a circle uses one
per segment. Clipping can split a triangle into several triangles. Allow
for the resulting geometry in the layer capacity. Call
`layer.submit(gpu, canvas)` before `gpu.frame({})` on
each native frame, even when the canvas is empty. It uploads the active
positions and colors and sets the draw count. The default layer uses
storage slots 0 and 1, alpha blending and the display target. For a second
layer use another name and `slot=2`. Draw to a named offscreen target with
`target="map"` after allocating that target on the plan.

To draw a sprite sheet, allocate the texture before installing the layer.
For example, `plan.atlas(4, width, height, srgb=False, nearest=True)`
and `plan.tile(4, 0, 0, width, height, rgba)` upload a pixel-art sheet
without filtering across cell edges. Use `Layer(texture=4)` to draw
from it. For a composited panel, use the texture slot of the offscreen
target drawn by an earlier layer instead.

Import `Sprite` from `jacgame.canvas`. A single `Sprite()` covers the
whole image. For an eight-frame walk cycle on a four-column, two-row
sheet, create `walk = Sprite(4, 2, frames=8, ticks=6)`. Call
`canvas.sprite(walk, x, y, 32.0, 48.0, tick)` with the simulation tick.
Cells start at zero and advance across rows from the top left. Choose a
subsequence with `first` and `frames`. Set `loop=False` to stop on the
last frame. `tint` multiplies RGBA. Primitives, labels and sprites share
the same transform, clip and draw order.

For a static layer on either backend, fill the canvas before installing
it. Use `Layer(capacity=len(canvas.points) // 6, texture=4)` for a
nonempty textured batch and `layer.install(plan, canvas)`. The initial
geometry must fill the layer. Both kinds of layer use two storage slots.

Use `pixel_font()` from `jacgame.font` for HUD labels in Latin letters, digits and
basic punctuation. `font.draw(canvas, "SCORE 100", 8.0, 8.0, 0xffffffff, 2.0)`
draws white letters at twice their original size. `font.measure(text, scale)`
returns the width of the widest line and the total height. Both operations
reject missing glyphs. To draw your own alphabet, give `BitmapFont` a mapping
from characters to columns and a row count. Each column is a bit mask with
the top pixel in bit zero. The default spacing adds one pixel between letters
and two between lines.

For a TrueType or OpenType font, make a `Typeface(data)` of the file's bytes. Give the layer a texture
index, and call `face.install(plan, 4)` for it once. On each frame draw with
`face.draw(canvas, "Score 100", 8.0, 8.0, 0xffffffff, 24.0)`, where 24 is the height of a line in
pixels, then call `face.submit(gpu, 4)` before the frame. `face.measure(text, size)` is the width and
height it takes. The [limits](index.md#text) are those of a game's text.

## Dynamic boxes and lines

Use a depth-enabled `FrameGraph` and install
`Primitives(triangles=384, lines=128)` from `jacgame.draw`. A box uses
12 triangles. A grid with 10 cells on either side of the origin uses 42
line segments. The two draws share storage slots 0 and 1. You can install
a canvas layer at slot 2 after them for a HUD.

Build a `Geometry` from `jacgame.geometry` and call `reset()` each frame.
`box(x, y, z, width, height, depth, color)` places its center at the given
point. `grid(half, step, color)` draws in the XZ plane and `line` takes
two XYZ endpoints and a color. The vertex shader clips each segment to
the camera view and draws a one-pixel strip as two triangles. This keeps
the width consistent across drivers, including when the grid extends
behind the camera. Colors use the same RGBA order as the canvas.
`pose(x, y, z, yaw, pitch)` sets the origin and axes for subsequent shapes.
Angles are in radians. Use `identity()` to return to world coordinates.

On the native player call `primitives.submit(gpu, geometry)`, submit any HUD,
then call `gpu.frame(camera.projection(gpu.width, gpu.height))`. Use
`Perspective` from `jacgame.camera`. The deferred renderer’s `Camera` adds
a look and detail settings to this projection. At zero yaw and
pitch the camera looks along positive Z with positive Y up. Positive yaw
turns toward positive X.

For static geometry, call `primitives.install(plan, geometry)` with
exactly the number of triangles and segments the batch holds. This stores
the initial vertices in the plan so a grid need only be uploaded once.

## Instanced boxes and HUD rectangles

A game with many boxes can send one record per object. Install
`Boxes(capacity, slot=2)` and `Rectangles(capacity, slot=3)` from
`jacgame.draw` after a grid at slots 0 and 1. The boxes use depth testing.
Rectangles draw in points from the top left, with alpha blending. Each batch
stores a single template mesh after its instance records.

Pass a flat `list[f32]` to each batch’s `submit(gpu, data)`. Use these
rows in order, with color channels in the range 0 to 1.

| Batch | First four values | Next four | Last four |
| --- | --- | --- | --- |
| Boxes | Center X, Y, Z, space | Width, height, depth, zero | Red, green, blue, alpha |
| Rectangles | Left, top, width, height | Red, green, blue, alpha | — |

To put text in a rectangle batch, import `RectBatch` from
`jacgame.canvas`. Create `hud = RectBatch()` once, then call
`hud.data.clear()` before drawing each frame. Both
`hud.rect(x, y, width, height, color)` and
`font.draw(hud, text, x, y, color, scale)` append instances.
Submit `hud.data` to the `Rectangles` batch. Each vertical run in a
glyph takes one instance.

Use space 0 for world coordinates or 1 for camera coordinates. A weapon
in camera space follows the viewer as they turn. An empty list hides
the batch. In a browser, set the instance count with
`gpu.set_draw_count("Boxes", 36, count)` or
`gpu.set_draw_count("Rectangles", 6, count)`. For a nonempty batch,
call `gpu.patch(slot, 0, data)` with the same rows before drawing the frame.

---
description: Writing a game's shaders in Jac once for Vulkan and WebGPU - portable kernels, what they may use, ports, and sharing them between a desktop and a page.
keywords: shader, portable kernel, WGSL, SPIR-V, Vulkan, WebGPU
---
# Shaders

A game that draws by itself, in place of a [`Level`](index.md#a-level-jacgamelevel), writes its shaders in Jac.

## Sharing Jac shaders between Vulkan and WebGPU

Use `shader(stage, kernel(f).code("portable"), ports)` from `jacgame.shader`
to analyze the stage once. In a native build or asset cooker, call
`program.wgsl()` for WGSL source or `program.binary()` for a SPIR-V module.
Both have a `main` entry point. The shader interface section of
`examples/perihelion/README.md` describes each port.

A portable kernel can use f32, `int` and bool values,
[vectors](../accel/vectors.md) of them, plain structs and arrays, `if`, `elif`
and `else`, conditional expressions, `and`, `or` and `not`, `for` loops over a
`range`, `break` and `continue`. It can call helpers, which take and return any
of these and may take the kernel's own tables and index. Tensor elements are
f32. For example, this kernel adds a run of table rows until the total passes a
limit:

```jac
import from accel { tensor }

def reach(i: int, limit: f32, table: tensor[f32, _, 2], out: tensor[f32, _]) {
    total = f32(0);
    for k in range(8) {
        total += table[i * 8 + k, 0];
        if total > limit {
            break;
        }
    }
    out[i] = total;
}
```

A row is a vector, and so is what a helper gives back. This kernel reads the
planets that pull on a point through a helper that takes the whole table:

```jac
import from accel { tensor }

struct Pull {
    has strength: f32 = 1.0,
        softness: f32 = 0.1;
}

def pulled(at: simd[f32, 4], planets: tensor[f32, _, 4], pull: Pull) -> simd[f32, 4] {
    total = simd[f32, 4](0.0);
    for k in range(8) {
        planet = planets.vector(k, 0, 4);
        away = planet - at;
        away[3] = f32(0);
        far = (away * away).sum() + pull.softness;
        total += away * (planet[3] * pull.strength / max(f32(0.001), far));
    }
    return total;
}

def fall(i: int, pull: Pull, planets: tensor[f32, _, 4], points: tensor[f32, _, 4]) {
    at = points.vector(i, 0, 4);
    points.store(i, 0, at + pulled(at, planets, pull));
}
```

`table.vector(row, first, N)` reads `N` columns of a row, and
`out.store(i, first, v)` writes them. A vector, array or struct holds at most
64 numbers, and an index into one is a constant or an `int` proven to be
inside it. Vectors have their arithmetic, comparisons, `select`, reductions,
`min`, `max`, `clamp`, `abs`, `sqrt`, rounding, `sin`, `cos`, `exp`, `log` and
the methods that move lanes. `math.floor` and `math.ceil` give an `int`, so
their value needs a proven range too.

The ports say where a kernel's tables come from, by the names of its
parameters and in any order. **A number that has no port is a uniform of its
own name:** the frame supplies `strength` for `strength`, and `pull.strength`
for the field of a struct `pull`. Give `Port("crop", "uniform", key="near_crop")`
to read another value of the frame, or a `constant` port to fix the number in
the shader. The stages of a pass share up to 31 uniforms, and one that no
instruction reads takes no room.

The plan itself supplies four uniforms to a draw. `pixel_width` and `pixel_height` are one pixel as a
share of the target's width and height, and `point_width` and `point_height` are one point. They stay
right when the plan [follows its window](rendering.md#following-the-window), so take a picture's proportions from
them (`pixel_width / max(f32(0.000001), pixel_height)`) and never from a number in the kernel. A
frame that gives one of these names a value is refused.

The CPU, Vulkan and WebGPU give the same result for a kernel or refuse it.
What cannot be proven safe on a GPU is refused:

| Rule | What to write |
|---|---|
| A loop's range has constant bounds and takes at most 65,536 steps. | `for k in range(8)` |
| An `int` stays within 32 bits. | Count with a loop variable, or carry a running total as f32. |
| `int(x)` of an f32 needs a proven range. | `int(min(f32(7), max(f32(0), x)))` |
| `//` and `%` take a nonnegative int and a positive constant. | `i // 6` |
| A column a kernel writes is a constant. | `out[i, 2] = value` |
| A divisor is proven nonzero. The proof follows arithmetic, `min`, `max`, `abs`, squares and roots. | `x / (1 + max(f32(0), y))`, or `x / max(f32(0.001), y)` |
| A row read with a computed index is proven nonnegative. | `table[max(0, k - 1), 0]` |
| A kernel writes only its own row. | `out[i] = value` |
| A local is bound on every path before it is read. | Bind it before the `if`. |

A pass refuses a computed row past the end of its storage. When a kernel does
arithmetic on its index, the pass also limits how many rows it can run over,
so that every int fits and every `f32(i)` is exact.

In a fragment kernel, write colors, and read `fwidth` ports and virtual
textures, outside every branch and loop. To sample in a loop, write both
components of a `coordinates` output and read the texture in the same block.
Such a sample reads mip level zero. To choose another, set `level` on the texture port to the
name of a scalar `coordinates` output and write it in the same block. `math.log` finds the level from
how many texels a pixel covers. To sample as a surface seen at a slant would, name two
two-component `coordinates` outputs as `across` and `down`, and write how the coordinates change from
one pixel to the next along each. A regular texture is then filtered along the slant.

A fragment kernel's index names its row, in a read, a write or a helper's argument. It has no value
there, so a kernel that calculates with it is refused.

The device may reorder and fuse arithmetic, as a C compiler does with `-ffast-math`, which makes a
shader several times faster on some. A kernel that has to round as the CPU does, such as one that splits a
number into two for precision, asks for it with `shader(..., exact=True)`.

The portable format starts with `jac.kernel.2` on its own line, then
`rows N`, the most rows the kernel can run over. Each subsequent line is one
instruction, numbered from zero. The leading `param NAME WIDTH` instructions
have unique names. A vector or struct parameter is one `param` for each of its
numbers, named `pull.strength` for a field and `v.0` for a lane. Width zero denotes
an f32 scalar and widths 1 through 4 denote that many f32 lanes per row.
Operands are the numbers of earlier instructions in the same block or one
around it.

| Instruction | Meaning |
|---|---|
| `read PARAM LANE`, `write PARAM LANE VALUE` | One lane of the kernel's own row. Parameters count from one, lanes from zero. |
| `fetch PARAM LANE A B C ROW` | One lane of a computed row. For the index `i`, the row is at most `(A * i + B) // C`. |
| `literal`, `int`, `bool`, `index` | A constant, or the kernel's index. |
| `+`, `min`, `sqrt`, `floor`, `i+`, `imin`, `<`, `i<`, `and`, `f32`, `i32` | Arithmetic, comparisons and conversions. The `i` forms take ints. |
| `select C A B` | `A` where `C` holds, otherwise `B`. |
| `var KIND`, `set VAR VALUE`, `get VAR` | A local that a branch or a loop changes. |
| `if C`, `else`, `loop START STOP STEP`, `break`, `continue`, `end` | Blocks. A `loop` is also its counter's value. |

The engine rejects unknown revisions, duplicate names, invalid references and
incompatible bindings before emitting either shader format.

`FramePlan.upload` accepts complete rows in a flat `list[f32]` at storage
slots 0 through 3. The renderer copies these four-byte elements into its own
storage. Pass a second list as `more` to append its rows without joining the
two first. A later upload to that slot must preserve the row count and width.
A pass checks the shader's row width and accessed range against the allocation.
A CPU or CUDA tensor pointer is not a graphics buffer handle. Copy device
data to the host and supply the packed values to the renderer.

Define scene setup against `jacgame.render.FramePlan` and pass it the program's
`FrameGraph`, which draws with Vulkan on a desktop and with WebGPU in a page.

To draw into separate layers of one texture, name each layer.
`plan.target(["Left", "Right"], 4, ["rgba8"], 512, 512, depth=True)`
allocates one color array at slot 4 and independent depth attachments.
Draw to `target="Left"` and `target="Right"`, then sample slot 4
using a texture port with a scalar layer selector. Layer numbers follow
the order of the names, starting at zero. Finish every layer before
sampling. Array targets use one pass per layer and cannot use history.
Keep the layer count within the device’s array texture limit on every
target platform.

To read the last frame in a shader, give a render target a separate
range of texture slots. For example,
`plan.target("Trail", 4, ["rgba16f"], width, height, previous=5)`
lets the Trail pass sample slot 5 and later passes sample its new output
at slot 4. Both backends swap images on the GPU after each submission.
Each color attachment uses one slot in each range. Previous colors start
at zero. Call `frame(values, reset_history=True)` on a camera cut or a
replay restart to clear previous colors before drawing the next frame.

All WebGPU resources use bind group zero. Use the same buffer contents and
parameter keys across backends. The generated vertex stage converts the
vertical clip coordinate so the same scene stays upright on both devices.

| Binding | WebGPU resource |
|---|---|
| 0–259 | Textures. A virtual texture uses a 2D array and the following slot for the page table. |
| 260–519 | The sampler of texture binding minus 260. |
| 520 | A 128-byte uniform buffer. Word zero is the unsigned row count. The uniforms follow in the order the pass's stages name them, each a word that holds a 32-bit float. |
| 521 and up | Storage buffers of tightly packed rows. A compute stage can write a buffer and a later vertex stage can read it directly. |

For a PNG or JPEG texture, import `decode` from `jacgame.image`.
Call `picture = decode(source, budget=67108864)` on the file bytes in
the native game or web build step, then `gpu.texture(4, picture)` on
either frame plan. The budget covers the decoded RGBA8 payload, here
64 MiB, and defaults to 256 MiB. Allow extra working memory for decoding.
The decoder preserves row order and returns straight alpha. Convert
color assets to sRGB before importing. Use `srgb=False` on the texture
for linear data such as material masks. For generated pixels, construct
`Image(width, height, rgba)` from the same module. Use `picture.png()`
to encode an sRGB preview.

To sample several equal-sized images through one binding, pass a list
of images to `gpu.texture`. Set `layer` on the texture port to the name
of a scalar fragment input, or of a scalar `coordinates` output when the kernel computes it. Supply a
whole number, the same across each triangle for an input.
Both renderers generate mip levels separately for each layer.

The graph can name 256 textures. Each fragment or compute stage can sample up to
16 distinct textures, counting a virtual texture as two. Reading the
same image at several offsets or distinct coordinates costs one binding.
A `fraction` port requires all reads from that slot to use the same
coordinates and displacement. Vulkan uses descriptor
set zero for storage buffers. Set one holds just that pass’s sampled
images, in first-use order starting at zero. Studio displays the graph
IDs on both backends.

When instance data spans multiple rows, use `stride` to set the distance
between successive instances. For example,
`Port("end", "instance", 0, first=1, stride=2)` reads the second endpoint
of each line from rows 1, 3, 5 and so on. The default stride is one row.

Bind a fixed scalar such as `reach: f32` with
`Port("reach", "constant", values=[f32(0.6)])`. The value becomes part
of the shader and consumes no uniform word. For a tensor constant,
supply one value per component. Use a uniform for values that change
between frames.

For a dependent texture read, give the Jac fragment or compute kernel a
`tensor[f32, _, 2]` output such as `projected`. Bind that parameter with
`Port("projected", "coordinates")` and bind the image with
`Port("reflection", "texture", 20, uv="projected")`. Write both components
of `projected[i]` once, in one block, before the first read of
`reflection[i]` there. They can depend on any earlier sample. These coordinates stay inside the shader.

To sample a volume, render equal-height slices from top to bottom in
a 2D color target with `linear=True`. Bind the image with
`Port("volume", "texture", 20, uv="xyz", slices=64)` and supply
`xyz` as a three-component input or a `coordinates` output. Write all
three components before the first sample. The normalized depth runs from
the first slice center at 0 to the last at 1. Samples blend adjacent
slices and clamp within each slice, including at the top and bottom
edges. The target height must be divisible by the slice count. Both
fragment and compute stages sample level zero.

A compute pass can read a finished render target and write a storage
buffer for a later draw. Bind a two-dimensional texture and write its
normalized coordinates in the kernel. Compute uses level zero for regular
samples. Fragment sampling uses screen derivatives to choose a mip level.
Array layer inputs and virtual page selection require a fragment stage.
Keep draws to each target together. A dispatch ends the current render
pass, so render into another target after the dispatch. Finish with a
draw to the display.

For repeated geometry, pass `instances=n` to `draw`. A vertex port with
role `instance` reads one row per copy. A `storage` port reads one row
per vertex. Both can share an allocation with the same row width and
different `first` offsets. Direct draws may use indices.
In Studio, select a draw to inspect the instance count and its bindings.

A kernel can also read a row it computes. Give the port `rows`, the number
of rows it may reach, and bound the index in the kernel:
`row = int(min(max(value, f32(0)), f32(8388607)))`. The shader clamps it to the
last of the port's rows, on both targets.

To let a compute pass decide how much a draw covers, take
`row = gpu.amount(vertices)`, bind that row to the pass with
`Port("amount", "amount", first=row)` and give the pass to `draw` as
`amount=`. The kernel writes the number of instances. Read it back on the
frame graph with `gpu.drawn(name)`, by the name of the draw. Reading back
every frame can stall playback.

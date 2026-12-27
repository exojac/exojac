---
description: The parts of jacgame a game can use by themselves - rigid bodies, characters, vehicles and ragdolls, skeletal animation, importing models, sequences, spatial sound and a network race.
keywords: physics, rigid body, vehicle, ragdoll, skeleton, glTF, FBX, audio, mixer, spatial sound, multiplayer, WebSocket
---
# Physics, animation and sound by hand

A [`Game`](index.md#a-game-jacgamegame) and its [characters](characters.md) use these for you. This page is for what they leave to you.

## Hosting a native race

Several clients race against one headless server. A client is the game's program
in a window or in a page, and both can be in one race. This has no
accounts, so run it among people you trust.

`jacgame.channel` carries messages over WebSocket. Use `Listener()` for a
loopback server on an available port. Read `listener.port` and call
`listener.accept()` each update until a channel arrives. Pages may join only
from the origins you name, `Listener(port, address, origins=["https://play.example"])`,
since a browser lets any page dial. The client calls
`connect("ws://127.0.0.1:49070")` at startup, or `wss://` for a server behind
TLS. A page can connect but cannot listen.
After connection, `Channel.send(payload)` and `Channel.poll()` are
nonblocking. Poll in every update to flush pending sends and read a list
of complete byte messages. Each message carries 1 to 65,536 bytes. A send queue over
256 KiB closes the connection. Check `closed` for a clean disconnect,
handle connection errors and close channels and listeners on exit.

Record predicted controls in a `jacgame.play.Tape`. Create a
`Prediction(tape)` and pass each contiguous block of server inputs to
`commit(first, frames)`. Restore the matching authoritative state, seek
to `prediction.confirmed` and simulate the remaining recorded inputs
again. For remote movement, push increasing server ticks and equal-width
numeric vectors into `Snapshots`. Sample a few ticks behind to interpolate.
Studio shows the `network` clocks and peers in the Play details. Advertise the
`leave` command to enable **Leave race**. On leave, close the channel
and trim the recording to confirmed inputs before enabling Replay.

## Simulating rigid bodies

Import `World` and `Shape` from `jacgame.dynamics`. The same simulation runs on
the desktop, on a server and in the page, with the same results. Each world owns
a Jolt physics system. Call it from one thread. Set `workers` to run solver jobs in parallel.
Use metres, seconds, kilograms and radians. The default gravity points down
along Y. Contact slop defaults to 0.002 metres.

```jac
import from jacgame.animation { Transform }
import from jacgame.dynamics { Shape, World }

with entry {
    scene = World();
    scene.add(Shape.box((4.0, 0.25, 4.0)), Transform(y=-0.25));
    ball = scene.add(Shape.sphere(0.5), Transform(y=2.0), mass=2.0);
    scene.impulse(ball, (2.0, 0.0, 0.0));
    scene.tick(1.0 / 60, steps=2);
    print(scene.state(ball).pose.y);
    scene.close();
}
```

A shape is built once and may be shared by any number of bodies:

| Shape | Is |
|---|---|
| `Shape.box(half_extents)` | A box |
| `Shape.sphere(radius)` | A ball |
| `Shape.capsule(radius, half_height)` | A cylinder along Y with round ends beyond its half height |
| `Shape.cylinder(radius, half_height)` | A cylinder along Y |
| `Shape.hull(points)` | The convex hull of points, given as one flat list of x, y and z |
| `Shape.mesh(points, corners)` | Triangles, three indices each. For bodies that never move |
| `Shape.heights(samples, width, depth)` | A square grid of heights, row after row along x, centred on the body. For bodies that never move |
| `Shape.group(parts)` | Shapes each at a `Transform`, colliding as one body |

`shape.faces()` gives a shape's triangles, nine numbers each, to draw or to
measure. Positive mass creates a dynamic body. Set
`continuous=True` on fast projectiles to sweep through the tick. Zero mass
creates a fixed collider. For moving platforms use `kinematic=True` with
zero mass and call `move(key, pose, dt)` before each tick. Set linear and
angular velocity together with `velocity(key, linear, spin)`. Apply a force
for one tick or an instantaneous impulse. The optional third argument to
`force` and `impulse` is a world point. Omit it to act at the centre of mass. `torque` turns a body for one tick, and
`place(key, pose)` puts it somewhere else at once.

`damping=(linear, angular)` slows a body over time and `gravity` scales the
world's pull on it. `slides` and `turns` name the axes a dynamic body may move
along and turn about: `slides="xy", turns="z"` keeps it in a plane. A body with
`sleeps=False` is simulated even when it is still.

Run one `tick(dt)` per fixed clock step. Use `state(key)` to read the pose,
velocity, spin and awake flag. For display between two ticks, sample
`previous.blend(current, fraction)` with a fraction from 0 to 1. This
interpolates rotation spherically and position, velocity and spin linearly.
The awake flag comes from the nearer tick, choosing the later tick at
the midpoint. Keep simulation on its fixed clock. Draw a rigid mesh with
`objects.move(name, pose.matrix())`. Attach `state(key).inspect()` as the item’s
`motion` field to show the state in Studio. `remove(key)` retires that key for the rest of
the world's lifetime. Size `capacity` for the peak concurrent body count.

Each body has a 15-bit group and mask. A pair collides when each mask
includes a group bit from the other body. `ray(origin, delta, mask, ignore)`
casts the segment from origin to origin + delta. Its mask selects groups
directly. Optionally ignore one body by key. The result is the nearest hit
with its body key, travel fraction, world position and surface normal, or
`None`. `sweep(shape, pose, delta, mask, ignore)` moves a whole shape along
that segment and answers the same way. `touching(shape, pose, mask)` lists the
bodies a shape overlaps.

A body added with `watch=True` reports its contacts. Read them with
`contacts()` after a tick: each `Contact` has the two bodies' keys, whether it
`began` or ended, and for one that began its position, its normal away from the
body with the lower key and the speed the two came together at.
`contact.other(key)` is the body that is not `key`. `sensor=True` makes a body
that reports what enters it and stops nothing, for a goal or a trigger. Contacts
come in the same order on every run.

`save()` gives the whole state of the world as bytes: bodies, joints, contacts,
characters and vehicles. `restore(state)` puts it back, and the simulation goes
on from there exactly as it did the first time. That is how a replay seeks and
how a networked game takes back a guess. The world must hold the same bodies and
joints as when it was saved. Restore only states your own program saved.

Joints hold a dynamic body to a place in the world, or to a second body with
`other=another_key`. Points and axes are in world space, and the bodies stand as
they should when the joint is made.

| Joint | Leaves free |
|---|---|
| `weld(key)` | Nothing |
| `pin(key, point)` | Turning about the point |
| `hinge(key, point, axis, low, high)` | Turning about the axis, from `low` to `high` radians |
| `slider(key, axis, low, high)` | Sliding along the axis, from `low` to `high` metres |
| `socket(key, point, axis, swing, low, high)` | Swinging the axis within a cone and twisting about it, as a shoulder does |
| `distance(key, point, target, maximum)` | Anything within a distance |

`drive(joint, speed=…)` runs a hinge or slider as a motor, `drive(joint, to=…)`
takes it to a place and `drive(joint, rotation=…)` turns a socket. `strength`
limits the force, and `drive(joint)` lets go. `reading(joint)` is where a hinge
or slider is. Two bodies a joint holds pass through each other unless
`collide=True`.

For a tether, call
`joint = scene.distance(key, point, target, maximum)`. The attachment points
start in world space. By default the second point stays fixed. Set
`other=another_key` to attach it to a second body. Use equal `minimum` and
`maximum` for a fixed length or supply `frequency` in Hz and a `damping`
ratio for a spring. Remove a joint with `detach(joint)`. Removing either
body releases its joints.

Call `scene.buoyancy(key, surface, normal, dt)` before each tick to apply
an impulse based on the submerged volume below a local water plane.
Supply a point on the surface, an upward normal and the tick interval.
Set `ratio` to fluid density divided by body density, `linear` and
`angular` for drag and `fluid_velocity` for the current. The method
returns whether the solver applied a fluid impulse.

## Moving characters, vehicles and ragdolls

`jacgame.movers` moves things that are more than a rigid body.

A `Character` stands, climbs steps, slides along walls and rides what moves
under it:

```jac
import from jacgame.animation { Transform }
import from jacgame.dynamics { Shape, World }
import from jacgame.movers { Character }

with entry {
    scene = World();
    scene.add(Shape.box((10.0, 0.5, 10.0)), Transform(y=-0.5));
    hero = Character(scene, Shape.capsule(0.3, 0.6), (0.0, 0.92, 0.0));
    for tick in range(60) {
        foot = hero.walk((2.0, 0.0, 0.0), 1.0 / 60);
        scene.tick(1.0 / 60);
    }
    print(foot.ground, round(foot.position[0], 1));
    scene.close();
}
```

`walk(wish, dt, leap)` takes the velocity the character wants along the ground
and an upward speed to jump with, applies gravity, and answers a `Footing`:
position, velocity, the ground's normal, the body it stands on, and `ground`,
which is `"ground"`, `"steep"` or `"air"`. Set `step` to the highest stair it
climbs and `slope` to the steepest hill. `reshape(shape)` crouches and stands up
again, and is `False` where there is no room.

A `Vehicle(world, body, wheels)` puts wheels on a dynamic body whose front faces
+z. Each `Wheel` has its place on the body, its suspension's shortest and longest
length, `steer` for how far it turns and `axle` for the driven axle it is on.
Call `drive(gas, turn, brake, hand)` before each tick, a positive turn towards
+x, and draw the wheels where `wheels()` says.

A `Ragdoll(world, rig, bones, pose)` gives the joints of a `Skeleton` bodies.
Each `Bone` names its joint and has a length, a radius and a mass, and the bones
are listed from the hips outwards. `follow(pose)` bends it towards a pose with
motors, `limp()` lets it fall, and `pose(base)` reads it back as the place of its
first bone and a pose to blend or draw.

## Moving a mesh along a route

`jacgame.navigation` finds the route: see [Finding a way](characters.md#finding-a-way). For a boat or a
vehicle, make the `NavMesh` from the surface it moves on, with the radius of its footprint.

To draw the object, call `objects.move(name, pose.matrix())` each frame
before `gpu.place(objects)`. A `Transform` is a translation and an
(x, y, z, w) quaternion.
`parent.compose(child)` places a child relative to its parent. Use
`blend` to interpolate poses.

## Skeletal animation

For a mesh with moving parts, create a `jacgame.animation.Skeleton`.
Each joint has a name, a parent index and a local bind transform.
Use -1 for a root. Parents come first. Give `Mesh.bind` a list in vertex
order with one to four (joint index, weight) pairs per vertex. The weights
are normalized when bound and travel with the mesh through cooking.
Use a fixed mesh topology.

## Importing models

A game reads glTF 2.0: a `.glb`, or a `.gltf` with its buffers and images
beside it. `jacgame.assets.import_gltf` gives a still `Mesh` of a scene.
`import_figure` gives a `Figure`: the mesh, its `rig` and its `clips`.
For a file with sidecars, pass a second argument mapping each URI to its bytes.
Choose a zero-based `scene`, or get the default one.

```jac
import from jacgame.assets { import_figure }
import from jacgame.objects { Objects }

def walk(objects: Objects, seconds: float) {
    with open("pilot.glb", "rb") as source {
        pilot = import_figure(source.read());
    }
    clip = pilot.clips["Walk"];
    pose = pilot.rig.sample(clip, seconds);
    objects.bend("Pilot", pilot.rig.palette(pose), clip.shape(seconds));
}
```

Every node of the scene is a joint of the rig, so a clip that moves nodes
plays as one that moves a skin does, and several skins share one rig. Moves,
turns, scales and morph weights keep their linear, stepped or cubic keys. A
vertex follows its strongest four joints. A material keeps its base color,
normal, roughness and metal, occlusion and glow maps, its cutoff and its
transparency. Images are PNG, JPEG or KTX2. Draco compression is refused.
The `budget` argument, 256 MiB by default, limits the decoded numbers and
images. Cooking the mesh keeps its images, weights and morph targets. Keep
the rig and clips with the game.

A model of another tool is turned into a `.glb` once, while the game is made.
`jacgame.exchange.to_glb(path)` reads FBX and OBJ files itself. It opens a
`.blend` with the Blender installed on the machine, or the one the `BLENDER`
environment variable names. The result holds its images. `missing` names
those that were not found beside the model.

```jac
import from jacgame.exchange { to_glb }

def bring(path: str, out: str) {
    made = to_glb(path);
    for name in made.missing {
        print(f"no image {name}");
    }
    with open(out, "wb") as f {
        f.write(made.glb);
    }
}
```

For example, a hinge one unit above a base can swing a two-part mesh.

```jac
import from jacgame.animation { Skeleton, Transform, Track, Clip }

def swing(seconds: float, strength: float) {
    rig = Skeleton([("Base", -1, Transform()), ("Hinge", 0, Transform(0.0, 1.0, 0.0))]);
    turn = Track(
        [0.0, 1.0],
        [Transform().rotation, Transform.euler(0.0, 0.0, 0.0, 0.7).rotation],
        "rotation",
    );
    clip = Clip(1.0, rotations={"Hinge": turn});
    pose = rig.sample(clip, seconds, repeat=False);
    palette = rig.palette(rig.blend(rig.rest, pose, strength));
}
```

`Clip` accepts translation, rotation and scale tracks by joint name, and
morph weight tracks by the target's name. A missing
channel uses the local rest transform. Sample at the simulation time in seconds.
Clips loop by default. Blend in local space with a strength from zero to
one. Pass a world transform as the second argument to `rig.palette` to
place the entire object.

Add the shape with `objects.shape("arm", part, travel)` and an object of it
with `objects.add("Arm", "arm", matrix)`, then call `objects.bend("Arm", palette, morphs)` on each frame that changes the
pose. `morphs` maps the names in `part.morphs` to weights. `travel` bounds how
far a vertex goes from its rest position. It is twice the mesh's radius
unless given. One compute pass, **Figures**, bends every posed object before
the camera and shadow passes, and keeps the previous positions for motion
vectors. Objects with the same mesh each keep a pose of their own.

To expose a pose in Studio, set the inspected item's `rig` field to the
result of `jacgame.studio.joint_state(rig, pose, name, time, duration)`.
Use the same blended local pose and clip time as the displayed frame.
The inspector shows the clip playhead in seconds, each joint’s parent,
local XYZ position and axis-angle rotation in degrees. A single-axis
rotation shows a signed angle. Other rotations show a unit axis followed
by the angle.

## Scrubbing a native sequence

Create a `jacgame.animation.Track` with strictly increasing times and a list
of equally sized vectors. For instance, `Track([0.0, 60.0], [[1.0], [0.0]],
"linear").sample(15.0)` returns `[0.75]`. The default `cubic` mode uses
neighboring keys and their timestamps to interpolate smoothly. Use `step`
for cuts and `rotation` for shortest-arc interpolation of four-component
quaternions. Use `rotation_step` to hold a rotation until the next key.
For authored splines, give a cubic or rotation track `tangents`, one pair
of incoming and outgoing derivatives per key in units per second.
Sampling outside the interval holds the nearest endpoint.

Use **Sequence** for animation and **Playtest** for input replay. Advertise
`time` and `play` in the inspection commands. Return `length` and `time`
in ticks, and one entry per track with `name`, item `id`, `start` and `end`.
A `time` command seeks the animation. A `play` command with value `Sequence`
starts it. Keep a separate clock and preserve the game camera while
scrubbing. When comparing a take, restore both the recorded simulation
`tick` and the animation `time`.

## Playing spatial audio

Import `Mixer` and `Sound` from `jacgame.audio`. Before opening the device,
load mono samples in the range −1 to 1 with `mix.clip(samples, rate)` or use
`mix.load(data)` for the bytes of a WAV, FLAC, MP3 or Ogg Vorbis file. Channels
are averaged to mono. For a standalone program, `embed` from `jaclang.comptime` puts the file in the build.

```jac
import from jacgame.render { FrameGraph }
import from jacgame.camera { Sun }
import from jacgame.deferred { Camera }
import from jacgame.audio { Mixer, Sound }

def play(gpu: FrameGraph, camera: Camera, sun: Sun, data: bytes) {
    mix = Mixer(voices=8);
    try {
        bell = mix.load(data);
        if mix.listen() {
            source = Sound(4.0, 2.0, 6.0, radius=3.0, gain=0.4, room=0.25);
            mix.play(0, bell, source);
            while gpu.poll() {
                mix.x = camera.x;
                mix.y = camera.y;
                mix.z = camera.z;
                mix.yaw = camera.yaw;
                mix.place(0, source);
                gpu.frame(camera.parameters(gpu, sun));
            }
        }
    } finally {
        mix.close();
    }
}
```

The default sample rate is 48 kHz. Only one mixer may open the device.
`listen()` returns false if it cannot open it. Submit controls from one
thread. Each voice has a zero-based slot. Use `repeat=True` for a loop.
`place` keeps the playhead. Gain falls with inverse distance outside the
radius. Set `occlusion` from 0 to 1 to attenuate and filter the source,
`room` from 0 to 1 for reflections and `pitch` from 1/16 to 16 to change
playback speed. Call `stop(slot)` for one voice or `reset()` at a timeline
cut to clear all voices and reflections together.

For offline review, leave the device closed. `mix.render(frames)` advances
the same mixer and returns interleaved left and right f32 samples. Render
regularly as you submit commands. The 4,096-event queue raises an error if full.

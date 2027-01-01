---
description: Heroes, creatures and cameras of a jacgame game - a runner with platform-game jumps, a follow camera, abilities such as a double jump, a dash and a wall leap, striking, creatures that chase, a boss, animation by acts, paths, films and finding a way.
keywords: hero, character, Runner, Follower, follow camera, jump, double jump, dash, wall jump, attack, enemy, boss, metroidvania, platformer, animation, Animator, moves, navigation, crowd, save game
---
# Characters

## A hero

`stage.runner(id)` makes an entity a character that runs and jumps through everything that has a [`Body`](worlds.md#the-ground). It moves as a good platform game does with nothing set: quick to start and stop, a tap hops and a hold leaps, a jump a moment early or late still counts, and it rides what it stands on.

What a runner stands on carries it: a lift, a raft, a turntable, moved by a `Sequence` or by the rules. It stands as still on it as on the ground, however that speeds up, slows or sinks, and a leap takes its speed along.

```jac
import from jacgame.camera { Perspective }
import from jacgame.game { Pad, Rules, Stage }
import from jacgame.runner { Follower, Runner }

obj Walk(Rules) {
    has hero: Runner | None = None,
        camera: Follower = Follower();

    override def begin(stage: Stage) {
        self.hero = stage.runner("hero", radius=0.35, height=1.4);
        self.camera.place(self.hero.at, 0.0);
    }

    override def tick(stage: Stage, pad: Pad) {
        hero = self.hero;
        if hero is None {
            return;
        }
        self.camera.look(pad.look_x * 0.012, pad.look_y * 0.01);
        way = self.camera.ahead(pad.move_x, pad.move_y);
        hero.run(way, 1.0 / 60.0, pad.pressed("jump"), pad.held("jump"));
        stage.place("hero", hero.at, (hero.facing, 0.0, 0.0));
        self.camera.follow(
            stage.world(), hero.at, hero.facing, hero.pace(), 1.0 / 60.0
        );
    }

    override def eye -> Perspective {
        return self.camera.eye();
    }
}
```

| Of a `Runner` | Is |
|---|---|
| `run(wish, dt, jump, held)` | One step. `wish` is where it wants to go, x and z, up to 1 long |
| `leap(rise)` | A jump from anywhere, `rise` metres high or as high as its own |
| `push(velocity, seconds)` | Throws it, and holds it to that speed for so long: a dash, a blow |
| `place(at)` | Puts its feet there, still |
| `at`, `velocity`, `facing`, `pace()` | Its feet, its speed, its yaw in degrees and its speed over the ground |
| `grounded`, `landed`, `leapt`, `air` | Whether it stands, touched down or jumped in this step, and the seconds since it stood |
| `wall` | The way out of a wall it is pressed against in the air, or `None` |
| `floor` | What it stands on. `stage.who(hero.floor)` is the entity's id |
| `speed`, `grip`, `drift` | How fast it runs, and how fast it changes that on the ground and in the air |
| `lane`, `drop()`, `swim(wish, dt)` | [Keeping to a plane, falling through a one-way platform](painting.md#the-hero-and-the-camera), and swimming |
| `jump`, `gravity`, `fall`, `cut` | Metres a held jump rises, and how it comes down. More `gravity` with the same `jump` is snappier |

A `Follower` stays behind it, out of walls, and comes round by itself when nobody steers. Near a wall it slides to the side with more room, and where there is none it rises and looks down: `slip` and `climb` say how much. Set `idle` while nobody holds a key, and it also turns from a wall it faces. `away`, `rise` and `pitch` set the view. `Game(..., grab=True)` gives the mouse to the camera from the first click until **Escape**. The keys `MouseLeft` and `MouseRight` can be bound like any other.

## Abilities

An ability is a word in a set, and one more thing `tick` allows. That is all a world with locked ways needs: a ledge that only a second jump reaches, a gap that only a dash crosses.

<!-- example: not checked: these lines belong in a game's `tick`, whose fields they use -->
```jac
if hero.grounded {
    self.spare = True;
}
if pad.pressed("jump") and not hero.grounded and hero.air > hero.late {
    if hero.wall is not None and "claws" in self.skills {
        (x, _, z) = hero.wall;
        hero.leap();
        hero.push((x * 8.0, hero.velocity[1], z * 8.0), 0.12);
    } elif self.spare and "wings" in self.skills {
        hero.leap();
        self.spare = False;
    }
}
if pad.pressed("dash") and self.spare and "dash" in self.skills {
    turn = math.radians(hero.facing);
    hero.push((math.sin(turn) * 20.0, 0.0, math.cos(turn) * 20.0), 0.18);
    self.spare = False;
}
if hero.wall is not None and "claws" in self.skills and hero.velocity[1] < -3.0 {
    hero.velocity = (hero.velocity[0], -3.0, hero.velocity[2]);
}
```

Show the locked way before the ability, and give the ability beside a place to try it.

## Finding, striking, being hurt

`stage.near(at, reach, "Coin")` is the entities with that component near a point: what is picked up, talked to, struck.

<!-- example: not checked: these lines belong in a game's `tick`, whose fields they use -->
```jac
if pad.pressed("strike") {
    stage.perform("hero").cue("strike");
    turn = math.radians(hero.facing);
    ahead = (hero.at[0] + math.sin(turn), hero.at[1] + 0.5, hero.at[2] + math.cos(turn));
    for foe in stage.near(ahead, 1.4, "Foe") {
        self.wound(stage, foe.id);
    }
}
```

Give the hero about a second after a blow in which nothing hurts it. Answer each blow at once with a sound, a `stage.puff` of particles, a `push` and a flash (`stage.paint`).

## Creatures

**A creature needs no code.** [A `.mind` file](story.md#how-a-creature-behaves) says what it does and what makes it do something else: wander, notice, chase, charge, flee. Write one in code when it has phases and moves of its own, as a boss has.

In code a creature is a runner too, so it has weight and does not walk through walls. The rules give it a `wish`: toward the hero when it is near, else round its own place. The starter's `roam` is one in twenty lines. For one that must go round walls to reach the hero, take the next point of [a route](#finding-a-way).

**A boss is a creature with a list of moves.** Keep the move it is in and the seconds left, choose the next when that runs out, and show each move before it hurts: half a second of drawing back, then the leap. Let it take a few blows, then change its moves.

```jac
import random;

obj Boss {
    has health: int = 12,
        move: str = "rest",
        left: float = 1.0,
        dice: random.Random = random.Random(1);

    def tick(dt: float) {
        self.left -= dt;
        if self.left > 0.0 {
            return;
        }
        angry = self.health < 6;
        after = {
            "rest": ["draw back", "roar"],
            "draw back": ["leap"],
            "leap": ["rest"],
            "roar": ["rest"],
        };
        self.move = self.dice.choice(after[self.move]);
        self.left = {
            "rest": 0.5 if angry else 1.2,
            "draw back": 0.45,
            "leap": 0.8,
            "roar": 1.0,
        }[self.move];
    }
}
```

## A place to rest, and saving

`stage.saved` is what the last visit kept, and `stage.keep(values)` keeps it anew: a dictionary of numbers, words, lists and dictionaries. It is a file on a desktop and the browser's own storage in a page. On exojac.app it is kept with the player's account, so it follows them to another browser. Before they sign in it stays in their browser, and it moves to their account when they do. A save holds at most 256 KiB. Read it in `begin`. Keep it when something worth keeping happens: an ability, a bench.

<!-- example: not checked: these lines are from the starter's rules -->
```jac
self.skills = {str(one) for one in stage.saved.get("skills", [])};
stage.keep({"skills": sorted(self.skills), "home": self.home});
```

A replay reads what its run began with, and writes nothing.

### Leaderboards

`stage.post_score(board, value)` puts a score on a leaderboard of the game's page on
[exojac.app](../toolchain/community.md#saves-and-leaderboards). The page keeps each player's best,
the highest number first, for up to eight boards. For a time, where less is better, post how much
was left of a limit. Anywhere else the game runs, nothing is posted.

<!-- example: not checked: this line is from a game's rules -->
```jac
stage.post_score("Most stars", float(self.stars));
```

A score is what the game says it is. The page can't tell a real one from one a player made up, so
don't give anything of value for it.

## Animation

A model with a skeleton moves when its entity has an `Animator`. With `clip` it repeats that clip,
and with neither field set its first one. With `moves` it plays the acts of a file, `assets/hero.moves`:

```toml
format = 1
start = "walk"
feet = ["LeftFoot", "RightFoot"]
hips = "Hips"

[[act]]
name = "walk"
by = "speed"
clips = [["Idle", 0.0], ["Walk", 2.0], ["Run", 6.0]]

[[act]]
name = "jump"
clip = "Jump"
loop = false

[[turn]]
to = "jump"
when = "jump"
fade = 0.1

[[turn]]
from = "jump"
to = "walk"
when = "done and speed < 9"
```

An act plays one clip, or blends several by a value of the game's. A turn goes from one act to another
when what it says holds. With no `from` it goes from any act. `when` joins its terms with `and`: a cue, `not` a value, a value compared
with a number, or `done`, the end of an act that does not loop. A rule sets the values:

<!-- example: not checked: these lines belong in a game's `tick`, whose fields they use -->
```jac
hero = stage.perform("hero");
hero.values["speed"] = self.speed;
if pad.pressed("jump") {
    hero.cue("jump");
}
hero.gaze = Gaze("Head", self.friend);
hero.goals["RightHand"] = Goal(self.lever, weight=0.8);
hero.floor = lambda (x: float, z: float) -> float { return self.land.height(x, z); };
```

| Of a `jacgame.poses.Performer` | Does |
|---|---|
| `values` | The numbers that `by` and `when` read |
| `cue(name)` | Says something once, for a turn to take |
| `goals` | Bends the two joints above a joint so that it reaches a `Goal`: a hand to a lever. `pole` is where the elbow or knee points |
| `gaze` | Turns a joint to look at a point, up to `limit` radians |
| `floor` | The height of the ground at x and z. The `feet` of the moves file stand on it and the `hips` follow |
| `stride` | How far an act that travels went in this step |
| `over` | Another performer for a joint and all under it: arms that wave while the legs walk |

### Clips of its own

A model made in another tool has the clips it came with. `assets/hero.clips` beside `hero.glb` gives it more, without touching the model: new ones, a piece of one, another model's, or one changed a little. Its rows are the `[[clip]]` of [a sculpted character](sculpting.md#a-character), and Studio's [**Animate**](../toolchain/code.md#making-things-by-hand) writes them.

```toml
format = 1

[[clip]]
name = "wave"
seconds = 1.2

[clip.turn]
arm_r = [[0.0, 0.0, 0.0, 0.0], [0.3, 0.0, 0.0, 130.0, "out"], [0.9, 0.0, 0.0, 110.0], [1.2, 0.0, 0.0, 0.0]]

[[clip]]
name = "short walk"
from = "Walk"
start = 0.2
stop = 0.9
pace = 1.2

[[clip]]
name = "dance"
from = "dancer:Dance"
joints = { Hips = "pelvis" }
marks.clap = [0.5, 1.0]
```

| Of a clip | Is |
|---|---|
| `turn`, `move`, `size` | Keys of a joint: the second, the values, and if it says, a word for how it goes on from there |
| that word | `smooth`, a flowing way through the keys, unless it says; `linear`; `in`, slow at first; `out`, slow at last; `both`; or `hold` until the next. `ease` is the one of a whole clip |
| `from` | The clip it begins with: the model's own, or `model:Clip` of another model, whose joints are matched by name. `joints` pairs those that differ. Keys of its own lie over it |
| `start`, `stop`, `pace` | The part of that clip it takes, and how many times as fast |
| `marks` | [What happens](painting.md#what-happens-at-a-frame) at a second: a step, a blow |
| `loop` | `false` stops at its end |

A scarf, hair, ears and loose fur follow by themselves. Name their joints in the moves file:

```toml
[[loose]]
joint = "scarf"
ahead = [0.0, -0.8, -0.5]
long = 0.25
stiff = 60.0
damp = 6.0
limit = 80.0
weight = 0.5
side = [0.0, 0.0, -1.0]
```

`ahead` is the way the joint points at rest and `long` how far its tip is, in metres. The tip is drawn
back to its place by `stiff`, up to 3000, and held back by `damp`, up to 60, so that a run makes it
stream and a stop makes it swing. It turns `limit` degrees at most. `weight` is how much it falls, 0 to 1,
and `side` a way out of the body that it stays on. A chain, such as a long scarf, is a joint for each part,
from the root out. It works on top of the clips: turn the joint in them only for a pose it should come back to.

A clip moves the joints, and the rules move the entity at the speed the clip was made for. For a clip
that itself goes somewhere, a roll or a climb, name the joint that carries the body in the moves file, `root = "Hips"`, and
give the act `travel = true`. The entity then goes over the ground, and turns, as that joint does, and the
pose stays over it. Height is left in the pose. A rule that moves its character through the world with a
`Character` or `stage.place` takes the same movement from the performer: `stride` is a `Transform`, this step's way from where
the entity stood.

## Paths

A `Sequence` carries its entity through keys: a lift, a door, a camera. Each key is ten numbers:
its second, then the position, turn and size there, as the entity's own are written. What is under the entity
goes along. It starts by itself unless `auto` is `false`, and `stage.play(id)` starts it then. `loop`
begins again after the last key. In Studio the [timeline](../toolchain/code.md#a-sequence-or-a-film) sets the keys.

`eases` says how it goes on from each key, one word for each:

| `eases` | From that key to the next |
|---|---|
| `smooth` | Through both without a corner. A key with no word is this |
| `linear` | At one speed |
| `in`, `out`, `both` | Starting slowly, stopping slowly, or both |
| `hold` | Stays, and jumps to the next at its second |

## Films

A `Lens` makes its entity a camera. A `Shots` cuts from one to the next: `cuts` is the second each shot
begins at and `cameras` the entity it is seen from. A camera moves if it has a `Sequence`. `tracks` are
what else keeps the film's time: a door that opens in it, a boat that passes.

```toml
[[entity]]
id = "wide"
name = "Wide"
at = [0.0, 6.0, -14.0]
turn = [0.0, 15.0, 0.0]

[entity.Lens]
fov = 40.0

[[entity]]
id = "opening"
name = "Opening"

[entity.Shots]
cuts = [0.0, 3.5]
cameras = ["wide", "close"]
tracks = ["door"]
```

A rule plays it with `stage.play("opening")` and returns `stage.view("opening")` from `eye` while
`stage.playing("opening")`. It ends when the last of its tracks does, or at `length`.

## Finding a way

`jacgame.navigation` finds ways through a level of floors, stairs and bridges. A `NavMesh` is made
once from triangles, for a `Build`: how wide and tall the walker is, and how high a step and how
steep a slope it takes.

```jac
import from jacgame.game { Stage }
import from jacgame.navigation { Build, Crowd, NavMesh }

obj Guards {
    has ways: NavMesh,
        crowd: Crowd,
        keys: dict[str, int] = {};

    def tick(stage: Stage, dt: float) {
        self.crowd.tick(dt);
        for (id, key) in self.keys.items() {
            stage.place(id, self.crowd.read(key).at);
        }
    }
}

def guards(stage: Stage, ids: list[str], post: tuple[float, float, float]) -> Guards {
    (points, corners) = stage.solid(ids);
    ways = NavMesh(points, corners, Build(radius=0.4, height=1.8, climb=0.4));
    crowd = Crowd(ways, capacity=len(ids));
    made = Guards(ways, crowd);
    for id in ids {
        made.keys[id] = crowd.add(stage.actors[id].at, speed=3.0);
        crowd.send(made.keys[id], post);
    }
    return made;
}
```

| Of a `NavMesh` | Is |
|---|---|
| `route(start, goal)` | A `Route`: its `points`, and whether it is `whole` or ends as near as one can come |
| `nearest(at)` | The point to stand on nearest to a place, or `None` |
| `sight(start, goal)` | How far a straight walk gets, and whether it arrives |
| `wander(around, radius, seed)` | A place that can be reached near another. One seed gives one place |
| `block(at, half, yaw)`, `unblock(key)` | Closes a box of the way, as a shut door does, and opens it. Only the tiles it touches are made again |
| `link(start, goal, both)` | Joins two places that no floor joins: a ladder, a jump |

A `Crowd` moves many walkers round each other. `send(key, goal)` gives one a goal, `steer(key, velocity)` a direction,
`halt(key)` stops it, and `read(key)` says where it is, how fast it goes, how far it has `left` and
whether it is `lost`. Advance it by the game's step in `tick`, and a rewind gives the same walk. Make the mesh and
the crowd in `begin`, and call `close()` on those they replace.

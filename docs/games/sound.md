---
description: Music, ambience and sounds for a game, written as text in .tune files - instruments, notes, chords, drums, wind and surf, a score that changes from place to place, sounds at a place, and jingles.
keywords: music, tune, song, melody, soundtrack, ambience, sound effect, jingle, instrument, notes, wind, birds
---
# Music and sound

A `.tune` file in the [assets](index.md#assets) is music written as text: instruments the engine makes, and the notes they play. It needs no recording and no other tool. `assets/theme.tune` is the sound `theme`, as `assets/theme.ogg` would be, so the score, a `Speaker`, `stage.sound` and Studio take it in the same way. Save the file and the game plays it, with no code to compile.

```toml
format = 1
tempo = 92

[[voice]]
name = "harp"
wave = "pluck"
notes = "c4:0.5 g4:0.5 e5 | a3:0.5 e4:0.5 c5"

[[voice]]
name = "song"
wave = "flute"
volume = 0.35
notes = "e5:1.5 d5:0.5 | c5:2 | .:2 | g5:2"
```

## Notes

The notes of a voice are words, played one after another:

| Word | What it plays |
|---|---|
| `e5` | The E of the fifth octave, for one beat. A letter from `a` to `g`, then `#` or `b`, then the octave: `f#4`, `bb3` |
| `e5:2`, `e5:0.5` | For two beats, for half of one |
| `e` | In the voice's `octave`, which is 4 |
| `.` , `.:3` | Nothing, for one beat, for three |
| `c4+e4+g4:4` | A chord |
| `e7>a7:0.2` | A slide from one note to another, as a bird's call or a laugh has |
| `x` | A beat of a drum, or of `noise` |
| `e5:2@0.6` | Softer than the voice's `volume`, by that much. `@1.3` is louder |
| `\|` | Nothing: a bar line, to read by |

`notes` may be a list of such texts, which are played together. That is how one voice holds a long note under a melody of its own:

```toml
notes = ["e5 g5 a5 g5", "c4:4"]
```

**A voice shorter than the longest one is played again** until the tune ends, so a drum pattern or a bass line is written once. What still rings at the end rings on over the beginning: a tune has no seam. `beats` at the top of the file sets how many beats that is, for a tune that ends in silence or one still being written.

## Voices

| `wave` | |
|---|---|
| `pluck`, `bell`, `marimba` | Struck and dying away: a harp, a glockenspiel, wood |
| `flute`, `pad` | Held: a melody, and slow chords beneath it |
| `bass`, `sine`, `triangle`, `square`, `saw` | A bass, and plain tones |
| `kick`, `snare`, `hat` | Drums, which play `x` |
| `noise` | Wind, surf, a waterfall, fire |

| Field | |
|---|---|
| `volume` | From 0 to 1. A melody at 0.35, a bass at 0.4 and chords at 0.25 sit well together |
| `octave` | Of the notes that name none |
| `attack`, `release` | Seconds to come in and to die away |
| `bright` | Lets through what is below so many hertz: 900 is soft, 3000 is clear |
| `sway` | Swells and falls away once in so many seconds, as surf and wind do |
| `echo` | How much comes back. The file has one too, for all its voices |
| `mute` | `true` leaves the voice out |

The file has `tempo`, in beats a minute, and `gain`. It goes on for four minutes at most. Thirty seconds of five voices take about a second to perform, once: it is done beside the game, and kept.

## A score

<!-- example: not checked: this line belongs in a game's `begin` or `tick`, whose stage it uses -->
```jac
stage.music("vale", 0.4);
```

That goes on until another tune is asked for, and the two fade into each other over `fade` seconds, which is 2. `stage.music("")` fades to silence. Ask every step if that is simplest: the same name again changes nothing.

**Give each place its own.** Two kingdoms with one song are one kingdom. Keep a motif of three or four notes through all of them, and change what is around it:

| For | Key and chords | Tempo | Voices |
|---|---|---|---|
| A sunny meadow | C: `c e g`, `a c e`, `f a c`, `g b d` | 90 to 110 | `pluck`, `flute`, `pad` |
| A desert | D with `eb` and `f#`: `d f# a`, `eb g bb` | 80 | `flute`, `marimba`, `hat` |
| Snow | E minor: `e g b`, `c e g`, `d f# a` | 70 | `bell`, `pad` |
| A dark wood, a cave | A minor, few notes, long rests | 60 | `pad`, `bell`, `noise` |
| A boss | C minor, a bass that repeats | 140 | `saw`, `bass`, `kick`, `snare`, `hat` |

Write eight bars or more: a tune of four is tiring by its tenth time round. Leave rests in the melody. Bring in another voice as a fight begins, by a second file with the same tempo.

## The sound of a place

A `Speaker` in the [scene](scene.md) goes on where it stands, and fades beyond its `radius`:

```toml
[entity.Speaker]
sound = "shore"
volume = 0.6
radius = 25.0
```

```toml
# assets/shore.tune: surf, and a bird now and then
format = 1
tempo = 60
echo = 0

[[voice]]
wave = "noise"
bright = 900
sway = 7
notes = "x:28"

[[voice]]
wave = "sine"
volume = 0.05
echo = 0.4
notes = ".:9 e7>a7:0.12 .:0.1 e7>a7:0.12 .:18.66"
```

`bright = 300` with `sway = 11` is wind over a plain, `bright = 2500` without `sway` a waterfall, and `pluck` with many short high notes a stream.

## Sounds of what happens

`stage.sound("moon", hero.at)` plays a sound of the assets once. A moment that matters deserves a tune of its own: three to six notes that rise for something found, that fall for a heart lost.

```toml
# assets/moon.tune
format = 1
tempo = 170
echo = 0.35

[[voice]]
wave = "bell"
notes = "g5:0.5 c6:0.5 e6:0.5 g6:2.5"
```

For a step, a jump and a hit, [`stage.tone`](index.md#a-game-jacgamegame) is enough. Vary its pitch a little each time.

A sound that slides or snaps is a tune too, at a high `tempo`. A laser is `a7>a3:1.2` on a `saw`, a jump `d4>a5:0.9` on a `square`, a coin `b5:0.4 e6:1.6`, a blast a `noise` with `bright = 1400`, `attack = 0` and a long `release` under one beat of a `kick`. Studio's **New…** has these and others to begin from.

## How loud each kind is

A `.mixer` puts the sounds of a game in groups and says how loud each group is:

```toml
# assets/mixer.mixer
format = 1

[[bus]]
name = "music"
sounds = ["music*", "theme"]
volume = 0.8
value = "music"

[[bus]]
name = "sounds"
sounds = ["*"]
value = "sounds"
```

A sound is in the first group one of whose `sounds` fits its name, where `*` stands for anything. `volume` goes from 0 to 4 and `mute = true` silences the group. **`value` names a value of the game that it is multiplied by,** so a [slider](screens.md) with `value = "music"` on a settings screen is all that a volume control takes. Until something sets that value the group is as loud as it says.

**Look at it and hear it in Studio:** open a tune in **Assets**, and press **Space**. **Compose** [writes it on a roll](../toolchain/code.md#making-things-by-hand), and **Record a sound…** takes one from the microphone. A mistake in the file leaves the last good version playing, and says what is wrong.

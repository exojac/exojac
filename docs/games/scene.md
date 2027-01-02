---
description: The .scene file of a jacgame game - entities, components of your own, the types of their fields, editing it from code, and drawing it without a Level.
keywords: scene, .scene, entity, schema, Inspect
---
# The scene file

Keep what people place in a data file and what it does in Jac. A `.scene` file lists
entities in order. Each has an ID that never changes, a name, a parent, a place
(`at` in metres, `turn` as yaw, pitch and roll in degrees, `size` as a scale) and
its components. This is `lane.scene`:

```toml
format = 1

[[entity]]
id = "lane"
name = "Practice lane"

[[entity]]
id = "lamp"
name = "Harbor lamp"
parent = "lane"
at = [0.0, 3.0, 0.0]

[entity.Lamp]
power = 2.0
sway = 0.5
```

A component is a node that extends `Component`. Its fields are what the file holds and
what Studio shows, with each field's `sem` as its help. A field is a number, a
Boolean, a string, a triple, a list of numbers, an `EntityRef`, or the name of an asset: a `MeshRef`, `MaterialRef`, `ImageRef`,
`PanoramaRef`, `SoundRef`, `MovesRef`, `SheetRef`, `PuppetRef` or `SceneRef`. Studio offers the names there are. For a triple that is a
color, name it in `schema[Lamp](["glow"])`, and Studio shows a swatch.
`Inspect` asks a component to check itself and `Step` advances it by one tick:

```jac
import from jacgame.scene { Component, Inspect, schema }
import from jacgame.scenefile { open_scene }
import from jacgame.layout { Layout }
import from jacgame.behavior { Run, Step }
import from jacgame.editor { Editor }

node Lamp(Component) {
    has power: float = 1.0,
        sway: float = 0.0;

    can verify with Inspect entry {
        if self.power < 0.0 {
            visitor.flag("Lamp.power", "cannot be negative");
        }
    }

    can swing with Step entry {
        lean = visitor.recall("lean", 0.0) + self.sway;
        visitor.keep("lean", lean);
        visitor.pose(visitor.entity.at, (0.0, 0.0, lean));
    }
}

sem Lamp.power = "Light output in watts.";

with entry {
    scene = open_scene("lane.scene", [schema[Lamp]()]);
    layout = Layout(scene);
    run = Run(scene, layout);
    run.step();
    layout.update();
    print(layout.matrix("lamp")[1]);
    editor = Editor(scene, "lane.scene");
    editor.command(
        "edit",
        {
            "label": "Raise the lamp",
            "items": [
                {"op": "set", "entity": "lamp", "field": "at", "value": [0, 4, 0]},
            ],
        },
    );
    run.step();
    layout.update();
    print(layout.matrix("lamp")[7], scene.unsaved(), scene.undo());
}
```

- Every change is an operation in `scene.edit`, or a Studio command through `Editor`.
  Each has an exact inverse, so undoing a removal gives back the same file. An edit
  made on an earlier revision starts a branch and keeps the one it leaves.
- `Layout` composes the placements into a flat array and refreshes only what an edit or
  the run moved. The frame loop reads that array and never walks the graph.
- `Run` keeps what play changes apart from the authored scene. After an edit, call
  `run.replay(frames, tick)` to see the same input against the new scene.
- A file with an unknown component or field, or a value of the wrong form, is refused
  with the entity and field named. `scene.problems()` lists what the components report.
- Saving writes the whole file in one fixed form, so a comment in a file edited by hand
  is lost at the first save. It writes the fields that differ from what the component declares, and a field
  left out has the declared value.

To draw the scene, give entities the `Model` component of `jacgame.cast`. Store each mesh a
`Model` may name with `objects.shape(name, mesh)` and make a `Cast(scene, layout, objects)`. Each
entity is then the object of its id. An entity with a `Light` is a lamp of its id, with `Particles` an
emitter and with a `Decal` a stamp. Give `Cast` a `jacgame.library.Library(folder)` for the materials
and models of an [assets folder](index.md#assets). `cast.stock()` gives the schemas of
[every component of the engine](index.md#what-an-entity-can-be). After each edit call `cast.sync()`, and call
`gpu.place(objects)` each frame. Add `cast.known` to the editor's checks to refuse an edit that
names a mesh the build does not have.

A `Level` does all of this for
a `Game`.

# Hand detail: notes for AI agents

A Blender effect that adds nails, knuckle folds, palm lines, tendons and veins to human hands as real shape. `README.md` explains it to people.

**Read the [shared guide](https://github.com/StoryUniverseStudio/asset-format/blob/main/AGENT_GUIDE.md) first.** It covers getting, linking, changing and releasing any of our assets. This file covers only what is special about this one.

## Files

| File | What it is |
|---|---|
| `Hand detail.blend` | The node group `Hand detail` |
| `asset.json` | The version, every setting with its limits, and what it needs |

## Use it from Python

Run this from the repository folder. `human-body` and `nail` have to be beside it.

```python
import bpy

def load(path, *names):   # links node groups, objects or materials by name
    with bpy.data.libraries.load(path, link=True, relative=False) as (src, dst):
        for kind, name in names: setattr(dst, kind, [name])
    return [getattr(dst, kind)[0] for kind, name in names]

def put(obj, group, **settings):   # adds the group as a modifier and changes settings
    mod = obj.modifiers.new(group.name, "NODES"); mod.node_group = group
    ids = {s.name: s.identifier for s in group.interface.items_tree if s.item_type == "SOCKET" and s.in_out == "INPUT"}
    for name, value in settings.items(): getattr(mod.properties.inputs, ids[name.replace("_", " ")]).value = value
    return mod

group, model = load("../human-body/Human body.blend", ("node_groups", "Human body"), ("objects", "Human body"))
body = bpy.data.objects.new("Body", model.data); bpy.context.scene.collection.objects.link(body)
put(body, group)

nail, = load("../nail/Nail.blend", ("materials", "Nail"))
group, = load("Hand detail.blend", ("node_groups", "Hand detail"))
put(body, group, Age=60.0, Nail=nail)
```

## What to rely on

- **It goes on the same object as Human body,** after it and after [Face detail](https://github.com/StoryUniverseStudio/face-detail), because it reads the `rest` attribute and adds to theirs.
- **It only moves the hands.** The rest of the skin stays exactly where it was.
- **It writes** `nail`, `nail end`, `nail moon` and `nail across`, which [Nail](https://github.com/StoryUniverseStudio/nail) reads, and `pale` for the palms. It adds to `cavity` and `flush`. [Skin](https://github.com/StoryUniverseStudio/skin) reads all three.
- **Bend the skin after it,** as Human figure does.

## Change it

The script is `hand-detail/make.py` in [Asset authoring](https://github.com/StoryUniverseStudio/asset-authoring) and the shapes are in `human/digits.py`, and `human/README.md` there says what it needs. Change it there, make the Blender file again with its `build.py`, then follow the shared guide. Keep setting, attribute and material names the same, because [Human figure](https://github.com/StoryUniverseStudio/human-figure) depends on them.

# Hand detail

A Blender effect that adds nails, knuckle folds, palm lines, tendons and veins to human hands as real shape.

![The back of a hand at 8, 30 and 80, and a palm at 30](images/preview.jpg)

- **Real shape,** so it holds up in close-ups and in any light
- **Nails** with edges, moons and a length you can set
- **Grows with age,** from smooth to folded, with tendons and veins that stand out
- **CC0:** free for anything, with no credit needed

## How to use it

Add the **Hand detail** node group from `Hand detail.blend` below the [Human body](https://github.com/StoryUniverseStudio/human-body) modifier, and give both the same Age. Put the [Nail](https://github.com/StoryUniverseStudio/nail) material in its Nail setting. It does nothing without a Human body.

Made and tested in Blender 5.3 with Cycles. Older versions haven't been tested. It's one part of [Human figure](https://github.com/StoryUniverseStudio/human-figure), which puts them all together.

## Settings

| Setting | What it does | Range |
|---|---|---|
| Age | In years. Folds, tendons and veins grow with it | 0 to 100 |
| Folds | Over the joints and across the palm | 0 to 2 |
| Tendons |  | 0 to 2 |
| Veins |  | 0 to 2 |
| Nail length | Past the end of the finger | 0 to 12 mm |
| Seed | Different lines for each person | 0 to 1000 |
| Nail | The material of the nails |  |
| Detail | Hero for close-ups, Standard for a few metres away, Background for filling a scene | Hero, Standard, Background |

## Limits

- Its places are measured for Human body, so it doesn't fit other meshes.
- Folds don't deepen when a joint bends.
- Hero is slow with the whole body, at about 10 seconds for each change. Work in Standard.

## Where it comes from

It was made by eye, from general knowledge of hands.

Notes for AI agents are in [AGENTS.md](AGENTS.md). The version and other details are in [asset.json](asset.json), in a [format](https://github.com/StoryUniverseStudio/asset-format) that programs can read.

## Textures

None. Nothing here uses any image files.

## Made with AI assistance

This was made with AI assistance, using **Claude Opus 5.6** by [Anthropic](https://www.anthropic.com/) (model ID `claude-opus-5-6`) in [Claude Code](https://claude.com/claude-code).

- **What the AI did:** wrote the Python that makes the file, rendered the pictures and wrote this readme.
- **What a person did:** directed the work, set the quality target and reviewed the results.

## Licence

[CC0 1.0 Universal](https://creativecommons.org/publicdomain/zero/1.0/). You can copy, change and use this for anything, including commercial work, without asking or giving credit. The full text is in [LICENSE](LICENSE).

## Versions

- **1.0.0:** first version

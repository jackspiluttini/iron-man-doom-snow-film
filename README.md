# Iron Man x Doctor Doom: a two-shot snow film in Blender and Houdini

A 20-second film (490 frames, 1920x804, 24 fps), directed by Edward and built in one long conversation with Claude Opus 5.6. No AI video model was used: it is all real 3D, simulated in Houdini, rendered in Blender, graded in After Effects.

Shared so people can open it up and learn how it was made. `CLAUDE.md` tells the whole story, including what went wrong.

## Open it

The Blender files are several gigabytes, so they are not stored on this page. **Download link: coming soon.**

1. You need **Blender 5.0 or newer** and about 12 GB of free space.
2. Download the package and unzip all of it, not just the `.blend`.
3. Open `Shot_1/IronMan_Shot1_Landing.blend` or `Shot_2/IronMan_Shot2_Reveal.blend`.

Keep each `caches` folder next to its `.blend`. The textures are packed inside the `.blend`; the simulations load from `caches`.

| | Shot 1: the landing | Shot 2: the reveal |
|---|---|---|
| Frames | 1-298 | 299-490 |
| Simulated | landing snow, powder, thrusters, ship fire, cape, flag, tent, snow on him | main ship fire, smoke columns, cape, tent, snow on him |
| Renderer | Cycles | Cycles |

- The scenes are heavy. Stay in Solid view while you look around.
- To render a quick still, lower the resolution to 25% and the samples to 16.
- The volumetric fog is the slowest part. Hide the `Volumetric_Fog` collection for fast tests.

## What is different from the film

- Smoke, fire, powder and spray are stored at half resolution, so the download is a fraction of the original 32 GB. They look slightly softer up close.
- Hidden leftovers that never appear in the film were removed.
- The After Effects grade and the sound are not included.

## Please do not reuse this

This is here to learn from. **Do not reuse the scene, the models, the textures or the simulations in other work, and do not sell or re-upload them.** Most of the models belong to other people, listed below, and their own licenses always apply. To use one, get it from its author.

The license for the original parts of this project (scene, animation, cape, simulations) has not been decided yet. Until it is, all rights are reserved.

Iron Man and Doctor Doom belong to Marvel. This is an unofficial fan project, not connected to or approved by Marvel or Disney.

## Credits

| Asset | Author | Source | License |
|---|---|---|---|
| [Iron-Man Mark 85 \| Rigged](https://sketchfab.com/3d-models/iron-man-mark-85-rigged-dde1085c464d4f8da259fe6669ae4dd2) (recolored, animation and cape added) | 9A Films / Nihar Arora | Sketchfab | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Drop Ship or light attack, mars defense force | marsmotion | Fab | CC BY |
| Sci-fi shuttle, Hervarar Dropship, Spaceship 4 | *to confirm* | Fab | CC BY |
| Arctic Military Soldier | PKO Studio | Fab | *to confirm* |
| FSB Operator | SpatialNeglect | Fab | *to confirm* |
| M4 rifle, hard case, ammo boxes | *to confirm* | Fab | *to confirm* |
| Snow, ice, cliff, rock, trench and sandbag scans | Quixel Megascans | Fab | Fab Standard License |
| Rough linen and hessian fabric | Poly Haven | polyhaven.com | CC0 |
| Mountain heights (Teton Range) | USGS | usgs.gov | *to confirm* |

The ships and soldiers were changed for the film: posed, dirtied, damaged and covered in snow.

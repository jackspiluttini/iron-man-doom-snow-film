# Iron Man x Doctor Doom: a two-shot snow film in Blender and Houdini

A 20-second film (490 frames, 1920x804, 24 fps), directed by Jack Spiluttini and built in one long conversation with Claude Opus 5.6. No AI video model was used: it is all real 3D, simulated in Houdini, rendered in Blender, graded in After Effects.

Shared so people can open it up and learn how it was made. [`CLAUDE.md`](CLAUDE.md) tells the whole story, including what went wrong.

## How to open the scenes

**You need** [Blender 5.0 or newer](https://www.blender.org/download/) and about 15 GB of free space. A graphics card with 8 GB of memory was used to make it.

1. Go to [**Releases**](https://github.com/edwardrich405-collab/iron-man-doom-snow-film/releases/latest) and download **every part** of the shot you want.
2. Unzip all the parts into the same folder. They merge into one folder called `IronMan_Snow_Film`.
3. In Blender, choose **File > Open** and pick:
   - `Shot_1/IronMan_Shot1_Landing.blend` for the landing (frames 1-298)
   - `Shot_2/IronMan_Shot2_Reveal.blend` for the reveal (frames 299-490)
4. Press **Numpad 0** to look through the film camera, then drag the timeline.
5. Stay in **Solid** view while you explore. The scenes are heavy.

**To render a picture:** turn on your graphics card under *Edit > Preferences > System*, go to a frame, and press **F12**. For a quick test, set the resolution to 25% and the samples to 16.

**If something goes wrong**

| Problem | Fix |
|---|---|
| Smoke, fire, snow or the cape is missing | The `caches` folder must sit right next to the `.blend`. Check that you unzipped every part |
| Blender is slow or runs out of memory | Stay in Solid view and close other programs |
| Rendering takes forever | The fog is the slowest part. Turn off the `Volumetric_Fog` collection for tests |

**What is different from the film:** smoke, fire, powder and spray are stored at half resolution, because the originals are 32 GB. Leftovers that were hidden from the render were removed. The After Effects grade and the sound are not included.

## Assets and credits

**This project contains Quixel Megascans assets from Fab, and models by the artists below.** Thank you to all of them.

| Asset | Author | Source | License |
|---|---|---|---|
| Snow, ice, cliff, rock, shrub, trench, sandbag, crate and blood scans | **Quixel Megascans** | [Fab](https://www.fab.com/sellers/Quixel%20Megascans) | Fab Standard License |
| [Iron-Man Mark 85 \| Rigged](https://sketchfab.com/3d-models/iron-man-mark-85-rigged-dde1085c464d4f8da259fe6669ae4dd2) | 9A Films / Nihar Arora | Sketchfab | [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) |
| Hervarar Dropship | cybeck | Fab | CC BY |
| Sci-fi shuttle | gazda.hrco | Fab | CC BY |
| Drop Ship or light attack, mars defense force | marsmotion | Fab | CC BY |
| FSB Operator | SpatialNeglect | Fab | CC BY |
| Arctic Military Soldier | PKO Studio | Fab | Fab Standard License |
| FREE M4 Assault Rifle | EmKay | Fab | Fab Standard License |
| Military Hard Case | Alpen wolf | Fab | Fab Standard License |
| Military Ammo Box | Sindre | Fab | Fab Standard License |
| Rough linen and hessian fabric | Poly Haven | [polyhaven.com](https://polyhaven.com) | CC0 |
| Teton Range heights | USGS | usgs.gov | Public data |

The models were changed for the film: recolored, posed, damaged, dirtied and covered in snow.

**Please respect their work**

- Do not sell or re-upload any of these assets, or pass them off as your own. They stay under their authors' licenses. If you want one for your own work, get it from its author; they were all free when this was made.
- Do not reuse the scene itself (layout, animation, cape, simulations) in other work. Open it, take it apart, learn from it.

Iron Man and Doctor Doom belong to Marvel. This is an unofficial fan project, not connected to or approved by Marvel or Disney.

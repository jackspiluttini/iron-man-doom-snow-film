# CLAUDE.md: how this film was made

Context for anyone, or any Claude session, continuing or studying this project. It condenses one conversation between Jack Spiluttini (director) and Claude Opus 5.6 (building), 21-23 December 2026: about 170 messages from Jack and over 3,000 actions from Claude.

## The film

Iron Man merged with Doctor Doom: black and gold armor under a torn, hooded cape.

- **Shot 1, frames 1-298.** He flies in through a blizzard, cuts his jets, brakes, hovers in front of the sun, drops and lands among fallen soldiers.
- **Shot 2, frames 299-490.** Over his shoulder, he stands up. The camera rises through a torn tent and reveals a valley with a crashed, burning ship.

1920x804, 24 fps, 490 frames. Blender 5.0 (Cycles), Houdini 21 for simulations, After Effects for the grade and the breakdown video.

## How the work went

1. **A rigged model and a landing.** The first animation had backwards arms and gaps in the armor. It was rebuilt so the metal never bends.
2. **Desert, then snow.** The first set was a desert. Jack stopped it: snow would be cooler. The desert was dropped.
3. **A war landscape.** Shot 2 took the most rounds. It had no sense of scale until it was rebuilt at true size under a real mountain range, with forest as a ruler. Later it was made much simpler: him, the tent, and one grey ship as the focal point.
4. **The flight.** Animated on its own first, from physics: flat flight, all jets off, palms as the brake, boots relight, hover, drop.
5. **The cape.** Designed in its own file, then cloth-simulated in the same wind as everything else.
6. **Fire, smoke and snow.** Re-simulated several times. The first fires looked "like a game asset"; the ship fire was redone as something that had been burning for a long time.
7. **Final look.** Seven notes, a render of 490 frames at 1080p, then a grade in After Effects.
8. **Breakdown and sound.** A 79-second breakdown video, and a soundtrack generated entirely in code from the scene's own motion data.

## Direction that shaped it

- A polished, heavy, heroic look. Rule of thirds.
- One sun only. Lights may be cheated, but never add a second sun. Blue sky, no yellow light.
- One shared wind. Smoke, snow, cape, flag and tent all follow it.
- Big, distant fire moves slowly. Speed kills scale.
- One operator behind the camera: a steady hold, a slight human wobble, a shake on impact.
- Fix one thing at a time. Approve stills before rendering anything that moves.

## How the scenes are organized

| Collection | What it holds |
|---|---|
| `IronMan`, `Hooded_Cape`, `IronMan_Thrusters`, `Thruster_FX` | the hero |
| `Snow_Environment` and the `Snow_*` collections | ground, cliffs, rocks, falling snow |
| `Snow_Impact_Sim` | the landing: grains, powder, spray, chunks (shot 1) |
| `Battlefield`, `Fallen_Soldiers`, `Weapons_Kit`, `War_Debris` | the aftermath |
| `Burning_Ship` (shot 1), `Crashed_Ships` and `Fire_Smoke` (shot 2) | the ships and their fires |
| `Frame_Shelter`, `Surrender_Flag` | the torn tent and the flag |
| `Volumetric_Fog` | the fog |
| `SRC_*` | hidden source pieces that get scattered. Do not delete them |

Key frames in shot 1: jets off about 74, brake about 99, hover until about 173, first boot down at 192, second boot and fist at 194.

## Lessons worth keeping

- **Flickering snow.** Blender 5.0 read extra 3-number attributes on Alembic points as one flat list, so grains were pushed by another grain's value. Never export vector attributes on points for Blender. Bake them into the position, or write three single numbers.
- **Judge flying snow with motion blur on.** Millions of aligned streaks looked like white fur. The fix was uneven clumps plus a real powder cloud.
- **Fog is the expensive part.** Test without it, then time a frame with it before promising how long a render takes.
- **Scale comes from comparison.** A huge ship looks like a toy until something of known size stands next to it.
- **Check the drive.** The project was on a USB drive that dropped out for a second and turned the textures pink. Copy everything to an internal drive before a long render.
- **Keep versions.** Every approved state was saved as a new file, so nothing approved was ever lost.
- **Sound from data.** Exporting positions, camera and thruster brightness per frame was enough to time every sound exactly.

## Rules for continuing

- Never overwrite the `.blend` files. Save a new version.
- Keep `caches` next to its `.blend`; all paths are relative.
- Read the "Please do not reuse this" section of `README.md` before sharing anything.

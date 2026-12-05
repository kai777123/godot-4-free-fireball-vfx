# Free Fireball VFX for Godot 4 (from PYROLUX)

*Part of the [Free Godot 4 VFX](https://github.com/kai777123/godot-4-free-vfx) collection, MIT licensed.*
Full version: https://gennai.itch.io/pyrolux-fire-explosion-vfx?utm_source=github&utm_medium=readme&utm_campaign=fireball

A flying ball of fire for Godot 4.4+, in three sizes, with its own impact burst (flash, fireball,
sparks, a scorch mark) built into the node - nothing else from the pack is needed.
One node, `PyroluxFireball3D`. No textures and no particle files; the ball and its burst are
drawn by shaders already in the pack.

## Install

1. Copy `addons/pyrolux_fx` into your project (or open this folder in Godot).
2. Drag a scene from `addons/pyrolux_fx/presets/3d` into your 3D scene, or from code:
   `Pyrolux.spawn(self, "fireball", muzzle_position)`
3. Open `demo/lite_demo.tscn` to see all three sizes. 1 / 2 / 3: pick a size, Space: throw, H: help.

## Tested on

Godot 4.4.1 and 4.7.2: project import and loading every preset, no errors or warnings.

## What's inside

- `fireball_small`, `fireball`, `fireball_big`: the same `PyroluxFireball3D` node at three sizes.
- Each ball carries a flame-tongue and a smoke-and-spark trail while it flies, and plays its own
  impact burst (flash, fireball, sparks, a scorch mark) where it lands.
- Editable on the node: `ball_radius`, `speed`, `direction`, `travel_range`, `hit_mode` (TARGET /
  GROUND / RAYCAST / NONE), `impact_radius`, `impact_flames`, `impact_sparks`, `impact_scorch`,
  `scorch_time`, `tongues`, `tongue_length`, `trail_smoke`, `trail_sparks`, `trail_length`,
  `light_energy`, `light_range`.
- A small demo scene and an orange palette.

## What the Full version adds

PYROLUX adds a black oil-fire column, more fire shapes, explosions, smoke, lava, embers, jets,
meteors, a node that sets any mesh on fire, coloured and lobbed / rapid-fire fireball presets,
and 2D effects: 49 presets and a browser demo you can try first.
https://gennai.itch.io/pyrolux-fire-explosion-vfx?utm_source=github&utm_medium=readme&utm_campaign=fireball

## Rating

If this is useful to you, a rating on its itch page helps other Godot users find it:
https://gennai.itch.io/free-fireball-vfx-godot-4?utm_source=github&utm_medium=readme&utm_campaign=fireball

## Tested

Godot 4.4.1 and 4.7.2, each on Forward+, Mobile and Compatibility. Importing the project and running the demo gave no errors and no warnings.


## Guides

- [How to make a fire effect in Godot 4](https://kai777123.github.io/gennai-vfx/fire-effect-godot-4.html): a campfire in about 60 lines of GDScript, then torches, walls of fire and blue flames.
- [How to make an explosion effect in Godot 4](https://kai777123.github.io/gennai-vfx/explosion-effect-godot-4.html): flash, fireball, smoke, dust ring and debris, and the timing between them.
- [Why effects look different in Godot 4's Compatibility renderer and Web exports](https://kai777123.github.io/gennai-vfx/compatibility-renderer-vfx-godot-4.html): this sample runs on Forward+, Mobile and Compatibility, and this page shows what changes between them and why.
- All guides and the full list of packs: [kai777123.github.io/gennai-vfx](https://kai777123.github.io/gennai-vfx/)

## License

MIT, like everything in this repository: see [LICENSE](LICENSE). Use it in commercial or non-commercial projects, change it, ship it. `CREDITS.txt` lists where everything came from.

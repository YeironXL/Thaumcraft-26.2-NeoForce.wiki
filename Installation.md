🌐 [[Español|Instalación]] · **English**

# Installation

## Requirements

| Component | Version |
|---|---|
| Minecraft | 26.2 |
| NeoForge | 26.2.0.88 or newer |
| Java | 25 (included with the official launcher and CurseForge) |

## Optional mods

| Mod | Tested version | What for |
|---|---|---|
| **Curios** (recommended) | curios-neoforge 16.0.0+26.2 | Bauble slots: amulet, 2 rings, belt, head, body and charm. Without Curios there are no slots for amulets, rings, head goggles, the Thaumostatic Girdle, etc. |
| JEI | 30.42.0.237 | Crucible, Arcane Workbench, infusion, centrifuge and smelting-bonus recipes; aspects in tooltips |
| Jade | 26.2.10 | Info for jars, crucible, Runic Matrix, tubes, centrifuge, golems… |
| Sodium / Iris | Sodium 0.9.2, Iris 1.11.4 | Compatible. See [Compatibility](Compatibility) |

## Installing with CurseForge

1. Create a new profile for **Minecraft 26.2** with **NeoForge 26.2.0.88** (or newer).
2. Put the Thaumcraft Remaster jar in the profile's `mods` folder (or install it from the project page if it is published there).
3. Add Curios (and, if you want, JEI and Jade) in their 26.2 versions.
4. Launch the game.

With the official launcher the process is the same: install NeoForge 26.2.0.88 and copy the jars into `.minecraft/mods`.

## Notes

- **Don't keep two Thaumcraft jars** in `mods` (for example, an old version and the new one). Delete old ones before updating.
- When creating or opening a world, Minecraft shows the **experimental settings screen** once. This is normal: the Outer Lands are a datapack dimension. Accept to continue.
- **Vulkan**: if NeoForge fails to open the window with the Vulkan renderer, set `earlyWindowControl=false` in `config/fml.toml`.

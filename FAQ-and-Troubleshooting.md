🌐 [[Español|Preguntas-frecuentes-y-errores]] · **English**

# FAQ and Troubleshooting

### How do I get the Thaumonomicon?
Craft Salis Mundus and use **Shift + right click** on a bookshelf. See [[Getting Started|Getting-Started]].

### I click with Salis Mundus and nothing happens
You need to hold **Shift**. A normal click opens the crafting table's inventory.

### I have no slots for amulets, rings or the girdle
Install **Curios** for NeoForge 26.2.

### An "experimental settings" screen shows up when opening the world
That's normal. The Outer Lands are a datapack dimension and Minecraft warns once per world. Accept to continue.

### The game won't start / crash on launch
1. Make sure there is only **one Thaumcraft jar** in `mods` (delete old versions).
2. Check Minecraft 26.2 and NeoForge 26.2.0.88 or newer.
3. With Vulkan, try `earlyWindowControl=false` in `config/fml.toml`.

### Where is the error report?
- Crashes: the instance's `crash-reports/` folder.
- Log: `logs/latest.log` (and `logs/debug.log`).

In CurseForge: right click the profile → *Open Folder*. Attach these files when opening an issue in the [repository](https://github.com/YeironXL/Thaumcraft-26.2-NeoForce/issues), with your mod list and versions.

### I can't see warp fog with shaders
With a shaderpack an equivalent linear fog is sent, but each shaderpack decides whether to use it.

### Does it work in multiplayer?
It's designed for it and the automated tests run on a server, but it **hasn't been tested thoroughly** on servers or in long playthroughs yet. Please report any problems.

### Can I use worlds from older versions?
Outer Lands mazes keep their layout when updating and old item variants are converted. Even so, **back up your world** before updating.

### Where can I see recipes?
In the Thaumonomicon, or with **JEI** installed.
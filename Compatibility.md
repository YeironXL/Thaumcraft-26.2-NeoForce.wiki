🌐 [[Español|Compatibilidad]] · **English**

# Compatibility

| Mod | Status | Notes |
|---|---|---|
| **Curios** 16.0.0+26.2 | Supported (recommended) | Bauble slots. Goggles and the headband are rendered on the player |
| **JEI** 30.42.0.237 | Supported | Categories: crucible, Arcane Workbench, infusion (incl. enchantments and runic augment), centrifuge, smelting bonus; aspects in tooltips; info pages |
| **Jade** 26.2.10 | Supported | Jars, crucible, Runic Matrix, tubes, centrifuge, smeltery, Thaumatorium, golems and (from 1.3) void siphon, vis battery, brain jar, condenser, lamps and banners; each part can be turned off in Jade's settings |
| **Sodium** 0.9.2 | Tested | Custom renderers and warp fog work · the mod declares its `fog.glsl` as compatible, so Sodium shows no warning |
| **Iris** 1.11.4 | Tested | Nodes, beams, rift, particles and golems tested with Complementary (Reimagined and Unbound), BSL, Sildur's Vibrant, MakeUp Ultra Fast, Solas, Photon and Bliss. With Bliss the glows adapt automatically. Warp fog depends on the shaderpack |
| Create, Mekanism, Farmer's Delight | Aspects only | See below |
| EMI | Not supported | No 26.2 version |
| WTHIT | Not supported | Jade covers the same |

## Integration with other mods (1.1)

- Machines use **standard NeoForge capabilities** (items and fluids): Infernal Furnace, pedestals, mirrors, Thaumatorium, Potion Sprayer, Golem Press, Everfull Urn and crucible (water). They work with other mods' pipes, hoppers and conveyors.
- There is a **public essentia capability**: Essentia Tubes connect to other mods' blocks that implement it. Documentation in `docs/API_COMPAT.md`.

## Common tags (1.5)
Thaumium, void metal and brass ingots and nuggets, tin, silver, lead and quicksilver nuggets, metal blocks and amber carry the standard `c:` tags (`c:ingots/thaumium`, `c:nuggets/brass`, `c:storage_blocks/void`, `c:gems/amber`…). Mods like Create or machinery mods recognise them to melt, process or use them in their recipes.

## Aspects for Create, Mekanism and Farmer's Delight

They load only if the mod is installed. **Note**: when they were made, none of the three had an official 26.x version, so the ids are from their **1.21.1** versions (Create 6.0.10, Mekanism 10.7.19, Farmer's Delight 1.3.4), checked against those jars. If the 26.x versions change ids, those items will have no aspects until the data is updated. Unknown ids are ignored without errors.

There are also aspects for common metals and gems through `c:` tags (tin, silver, nickel, osmium, zinc…), useful with any mod that uses those tags.

## Vulkan renderer

Works. If NeoForge doesn't open the window, set `earlyWindowControl=false` in `config/fml.toml`.

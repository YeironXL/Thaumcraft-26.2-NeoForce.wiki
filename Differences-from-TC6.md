🌐 [[Español|Diferencias-con-TC6]] · **English**

# Differences from TC6

The goal is to reproduce TC6 6.1.BETA26 as it was. These are the **deliberate** differences (besides the [[TC4/TC5 additions|TC4-and-TC5-Additions]]).

| Topic | Original TC6 | This port |
|---|---|---|
| Salis Mundus | Right click on the block | **Shift + right click** on bookshelf, crafting table and cauldron; a normal click opens the crafting table as usual. The tooltip says so |
| Baubles | Baubles mod (1.12.2) | **Curios** (optional) with the same slots: amulet, 2 rings, belt, head, body and charm |
| Aspects of modern creatures | Don't exist | 44 creatures from 26.2 (warden, piglin, drowned…) with TC6-style aspects (`docs/ASPECTOS_MOBS_MODERNOS.md`) |
| Aspects of modern items | Don't exist | 419 new items/blocks (deepslate, copper, amethyst, sculk, netherite…) (`docs/ASPECTOS_OBJETOS_MODERNOS.md`) |
| Elder Guardian | No aspects in practice | Bestia 10, Alienis 15, Aqua 15 |
| Aspect tooltip | — | Hold **Shift** in inventories |
| Aspects from other mods | — | Optional for Create, Mekanism, Farmer's Delight and `c:` tags |
| Warp fog with shaderpacks | Exponential fog | With a shaderpack an equivalent linear fog is sent; each shaderpack decides whether to use it |
| Travelling Trunk | Doesn't exist | Besides TC4 behaviour, its owner picks it up by hitting it (drops with its contents) |
| The Outer Lands | Only biome and leftovers | Full dimension recreated (see [[The Outer Lands|The-Outer-Lands]]) |
| Integrations | — | Optional JEI and Jade; standard NeoForge capabilities and a public essentia capability |

## Same as TC6 (often mistaken)
- The Eerie and Eldritch biomes are registered but don't generate.
- Bosses don't spawn on their own in the normal world.
- The Crimson Cleric ritual stops by itself (the altar doesn't exist in TC6.1).
- The Golem Press has no 3D preview.
- The vis "charge HUD" is empty in BETA26; the info is in tooltips and the gauntlet's dial.
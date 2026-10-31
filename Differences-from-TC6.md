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
| The Outer Lands | Only biome and leftovers | Full dimension recreated (see [The Outer Lands](The-Outer-Lands)) |
| Integrations | — | Optional JEI and Jade; standard NeoForge capabilities and a public essentia capability |
| Armour trims | Don't exist | Thaumium, void metal and brass as materials at the smithing table |
| Advancements | None | A tree of 17 advancements that follows progression |
| TC4/TC5 structures | — | Redesigned with modern blocks and archaeology; they sit on the real terrain |
| Metal and gear textures | 1.12 style | Ingots and nuggets in the current style; tools and armour with more depth and contrast |
| Essentia tubes | — | Optimised (same behaviour, about 20 times cheaper) |

## Balance against netherite (1.5)
TC6 was designed before netherite existed, and several of its materials fell behind today's regular gear. Each material keeps its character: thaumium is the most enchantable, and void, primal and crimson gear repair themselves.

| Tools | Durability | Speed | Bonus damage | Tier |
|---|---|---|---|---|
| Thaumium | 500 → 900 | 7 → 7.5 | 2.5 | Diamond |
| Void metal | 150 → 450 | 8 → 9 | 3 → 3.5 | Netherite |
| Elemental | 1500 → 1900 | 9 → 9.5 | 3 → 3.5 | Diamond → Netherite |
| Primal Crusher | 500 → 1400 | 8 → 10 | 4 → 4.5 | Netherite |
| Crimson Blade | 200 → 650 | 8 → 9 | 3.5 → 4 | Netherite |

| Armour | Durability | Total defense | Toughness | Knockback resistance |
|---|---|---|---|---|
| Thaumium | 25 → 30 | 15 → 17 | 1 → 1.5 | 0 |
| Void metal | 10 → 22 | 20 | 1 → 2.5 | 0 → 0.05 |
| Fortress | 40 → 42 | 19 → 20 | 3 → 3.5 | 0 → 0.1 |

## Same as TC6 (often mistaken)
- The Eerie and Eldritch biomes are registered but don't generate.
- Bosses don't spawn on their own in the normal world.
- The Crimson Cleric ritual stops by itself (the altar doesn't exist in TC6.1).
- The Golem Press has no 3D preview.
- The vis "charge HUD" is empty in BETA26; the info is in tooltips and the gauntlet's dial.

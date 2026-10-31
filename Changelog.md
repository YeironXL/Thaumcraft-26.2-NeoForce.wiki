🌐 [[Español|Registro-de-cambios]] · **English**

# Changelog

Summary of the `ESTADO_DEL_PORT_FIX*.md` notes. **Thaumcraft Remaster 1.5 = fix126, 1.4 = fix125, 1.3 = fix124, 1.2 = fix123, 1.1 = fix122, 1.0 = fix121.**

## Thaumcraft Remaster 1.5 (fix126)
- **Balance against netherite**: tools (thaumium 900 uses, void 450, elemental 1900 and netherite tier, Primal Crusher 1400, Crimson Blade 650) and armour (thaumium defense 17, void 20 with toughness 2.5, fortress 20 with toughness 3.5). See [[Differences from TC6|Differences-from-TC6]].
- **Armour trims**: thaumium, void metal and brass as materials at the smithing table.
- **Advancements**: a tree of 17 advancements, from the Thaumonomicon to the Primal Crusher.
- **Compatibility**: common `c:` tags for ingots, nuggets, metal blocks and amber.
- **Textures**: ingots and nuggets in the current style; tools and armour with more depth and contrast.
- **Structures**: they appear as often as intended (they almost never generated before) and trees that later grow over them are removed automatically.
- **Performance**: essentia tubes about 20 times lighter (1200 tubes: from 16.6 to 0.8 ms per tick).
- **Other**: brighter nodes with Bliss; crystal selection boxes; the jar no longer contains development tools. 102 gametests.

## Thaumcraft Remaster 1.4 (fix125)
- **Reworked structures**: Barrow Den, Wisp Altar, Sinister Obelisk and Eldritch Obelisk with modern blocks, no longer floating or buried. The Eldritch Obelisk is half as common.
- **Shaders**: nodes, beams, the flux rift and particles show up with shaderpacks (they were not drawn before); tested with 8 popular shaderpacks.
- **Sodium**: no more "may be incompatible" warning.
- **Other**: nodes sound like crystal when struck; crystal selection boxes match the model.

## Thaumcraft Remaster 1.3 (fix124)
- **Progression**: 13 research entries could not be completed because they asked for items by their 1.12 names (including The Crimson Rites, which blocked the whole Eldritch category). They are now translated or, when they did not exist even in TC6, ignored as in the original.
- **Recipes**: Triple Meat Treat (sugar and three different meats), needed for the Verdant Heart of Sustenance.
- **Screens**: crisp small texts at every GUI scale (research table cards, buttons, aspect numbers…); the focal manipulator and turret no longer disconnect the player when opened under lag; clipped labels removed on the spa, void siphon and deconstruction table; JEI keeps clear of the manipulator's side panel.
- **Jade and JEI**: info for the new blocks (siphon, vis battery, brain jar, condenser, lamps, banners) and help pages.
- **Other**: obelisk placer (creative), missing texts, unused items hidden from the creative tab, primordial pearl visible.
- New tests: full research tree (all 164 completed stage by stage), content audit and tube-fed machines. 100 gametests.

## Thaumcraft Remaster 1.2 (fix123)
- **TC6 blocks and items that were empty**: loot urns, crates and bags; growth and fertility lamps; vis battery; void siphon; flux condenser; travel and barrier paving; brain in a jar; transfusers; banners; void gear, crimson blade, cloth robe and curiosities.
- **Fixes**: Jade on servers; recipe warnings; turret model; F key with the gauntlet; creative tab duplicates; thread errors; magical forest generation.
- 96 gametests.

## Thaumcraft Remaster 1.1 (fix122)
- **Art**: 23 textures of the additions redone in TC6's style (harness, girdle, trunk, new seals, mana pods and beans, Deconstruction Table, Outer Lands stones, eye, tablet, lock, foci, autocaster).
- **Integration**: standard NeoForge capabilities on machines and a public essentia capability for other mods (see [[Compatibility|Compatibility]]).
- **TC4/TC5**: Shock focus, Barrow Den and new pools in the Outer Lands (old mazes are unchanged).
- 87 gametests.

## Thaumcraft Remaster 1.0 (fix121)
- Thaumostatic Girdle (TC4): belt bauble, doubles the harness's flight speed and cancels fall damage. Research `HOVERGIRDLE`.
- Travelling Trunk: if its owner hits it, it drops as an item with its contents and upgrade.
- 82 gametests.

## fix111–fix120
| Version | Changes |
|---|---|
| fix120 | 1:1 golemancy (golems through walls, bore FX, bell on creatures); tinted pods; Deconstruction Table with hoppers; flux rift without fog; trunk across dimensions. 81 tests |
| fix119 | Mana pods, Deconstruction Table, Fishing/Fluid/Alchemy seals, Ward and Primal Chaos foci, Wisp altar and Sinister obelisk. 78 tests |
| fix118 | Thaumostatic Harness and Travelling Trunk (TC4). 69 tests |
| fix117 | Aura nodes (TC4) adapted to TC6, Node Jar. 64 tests |
| fix116 | Iris shaderpack compatibility; warp fog with Sodium and shaders; relay dials. 60 tests |
| fix115 | Giant taintacle room; chunk loading during maze generation; Create/Mekanism/FD aspects verified. 60 tests |
| fix114 | Optional JEI and Jade; aspects for `c:` tags, Create, Mekanism and FD; tested with Sodium and Iris. 58 tests |
| fix113 | Salis Mundus with Shift + click; live taint rooms, autocasters, crusted stone, strange crystals. 57 tests |
| fix112 | Outer Lands completed: runes, openings, spiders, taint, pools. 54 tests |
| fix111 | Aspects for 419 modern items/blocks; aspect tooltip with Shift. 51 tests |

## fix100–fix110
| Version | Changes |
|---|---|
| fix110 | Goggles of Revealing on containers; 44 modern creatures with aspects |
| fix109 | Complete TC6 entity aspects; Thaumometer on creatures |
| fix108 | The Outer Lands (dimension, obelisks, eyes, maze, bosses). Research `OCULUS` |
| fix107 | Bosses: Eldritch Warden and Construct, Greater Crimson Portal, Praetor, Giant Taintacle |
| fix106 | TC6 biomes (Magical Forest generating), champion tints, linked mirror |
| fix105 | Complete golemancy, mirrors, taint creatures, zombies, crab, pech, champions |
| fix104 | Elemental tools, Primal Crusher, Fortress armor, void robe, Boots of the Traveller |
| fix103 | **Complete infusion**: ritual, 24 instability events, 56 recipes, enchantments and runic shield |
| fix102 | Wisp, taint seeds, rift events, cleric ritual, exact warp fog |
| fix101 | Baubles rendered on the player; full Crimson armor |
| fix100 | Baubles with Curios; Spanish translation |

## fix92–fix99
- **fix99**: complete flux rift, complete warp (effects, Mind Spiders, Guardian, cultists), Firebat.
- **fix98**: pedestal and stabilizer charging.
- **fix97**: Thaumonomicon rewritten identical to the original.
- **fix95–96**: alchemy and artifice before infusion (fluids, spa, Thaumatorium, lamps, relay, dioptra, Infernal Furnace, Pattern Crafter, flux goo, Thaumic Slime).
- **fix94 (a–c)**: TC6 world (blocks, trees, ores, crystals, aura), thaumium tools, full foci system, infusion altar formation, Recharge Pedestal, Vis Generator, grappler.
- **fix92–93**: Celestial card; early game towards 1:1.

## fix23–fix80 (early development)
- **fix23–fix33**: port foundations: Arcane Workbench, crystals, persistent aura, crucible, essentia storage and transport, distillation, tubes, centrifuge, Alumentum, alchemical furnaces, first progression requirements.
- **fix34–fix48**: Research Table and cards, Focal Manipulator and first gauntlet with Touch → Fire focus, initial aspects, thaumium and metallurgy, essentia smeltery upgrades, bellows, goggles.
- **fix49–fix80**: visual pass with original assets (Thaumonomicon, research map, recipe pages, cards), crucible and manipulator particles, Thaumometer and scan animation.

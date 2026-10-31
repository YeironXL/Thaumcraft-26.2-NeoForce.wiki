🌐 [[Español|Desarrollo]] · **English**

# Development

## Requirements
- **JDK 25** (tested with Temurin 25.0.4). Gradle 9.2.1 is downloaded automatically by the wrapper.
- Versions in `gradle.properties`: `minecraft_version=26.2`, `neo_version=26.2.0.88`, `mod_version=6.1.BETA26-port.1-fix123`.

## Build and run

```bash
./gradlew build            # jar in build/libs/
./gradlew runClient        # development client
./gradlew runGameTestServer  # runs the gametests (thaumcraft namespace)
```
On Windows, `gradlew.bat`.

Optional mods (Curios, JEI, Jade) are loaded in development runs; `-PnoCompat` removes JEI/Jade and `-PperfMods` adds Sodium and Iris to test compatibility.

## Useful properties

| Property | Effect |
|---|---|
| `-PverifyUi` | Verification client that takes screenshots and exits (not for playing) |
| `-PverifyServer` | Gametests with a report in `build/reports/` |
| `-PdebugHold=… -PdebugX=…` | Client debug scenes (`debugBook`, `debugFog`, `debugInfusion`, `debugGolems`, `debugOuter`, `debugNodes`, `debugHarness`, `debugTrunk`, `debugMana`, `debugShrines`…; full list in `build.gradle`) |
| `-PdebugAspects` | Aspect debugging in gametests |
| `-PnoGlValidation` | Disables GL validation like in production |
| `-PlowMem` | Limits client memory |

## Layout

| Path | Contents |
|---|---|
| `src/main/java/art/arcane/thaumcraft/` | Code (`aspect`, `aura`, `research`, `crafting`, `infusion`, `golems`, `casters`, `entity`, `world`, `worldgen`, `compat`, `client`…) |
| `src/main/resources/assets/thaumcraft/research/` | Thaumonomicon research (JSON per category) |
| `src/main/resources/assets/thaumcraft/lang/` | Translations (`en_us`, `es_es`) |
| `src/main/resources/data/thaumcraft/` | Recipes, aspects (`aspects/`, `aspects/compat/`), dimension, biomes, loot, Curios |
| `src/verification/` | Verification-only code and resources |
| `docs/` | Audits, sources for the additions, aspect lists (mostly in Spanish) |
| `ESTADO_DEL_PORT_FIX*.md` | Notes for each version (in Spanish) |
| `tools/` | Migration scripts from the TC6 reference (already run) |

## Contributing
1. Open an issue before big changes.
2. Use TC6 BETA26 behaviour as the reference. If you add content that isn't in TC6, document sources and inventions in `docs/` like the other `*_FUENTES.md` files.
3. Add or update gametests and make sure `build` and `runGameTestServer` pass.
4. Keep `en_us.json` and `es_es.json` up to date.

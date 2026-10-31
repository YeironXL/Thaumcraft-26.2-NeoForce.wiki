🌐 **Español** · [[English|Development]]

# Desarrollo

## Requisitos
- **JDK 25** (probado con Temurin 25.0.4). Gradle 9.2.1 se descarga solo mediante el wrapper.
- Versiones en `gradle.properties`: `minecraft_version=26.2`, `neo_version=26.2.0.88`, `mod_version=6.1.BETA26-port.1-fix123`.

## Compilar y ejecutar

```bash
./gradlew build            # jar en build/libs/
./gradlew runClient        # cliente de desarrollo
./gradlew runGameTestServer  # ejecuta los gametests (namespace thaumcraft)
```
En Windows, `gradlew.bat`.

Los mods opcionales (Curios, JEI, Jade) se cargan en las ejecuciones de desarrollo; `-PnoCompat` quita JEI/Jade y `-PperfMods` añade Sodium e Iris para probar compatibilidad.

## Propiedades útiles

| Propiedad | Efecto |
|---|---|
| `-PverifyUi` | Cliente de verificación que captura pantallas y se cierra (no sirve para jugar) |
| `-PverifyServer` | Gametests con informe en `build/reports/` |
| `-PdebugHold=… -PdebugX=…` | Escenas de depuración del cliente (`debugBook`, `debugFog`, `debugInfusion`, `debugGolems`, `debugOuter`, `debugNodes`, `debugHarness`, `debugTrunk`, `debugMana`, `debugShrines`…; lista completa en `build.gradle`) |
| `-PdebugAspects` | Depuración de aspectos en gametests |
| `-PnoGlValidation` | Desactiva la validación GL como en producción |
| `-PlowMem` | Limita la memoria del cliente |

## Estructura

| Ruta | Contenido |
|---|---|
| `src/main/java/art/arcane/thaumcraft/` | Código (`aspect`, `aura`, `research`, `crafting`, `infusion`, `golems`, `casters`, `entity`, `world`, `worldgen`, `compat`, `client`…) |
| `src/main/resources/assets/thaumcraft/research/` | Investigaciones del Thaumonomicon (JSON por categoría) |
| `src/main/resources/assets/thaumcraft/lang/` | Traducciones (`en_us`, `es_es`) |
| `src/main/resources/data/thaumcraft/` | Recetas, aspectos (`aspects/`, `aspects/compat/`), dimensión, biomas, botín, Curios |
| `src/verification/` | Código y recursos solo para verificación |
| `docs/` | Auditorías, fuentes de los añadidos, listas de aspectos |
| `ESTADO_DEL_PORT_FIX*.md` | Notas de cada versión |
| `tools/` | Scripts de migración desde la referencia de TC6 (ya ejecutados) |

## Contribuir
1. Abre un issue antes de cambios grandes.
2. Toma como referencia el comportamiento de TC6 BETA26. Si añades contenido que no está en TC6, documenta fuentes e invenciones en `docs/` como los demás `*_FUENTES.md`.
3. Añade o actualiza gametests y comprueba que `build` y `runGameTestServer` pasan.
4. Mantén `en_us.json` y `es_es.json` al día.

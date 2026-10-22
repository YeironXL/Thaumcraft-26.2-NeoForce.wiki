🌐 **Español** · [[English|Installation]]

# Instalación

## Requisitos

| Componente | Versión |
|---|---|
| Minecraft | 26.2 |
| NeoForge | 26.2.0.88 o superior |
| Java | 25 (incluido en el launcher oficial y en CurseForge) |

## Mods opcionales

| Mod | Versión probada | Para qué |
|---|---|---|
| **Curios** (recomendado) | curios-neoforge 16.0.0+26.2 | Ranuras de baubles: amuleto, 2 anillos, cinturón, cabeza, cuerpo y charm. Sin Curios no hay ranuras para amuletos, anillos, gafas en la cabeza, cinturón taumostático, etc. |
| JEI | 30.42.0.237 | Recetas de crisol, mesa arcana, infusión, centrífuga y bonus de fundición; aspectos en tooltips |
| Jade | 26.2.10 | Información de frascos, crisol, matriz de infusión, tubos, centrífuga, gólems… |
| Sodium / Iris | Sodium 0.9.2, Iris 1.11.4 | Compatibles. Ver [[Compatibilidad|Compatibilidad]] |

## Instalación con CurseForge

1. Crea un perfil nuevo para **Minecraft 26.2** con **NeoForge 26.2.0.88** (o posterior).
2. Añade el jar de Thaumcraft Remaster a la carpeta `mods` del perfil (o instálalo desde la página del proyecto si está publicado allí).
3. Añade Curios (y, si quieres, JEI y Jade) en sus versiones para 26.2.
4. Inicia el juego.

Con el launcher oficial el proceso es el mismo: instala NeoForge 26.2.0.88 y copia los jars en `.minecraft/mods`.

## Avisos

- **No dejes dos jars de Thaumcraft** en `mods` (por ejemplo, una versión antigua y la nueva). Borra los antiguos antes de actualizar.
- Al crear o abrir un mundo, Minecraft muestra una vez la **pantalla de ajustes experimentales**. Es normal: las Tierras Exteriores son una dimensión de datapack. Acepta para continuar.
- **Vulkan**: si NeoForge falla al abrir la ventana con el renderizador Vulkan, pon `earlyWindowControl=false` en `config/fml.toml`.
🌐 **Español** · [[English|Compatibility]]

# Compatibilidad

| Mod | Estado | Notas |
|---|---|---|
| **Curios** 16.0.0+26.2 | Soportado (recomendado) | Ranuras de baubles. Las gafas y la diadema se dibujan sobre el jugador |
| **JEI** 30.42.0.237 | Soportado | Categorías: crisol, mesa arcana, infusión (incl. encantamientos y aumento rúnico), centrífuga, bonus de fundición; aspectos en tooltips; páginas de información |
| **Jade** 26.2.10 | Soportado | Frascos, crisol, matriz de infusión, tubos, centrífuga, fundidor, thaumatorium, gólems y (desde 1.3) sifón del vacío, batería de vis, cerebro en un frasco, condensador, lámparas y estandartes; cada parte se puede desactivar en la configuración de Jade |
| **Sodium** 0.9.2 | Comprobado | Renderizados propios y niebla del warp funcionan · el mod declara su `fog.glsl` como compatible, así que Sodium no muestra avisos |
| **Iris** 1.11.4 | Comprobado | Nodos, rayos, grieta, partículas y gólems probados con Complementary (Reimagined y Unbound), BSL, Sildur's Vibrant, MakeUp Ultra Fast, Solas, Photon y Bliss. Con Bliss los brillos se adaptan solos. La niebla del warp depende del shaderpack |
| Create, Mekanism, Farmer's Delight | Solo aspectos | Ver abajo |
| EMI | No soportado | No tiene versión para 26.2 |
| WTHIT | No soportado | Jade cubre lo mismo |

## Integración con otros mods (1.1)

- Las máquinas usan las **capacidades estándar de NeoForge** (objetos y fluidos): horno infernal, pedestales, espejos, thaumatorium, rociador, prensa de gólems, urna siempre llena y crisol (agua). Funcionan con tuberías, tolvas y cintas de otros mods.
- Hay una **capacidad pública de esencia**: los tubos de esencia se conectan a bloques de otros mods que la implementen. Documentación en `docs/API_COMPAT.md`.

## Etiquetas comunes (1.5)
Los lingotes y pepitas de thaumium, metal del vacío y latón, las pepitas de estaño, plata, plomo y mercurio, los bloques de metal y el ámbar llevan las etiquetas estándar `c:` (`c:ingots/thaumium`, `c:nuggets/brass`, `c:storage_blocks/void`, `c:gems/amber`…). Así mods como Create o los de maquinaria los reconocen para fundirlos, procesarlos o usarlos en sus recetas.

## Aspectos para Create, Mekanism y Farmer's Delight

Se cargan solo si el mod está instalado. **Aviso**: cuando se hicieron, ninguno de los tres tenía versión oficial para 26.x, así que los ids son los de sus versiones **1.21.1** (Create 6.0.10, Mekanism 10.7.19, Farmer's Delight 1.3.4), comprobados contra esos jars. Si las versiones para 26.x cambian ids, esos objetos se quedarán sin aspecto hasta actualizar los datos. Los ids desconocidos se ignoran sin error.

También hay aspectos para metales y gemas comunes por etiquetas `c:` (estaño, plata, níquel, osmio, zinc…), útiles con cualquier mod que use esas etiquetas.

## Renderizador Vulkan

Funciona. Si NeoForge no abre la ventana, pon `earlyWindowControl=false` en `config/fml.toml`.

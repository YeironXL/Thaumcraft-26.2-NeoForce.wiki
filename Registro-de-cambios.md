🌐 **Español** · [[English|Changelog]]

# Registro de cambios

Resumen de las notas `ESTADO_DEL_PORT_FIX*.md`. **Thaumcraft Remaster 1.5 = fix126, 1.4 = fix125, 1.3 = fix124, 1.2 = fix123, 1.1 = fix122, 1.0 = fix121.**

## Thaumcraft Remaster 1.5 (fix126)
- **Equilibrio frente a la netherita**: herramientas (thaumium 900 usos, vacío 450, elementales 1900 y de nivel netherita, trituradora primordial 1400, hoja carmesí 650) y armaduras (thaumium defensa 17, vacío 20 con dureza 2,5, fortaleza 20 con dureza 3,5). Ver [[Diferencias con TC6|Diferencias-con-TC6]].
- **Ornamentos de armadura**: thaumium, metal del vacío y latón como materiales en la mesa de herrería.
- **Logros**: árbol de 17 logros, desde el Thaumonomicón hasta la trituradora primordial.
- **Compatibilidad**: etiquetas comunes `c:` para lingotes, pepitas, bloques de metal y ámbar.
- **Texturas**: lingotes y pepitas con el estilo actual; herramientas y armaduras con más volumen y contraste.
- **Estructuras**: aparecen con la frecuencia prevista (antes casi no salían) y los árboles que crecen después encima se retiran solos.
- **Rendimiento**: tubos de esencia unas 20 veces más ligeros (1200 tubos: de 16,6 a 0,8 ms por tick).
- **Otros**: nodos más brillantes con Bliss; caja de selección de los cristales; el jar ya no incluye herramientas de desarrollo. 102 gametests.

## Thaumcraft Remaster 1.4 (fix125)
- **Estructuras renovadas**: túmulo, altar de wisps, obelisco siniestro y obelisco eldritch con bloques actuales, sin flotar ni quedar tapadas. El obelisco eldritch es la mitad de frecuente.
- **Shaders**: los nodos, rayos, grieta de flux y partículas se ven con shaderpacks (antes no se dibujaban); probado con 8 shaderpacks populares.
- **Sodium**: sin el aviso "may be incompatible".
- **Otros**: los nodos suenan a cristal al golpearlos; caja de selección de los cristales del tamaño del modelo.

## Thaumcraft Remaster 1.3 (fix124)
- **Progresión**: 13 investigaciones que no se podían completar porque pedían objetos con nombres de 1.12 (entre ellas los Ritos Carmesí, que bloqueaban toda la categoría Arcano). Ahora se traducen o, si ni siquiera existían en TC6, se ignoran como en el original.
- **Recetas**: Triple Meat Treat (azúcar y tres carnes distintas), necesario para el Corazón verde de sustento.
- **Interfaces**: textos pequeños nítidos en todos los tamaños de interfaz (cartas de la mesa de investigación, botones, números de aspectos…); el manipulador de focos y la torreta ya no desconectan al jugador si se abren con lag; etiquetas cortadas quitadas en spa, sifón y mesa de deconstrucción; JEI deja libre el lateral del manipulador.
- **Jade y JEI**: información de los bloques nuevos (sifón, batería de vis, cerebro, condensador, lámparas, estandartes) y páginas de ayuda.
- **Otros**: colocador de obelisco (creativo), textos que faltaban, objetos sin uso ocultos de la pestaña creativa, perla primordial visible.
- Pruebas nuevas: árbol de investigación completo (las 164 se completan paso a paso), auditoría de contenido y máquinas alimentadas por tubos. 100 gametests.

## Thaumcraft Remaster 1.2 (fix123)
- **Bloques y objetos de TC6 que estaban vacíos**: urnas, cajas y bolsas de botín; lámparas de crecimiento y fertilidad; batería de vis; sifón del vacío; condensador de flux; losas de viaje y barrera; cerebro en un frasco; transfusores; estandartes; equipo del vacío, espada carmesí, túnica de tela y curiosidades.
- **Fallos**: Jade en servidores; avisos de recetas; modelo de la torreta; tecla F con el guantelete; duplicados en la pestaña creativa; errores de hilos; generación del bosque mágico.
- 96 gametests.

## Thaumcraft Remaster 1.1 (fix122)
- **Arte**: 23 texturas de los añadidos rehechas al estilo de TC6 (arnés, cinturón, baúl, sellos nuevos, vainas y judías de maná, mesa de deconstrucción, piedras de las Tierras Exteriores, ojo, tablilla, cerradura, focos, autolanzador).
- **Integración**: capacidades estándar de NeoForge en las máquinas y capacidad pública de esencia para otros mods (ver [[Compatibilidad|Compatibilidad]]).
- **TC4/TC5**: foco de Descarga, Guarida túmulo y charcos nuevos en las Tierras Exteriores (los laberintos antiguos no cambian).
- 87 gametests.

## Thaumcraft Remaster 1.0 (fix121)
- Cinturón taumostático (TC4): bauble de cinturón, dobla la velocidad de vuelo del arnés y anula el daño por caída. Investigación `HOVERGIRDLE`.
- Baúl viajero: si su dueño lo golpea cae como objeto con contenido y mejora.
- 82 gametests.

## fix111–fix120
| Versión | Cambios |
|---|---|
| fix120 | Golemancia 1:1 (gólems a través de paredes, FX de la perforadora, campana sobre criaturas); vainas teñidas; mesa de deconstrucción con tolvas; grieta de flux sin niebla; baúl entre dimensiones. 81 tests |
| fix119 | Vainas de maná, mesa de deconstrucción, sellos Pescar/Trasvasar/Alquimia, focos Protección y Caos primigenio, Altar de wisps y Obelisco siniestro. 78 tests |
| fix118 | Arnés taumostático y Baúl viajero (TC4). 69 tests |
| fix117 | Nodos de aura (TC4) adaptados a TC6, Frasco de nodo. 64 tests |
| fix116 | Compatibilidad con shaderpacks de Iris; niebla del warp con Sodium y shaders; diales del relé. 60 tests |
| fix115 | Sala de taintáculos gigantes; carga de chunks al generar el laberinto; aspectos de Create/Mekanism/FD verificados. 60 tests |
| fix114 | JEI y Jade opcionales; aspectos para etiquetas `c:`, Create, Mekanism y FD; comprobado con Sodium e Iris. 58 tests |
| fix113 | Salis Mundus con Shift + clic; salas de taint vivas, autolanzadores, piedra incrustada, cristales extraños. 57 tests |
| fix112 | Tierras Exteriores completadas: runas, aberturas, arañas, taint, charcos. 54 tests |
| fix111 | Aspectos para 419 objetos/bloques modernos; tooltip de aspectos con Shift. 51 tests |

## fix100–fix110
| Versión | Cambios |
|---|---|
| fix110 | Gafas de revelación sobre contenedores; 44 criaturas modernas con aspectos |
| fix109 | Aspectos de entidades de TC6 completos; taumómetro sobre criaturas |
| fix108 | Tierras Exteriores (dimensión, obeliscos, ojos, laberinto, jefes). Investigación `OCULUS` |
| fix107 | Jefes: Custodio y Construcción sobrenaturales, Portal carmesí mayor, Pretor, Tentáculo gigante |
| fix106 | Biomas de TC6 (bosque mágico generando), tintes de campeones, espejo enlazado |
| fix105 | Golemancia completa, espejos, criaturas de taint, zombis, cangrejo, pech, campeones |
| fix104 | Herramientas elementales, triturador primigenio, armadura de fortaleza, túnica del vacío, botas del viajero |
| fix103 | **Infusión completa**: ritual, 24 eventos de inestabilidad, 56 recetas, encantamientos y escudo rúnico |
| fix102 | Wisp, semillas de corrupción, eventos de la grieta, ritual de clérigos, niebla exacta del warp |
| fix101 | Baubles dibujados sobre el jugador; armadura carmesí completa |
| fix100 | Baubles con Curios; traducción al español |

## fix92–fix99
- **fix99**: grieta de flux completa, warp completo (efectos, arañas mentales, Guardián, cultistas), murciélago de fuego.
- **fix98**: carga de pedestales y estabilizadores.
- **fix97**: Thaumonomicon reescrito idéntico al original.
- **fix95–96**: alquimia y artificio previos a la infusión (fluidos, spa, thaumatorium, lámparas, relé, dioptra, horno infernal, fabricador de patrones, goo de flux, slime taumático).
- **fix94 (a–c)**: mundo de TC6 (bloques, árboles, menas, cristales, aura), herramientas de taumio, sistema de focos completo, formación del altar de infusión, pedestal de recarga, generador de vis, garfio.
- **fix92–93**: carta Celestial; early game hacia 1:1.

## fix23–fix80 (desarrollo inicial)
- **fix23–fix33**: base del port: mesa arcana, cristales, aura persistente, crisol, almacenamiento y transporte de esencia, destilación, tubos, centrífuga, Alumentum, hornos alquímicos, primeros requisitos de progresión.
- **fix34–fix48**: mesa de investigación y cartas, manipulador de focos y primer guantelete con foco Toque → Fuego, aspectos iniciales, taumio y metalurgia, mejoras del horno de esencia, fuelles, gafas.
- **fix49–fix80**: revisión visual con recursos originales (Thaumonomicon, mapa de investigación, páginas de recetas, cartas), efectos de partículas del crisol y del manipulador, taumómetro y animación de escaneo.

🌐 **Español** · [[English|Differences-from-TC6]]

# Diferencias con TC6

El objetivo es reproducir TC6 6.1.BETA26 tal cual. Estas son las diferencias **deliberadas** (además de los [[añadidos de TC4/TC5|Añadidos-de-TC4-y-TC5]]).

| Tema | TC6 original | Este port |
|---|---|---|
| Salis Mundus | Clic derecho sobre el bloque | **Shift + clic derecho** en librería, mesa de trabajo y caldero; el clic normal abre la mesa de trabajo como siempre. El tooltip lo indica |
| Baubles | Mod Baubles (1.12.2) | **Curios** (opcional) con las mismas ranuras: amuleto, 2 anillos, cinturón, cabeza, cuerpo y charm |
| Aspectos de criaturas modernas | No existen | 44 criaturas de 26.2 (warden, piglin, ahogado…) con aspectos estilo TC6 (`docs/ASPECTOS_MOBS_MODERNOS.md`) |
| Aspectos de objetos modernos | No existen | 419 objetos/bloques nuevos (deepslate, cobre, amatista, sculk, netherita…) (`docs/ASPECTOS_OBJETOS_MODERNOS.md`) |
| Guardián anciano | Sin aspectos en la práctica | Bestia 10, Alienis 15, Aqua 15 |
| Tooltip de aspectos | — | Mantener **Shift** en inventarios |
| Aspectos de otros mods | — | Opcionales para Create, Mekanism, Farmer's Delight y etiquetas `c:` |
| Niebla del warp con shaderpacks | Niebla exponencial | Con shaderpack se envía una niebla lineal equivalente; cada shaderpack decide si la usa |
| Baúl viajero | No existe | Además de lo de TC4, se recoge golpeándolo su dueño (cae con su contenido) |
| Tierras Exteriores | Solo bioma y restos | Dimensión completa recreada (ver [Tierras Exteriores](Outer-Lands)) |
| Integraciones | — | JEI y Jade opcionales |
| Ornamentos de armadura | No existen | Thaumium, metal del vacío y latón como materiales en la mesa de herrería |
| Logros | No tiene | Árbol de 17 logros que sigue la progresión |
| Estructuras de TC4/TC5 | — | Rediseñadas con bloques actuales y arqueología; se asientan en el terreno real |
| Texturas de metales y equipo | Estilo 1.12 | Lingotes y pepitas al estilo actual; herramientas y armaduras con más volumen y contraste |
| Tubos de esencia | — | Optimizados (mismo comportamiento, unas 20 veces menos coste) |

## Equilibrio frente a la netherita (1.5)
TC6 se diseñó antes de que existiera la netherita, y varios de sus materiales quedaban por debajo del equipo normal actual. Se mantiene el carácter de cada uno: el thaumium es el más encantable y el equipo del vacío, el primordial y el carmesí se reparan solos.

| Herramientas | Durabilidad | Velocidad | Daño extra | Nivel |
|---|---|---|---|---|
| Thaumium | 500 → 900 | 7 → 7,5 | 2,5 | Diamante |
| Metal del vacío | 150 → 450 | 8 → 9 | 3 → 3,5 | Netherita |
| Elementales | 1500 → 1900 | 9 → 9,5 | 3 → 3,5 | Diamante → Netherita |
| Trituradora primordial | 500 → 1400 | 8 → 10 | 4 → 4,5 | Netherita |
| Hoja carmesí | 200 → 650 | 8 → 9 | 3,5 → 4 | Netherita |

| Armaduras | Durabilidad | Defensa total | Dureza | Resistencia al empuje |
|---|---|---|---|---|
| Thaumium | 25 → 30 | 15 → 17 | 1 → 1,5 | 0 |
| Metal del vacío | 10 → 22 | 20 | 1 → 2,5 | 0 → 0,05 |
| Fortaleza | 40 → 42 | 19 → 20 | 3 → 3,5 | 0 → 0,1 |

## Igual que en TC6 (a menudo se confunde)
- Los biomas Eerie y Eldritch están registrados pero no generan.
- Los jefes no aparecen solos en el mundo normal.
- El ritual del clérigo carmesí se corta solo (el altar no existe en TC6.1).
- La prensa de gólems no tiene vista 3D.
- El "HUD de carga" de vis está vacío en BETA26; la información va en los tooltips y en el dial del guantelete.

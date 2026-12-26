# SCIFI MAROMA 3.18.0

Mod para **Minecraft 1.20.1 con Forge** (mod id `primeimmortality`).

## Descarga

[`mods/scifi-maroma-3.18.0.jar`](mods/scifi-maroma-3.18.0.jar): abrilo y tocá **Download raw file**.

**Desde la 3.9 hace falta Player Animator en cada cliente:** `player-animation-lib-forge-1.0.2-rc1+1.20.jar` (mod de KosmX, licencia MIT, se descarga de CurseForge o Modrinth como "Player Animator", versión para Forge 1.20.1). El servidor dedicado no lo necesita.

## Instalación

1. Copiá el `.jar` (y Player Animator) a la carpeta `mods` de tu Minecraft 1.20.1 con Forge.
2. Borrá de esa carpeta cualquier versión anterior (`scifi-maroma-3.x` o `primeimmortality-2.x`): comparten el mismo mod id y Forge no arranca con las dos.

## Teclas

- **R / V / G:** controles del Simbionte Robótico (V: modo Octopus, G: domo).
- **B:** menú radial de capacidades.
- **H:** acción de la capacidad resaltada (con una criatura agarrada: un toque la apoya, mantener carga el lanzamiento).
- **I:** encender/apagar el Núcleo de Infinito Espacial (el botón ∞ junto a las ranuras de implantes cambia el modo).
- **Z:** campo cero del Núcleo Réquiem.
- **U / Y / O:** Instinto Supremo (U: encender/apagar, Y: ráfaga, O: desplazamiento; Y y O solo en Dominado).
- **J / K / N:** Arena Viviente (J: armadura, mantener K: esfera, N: ataúd y, con el objetivo atrapado, funeral).
- **M / P:** Eclipse Fásico (M: entrar o salir de fase, P: Llama del Vacío).
- **º / Alt izquierdo / X:** Implante Absoluto (º: ascender o descender, mantener 3 s: etapa Absoluta; mantener Alt: rueda de poderes; X: usar el poder elegido; Shift+X: cambiar de modo; Esc o Enter: saltar la cinemática de transformación).
- **C / , / . / ;:** Bio-Dial (mantener C: dial de formas; tocar C: volver a la normalidad; `,` y `.`: habilidades 1 y 2; mantener `;` (la Ñ en teclado español): escaneo de ADN).
- **[:** Regeneración Prime (reformarte cuando sos un charco).
- **]:** pistola de portales (cerrar el portal al que apuntás; agachado + `]`: cerrar todos).

## Implante Rueda de Adaptación

Instalalo en una ranura de implante: aparece una rueda de ocho rayos sobre tu cabeza.

- Cada tipo de daño (fuego, caída, explosión, proyectil, magia, cuerpo a cuerpo...) suma progreso propio. Al llegar a cada umbral la rueda gira 45° y ese tipo sube una etapa, de 0 a 5. Cada giro cura un poco.
- Cada etapa reduce ese daño un 20%; en la etapa 5 sos inmune a ese tipo.
- Si un golpe de un tipo que todavía no está en 5/5 te mataría, sobrevivís con un corazón: la rueda gira, ese tipo sube una etapa, tenés un instante de invulnerabilidad y te regenerás más rápido cuanto más alta es la etapa. Como máximo cinco salvaciones por tipo.
- El vacío y /kill no se salvan. Una muerte real reinicia la adaptación.
- Todos los valores están en la sección `[adaptation_wheel]` de `primeimmortality-server.toml`.

### Adaptaciones permanentes (3.4)

- 14 adaptaciones (ahogamiento, explosión, fuego y lava, caída, congelación, veneno, rayos, proyectiles, arañas, esqueletos, zombis y más), cada una con resistencia, efecto y un cambio visible en el cuerpo.
- Aviso "ADAPTADO" en pantalla, íconos en el HUD y comando `/adaptation` para operadores.
- La Rueda se consigue solo en creativo o con `/give`.

## Simbionte Robótico 3.5: tentáculos segmentados

Desde la 3.16 este es el cuerpo "Vertebrado", opcional; el nuevo, de cables, se describe más abajo.

- Tentáculos nuevos de vértebras, con garras en pinza o en cruz y luces que pasan de amarillo a rojo según la energía.
- Los de movimiento salen solo de la espalda y se agarran de paredes y techos; los de pelea, agarre y recogida salen del puerto libre más cercano al objetivo.
- Instinto de recogida siempre activo, con hasta 4 tentáculos auxiliares (se configura en `[symbiont]`).

## Núcleo de Infinito Espacial (3.6)

Un campo que distorsiona el espacio alrededor del cuerpo: flechas, bolas de fuego y criaturas hostiles pierden velocidad al acercarse y se detienen antes de tocarte. Los proyectiles quedan suspendidos en el aire, las explosiones externas no te dañan ni te empujan, y los ítems, la experiencia, las mascotas y tus propios proyectiles pasan sin problema. No protege del fuego, la lava, el veneno, el ahogo, el hambre, las caídas ni el vacío.

- **Modos:** Automático, Permanente, Apagado (con protocolo de emergencia) y Deshabilitado.
- **Núcleo normal:** usa energía y puede saturarse con muchas amenazas.
- **Núcleo de Infinito Absoluto:** energía ilimitada.
- **Recetas:** el normal se fabrica con amatista, ojos de Ender, un fragmento de eco y diamante; el Absoluto, con el núcleo normal, 2 estrellas del Nether y 2 lingotes de netherita.

## Núcleo Réquiem (3.7)

Ninguna agresión llega a tocarte: se anula antes de tener efecto y lo que la causó vuelve a cero.

- **Golpes:** el atacante vuelve a donde estaba hace 1,5 s y pierde el objetivo.
- **Proyectiles:** desandan su trayectoria y quedan inofensivos.
- **Explosiones:** nunca ocurren; el creeper vuelve a estar sin encender.
- **Pociones dañinas:** no se aplican.
- **Lo que no anula:** caídas, lava, ahogo, el vacío ni `/kill`.
- **Modos:** pasivo automático, con enfriamiento de 10 s, y campo cero manual con la tecla Z (5 s, radio de 8 bloques, enfriamiento de 60 s).
- **Receta:** estrella del Nether, 2 bloques de oro, tótem de la inmortalidad y reloj.
- **Núcleo Réquiem Absoluto (3.7.1):** la misma habilidad, sin enfriamientos: anula todas las agresiones y el campo cero se reabre al instante. Se fabrica con el Núcleo Réquiem, 2 estrellas del Nether y 2 lingotes de netherita.

## Arena Viviente (3.8)

Arena que sale de una calabaza en la espalda y te defiende sola.

- **Escudo automático:** bloquea golpes, proyectiles y explosiones desde cualquier ángulo, sin tocar teclas. Un golpe bloqueado no cuenta como daño.
- **Armadura (J):** reduce el daño que pase el escudo; se agrieta por partes y la parte rota se cae.
- **Esfera (mantener K):** cúpula cerrada; mientras está cerrada no te movés ni atacás.
- **Ataúd (N):** la arena viaja hacia el objetivo y lo inmoviliza; se puede esquivar mientras viaja. Con el objetivo atrapado, **N** hace el funeral: lo comprime y estalla en arena, sin gore.
- **Arena Viviente:** reserva de 100 que se recarga rápido sobre arena. Los golpes muy fuertes la atraviesan en parte, mojada rinde menos y el ataúd llega a 12 bloques, con 15 s de enfriamiento.
- **Arena Viviente Infinita:** sin reserva ni enfriamientos, escudo impenetrable, armadura que se regenera, esfera irrompible, el agua no la afecta y el ataúd atrapa hasta 5 objetivos a 24 bloques. El servidor la puede deshabilitar.
- **Límites:** a los jefes solo los frena; PvP configurable; no se pueden instalar las dos juntas; nunca intercepta `/kill` ni el vacío.
- **Configuración:** sección `[living_sand]` del servidor; en el cliente se pueden bajar las partículas, quitar la sacudida de cámara y reducir los destellos.

## Instinto Supremo (3.9)

El cuerpo esquiva solo los golpes y los proyectiles, con animaciones según de dónde viene el ataque (pasos laterales, inclinarse hacia atrás, agacharse, salto hacia atrás, giro y cadena contra la lluvia de flechas). Solo te mueve a un lugar seguro: nunca a bloques, lava ni precipicios.

- **Instinto Supremo:**
  - Señal: 70% de esquive y más velocidad.
  - Con la Calma llena pasa a Dominado: 95%, contraataque, más fuerza, ráfaga (Y) y desplazamiento (O).
  - Gasta resistencia; si se acaba quedás agotado 10 s, y hay 60 s de enfriamiento.
- **Instinto Supremo Infinito:**
  - Siempre en Dominado: esquiva todo, incluso golpes simultáneos y por la espalda.
  - Sin resistencia ni enfriamientos.
  - El servidor la puede deshabilitar.
- **Efectos:** aura azulada o blanca plateada, ojos y pelo plateados, imágenes residuales, ondas de impacto y una explosión de luz al transformarse.
- **Lo que no esquiva:** caídas, ahogo, fuego, explosiones, `/kill` ni el vacío.

## Eclipse Fásico (3.10)

Implante de fase y vacío: los ataques y las paredes te atraviesan, un campo invisible devuelve lo que te toca y una llama negra quema lo que mirás.

- **Fase (M):** golpes, proyectiles y explosiones te atraviesan, y podés cruzar paredes de hasta 5 bloques si del otro lado hay lugar seguro. Nunca te asfixiás: si la fase termina dentro de un bloque, salís al hueco libre más cercano. En fase no podés pegar.
- **Llama del Vacío (P):** fuego negro hasta 32 bloques que quema 8 s, también en jefes, y el agua no la apaga. A un mob común con poca vida se lo traga una grieta en espiral. No prende bloques.
- **Campo de Inversión (pasivo):** los proyectiles vuelven a quien los disparó, los golpes empujan al atacante y le devuelven parte del daño, las explosiones se desvían y anula caídas, fuego, lava y ahogo. Un ataque devuelto no se vuelve a devolver.
- **Fusión:** cada ataque que te atraviesa o que devolvés carga la próxima llama (hasta +125%).
- **Eclipse Fásico:** energía 100, fase de 15 s con 20 s de recarga, llama a un objetivo.
- **Eclipse Fásico Absoluto:** energía infinita, fase sin límite, campo siempre encendido, llama en área de 6 bloques y halo de eclipse. El servidor la puede deshabilitar.
- **Recetas:** el normal con obsidiana, obsidiana llorosa, fragmento de eco y perla de Ender; el Absoluto con el normal, 2 estrellas del Nether y 2 lingotes de netherita. No se pueden instalar los dos juntos.
- **Lo que no cancela:** `/kill` ni el vacío.
- **Configuración:** sección `[phase_eclipse]` del servidor y del cliente.

## Implante Absoluto (3.11)

Implante divino con tres etapas y una rueda de poderes. Funciona con **Fe**, que se gana meditando (quieto, agachado o flotando), peleando y recibiendo daño.

- **Etapas:**
  - **Despierto:** al instalarlo.
  - **Ascendido:** un toque de `º`. Da vuelo y presencia dorada.
  - **Absoluto:** desde Ascendido, mantener `º` 3 s. Hay una transformación, y aparecen corona, alas de luz, anillos y cuerpo cósmico.
  - Un toque de `º` baja una etapa.
- **Rueda (mantener Alt izquierdo):** diez categorías.
  - Clic para elegir, clic derecho para cambiar el modo.
  - `1`–`9` para los accesos rápidos y `L` para la biblioteca de habilidades copiadas.
- **Poderes por categoría:**
  - **Defensa:** Intocable y Adaptación divina.
  - **Creación:** Génesis, y Reescritura con vista previa y deshacer.
  - **Destrucción:** Juicio, Singularidad y Colapso celestial.
  - **Espacio:** Omnipresencia (marcas y portales), Reino propio y Manifestación astral.
  - **Tiempo:** Tiempo detenido y Rebobinado.
  - **Mente:** Ojo del Absoluto (copia habilidades de las criaturas), Omnisciencia, Mandato, Edicto e Inteligencia divina.
  - **Gravedad:** Telequinesis, gravedad y Ascenso forzado.
  - **Invocación:** Ejército celestial.
  - **Supervivencia:** Resurrección y Escape automático.
- **Absoluto:** Fe 100, con recargas.
- **Absoluto Infinito:** Fe ilimitada, sin recargas, más alcance y más guardianes.
- **Reglas:**
  - No cambia bloques protegidos ni contenedores.
  - Por defecto no afecta a otros jugadores.
  - El rebobinado nunca duplica ítems.
  - La presencia se dibuja encima de la skin, sin reemplazarla.
- **Recetas:**
  - **Absoluto:** 4 estrellas del Nether, 2 bloques de oro, faro y ojo de Ender.
  - **Absoluto Infinito:** el Absoluto, 4 estrellas del Nether y 4 fragmentos de eco.
  - No se pueden instalar los dos juntos.
- **Lo que no cancela:** `/kill` ni el vacío.
- **Copia de habilidades de otros mods:** necesita un adaptador; sin él, no se copian.
- **Configuración:** secciones `[absolute]` y `[absolute_abilities]` del servidor, y `[absolute]` del cliente.

### Novedades del Absoluto (3.12)

- **Cuerpo animado:** respiración y postura según la etapa, inclinación al correr, brazos abiertos al caer, rodillas que ceden al aterrizar, respingo al recibir daño y un golpe con la palma abierta al atacar en Ascendido y Absoluto.
- **Modelos 3D:** halo, corona, alas articuladas con plumas, fragmentos en órbita y una rueda de adaptación dorada que avanza un radio con cada adaptación.
- **Efectos de movimiento:** sellos dorados en cada paso, anillos al aterrizar y despegar, estelas al correr y volar, y sus sonidos.
- **Transiciones cinemáticas:**
  - Al ascender, trascender y descender caen rayos ramificados, se levantan columnas de luz y se expanden ondas de choque, y los ve todo el que mira.
  - Quien se transforma ve una cámara que orbita su cuerpo, con franjas negras y el título de la etapa. **Esc** o **Enter** la saltan sin cancelar la transformación.
- **Opciones del cliente nuevas** (`[absolute]` en la configuración del cliente): `motion`, `movementEffects`, `movementSounds`, `cinematic` y `transformEffects`.

## Bio-Dial y Control Maestro (3.13)

Dispositivo de muñeca que te transforma en 10 formas alienígenas. Se coloca en una ranura de implante, y solo se permite uno por jugador.

- **Bio-Dial:** 4 hierro, 2 tinte lima, 2 redstone y 1 diamante, con el diamante en el centro. Transforma durante 3 min, con una recarga proporcional al tiempo usado (máximo 60 s).
- **Control Maestro:** el Bio-Dial en el centro, con 4 lingotes de netherita, 2 bloques de esmeralda y 2 estrellas del Nether. Sin límite de tiempo ni recarga, con todas las formas, y cambia de forma directamente.
- **Formas:**
  - Flamox, Terranix y Shocker vienen desbloqueadas.
  - Krystar, Aquarax, Infernix, Virus, Leviton, Megatank y Pixelax se desbloquean escaneando el ADN de una criatura: shulker, guardián, enderman, araña de cueva, vex, gólem de hierro y endermite.
- **Cada forma** tiene su modelo 3D animado, refinado en Blockbench, con partes que brillan. También tiene 2 habilidades, pasivas y una debilidad.
- **Al transformarte:** dial holográfico, destello, anillos de energía, sonidos propios y HUD con tiempo y enfriamientos. En los últimos 10 s hay cuenta atrás y pitidos.
- **Configuración:** las formas son datos en `data/primeimmortality/aliens`, así que un datapack las puede cambiar. Las opciones están en la configuración del servidor y del cliente.

## Más ranuras de implantes (3.14)

Hay **12 ranuras IMPLANTES** en lugar de 4, en 3 páginas de cuatro. El inventario mide lo mismo. Se cambia de página con el botón `‹1›` o con la rueda del mouse sobre las ranuras. Los implantes de mundos anteriores quedan en la página 1.

## Regeneración Prime (3.15)

El implante de Rick Prime, sólo en versión infinita. Según la fuerza del golpe se desprende una parte del cuerpo, dos, estalla todo o quedás hecho un charco de sangre que se mueve. Vuelve a crecer a la vista: tentáculos, hueso, carne y tu propia piel. La cabeza vuelve volando y la armadura encaja pieza por pieza.

- **Charco:** apretá `[` para reformarte; si no, pasa solo a los 10 segundos.
- **Prioridad:** con este implante puesto, las otras regeneraciones no actúan sobre ese golpe.
- **Receta:** 4 lingotes de netherita, aliento de dragón, 2 implantes de Rick, Regeneración Molecular Absoluta y estrella del Nether.
- **Configuración:** límites de daño y tiempos en el servidor; color de la sangre y modo con menos sangre en el cliente.

## Pistola de portales de Rick Prime (3.15)

- **Clic derecho:** dispara un portal a la pared, el piso o el techo. El segundo disparo lo enlaza con el primero.
- **Agachado + clic derecho:** menú con coordenadas, dimensión, lugares guardados e historial.
- **Cruce:** es de ida y vuelta para jugadores, criaturas, ítems y proyectiles, y conserva la velocidad. Los jefes no cruzan.
- **Seguridad:** si el destino no tiene un lugar seguro cerca, no se abre nada. Hay hasta 4 pares por jugador, y se cierran cuando su dueño se desconecta.
- **Receta:** 4 lingotes de netherita, 2 ojos de ender, cristal del End, estrella del Nether y fragmento de eco.

## Simbionte Robótico de cables (3.16)

El Simbionte normal y el Ilimitado cambian de aspecto y de movimiento: cables finos y casi negros que salen de la espalda, sin mochila.

- **Salida del cuerpo:** la piel se abre, el cable crece desde adentro y al guardarse no queda nada a la vista. El modelo anterior sigue como cuerpo "Vertebrado" en la personalización.
- **Punta según la tarea:** garra, taladro, cuchilla o tu propia arma, garra de agarre y pinza de recogida.
- **Deslizarse (modo V):** mantené salto cerca de una pared, piso o techo y los cables te llevan hacia donde mirás y caminás. Agachate para soltarte.
- **Lanzamiento cargado (H):** un toque apoya a la criatura; mantener carga la fuerza y al soltar la lanza.
- **Poda (menú B, apagada por defecto):** corta pasto, flores y hojas delante tuyo, sin tocar cultivos ni brotes.
- **Mundos anteriores:** se conservan el implante, la energía y la personalización.

## Martillo del Trueno (3.17)

No es un implante: es un objeto de mano que solo puede usar quien es digno.

- **Dignidad:** `/digno dar|quitar|ver <jugador>` (también `/worthy`), con permiso de operador. A quien no es digno se le cae y no puede levantarlo.
- **Conseguirlo:** pestaña SCIFI MAROMA del creativo, o receta con 4 lingotes de netherita, bloque de hierro, estrella del Nether y pararrayos.
- **Armadura asgardiana:** se forma pieza por pieza al sostenerlo, con casco alado y capa roja. No toca tu armadura real.
- **En el suelo:** cae como modelo 3D, se clava y agrieta el piso. Nunca es un ítem flotando y nada lo destruye.
- **Llamado:** vuelve desde cualquier lugar, incluso un cofre, el vacío u otra dimensión, rompiendo la barrera entre dimensiones.

| Acción | Control |
|---|---|
| Golpear | Clic izquierdo |
| Lanzarlo (según el modo elegido) | Toque de clic derecho |
| Rayo dirigido | Mantener clic derecho |
| Golpe sísmico | Agachado + clic derecho |
| Volar | Saltar, volver a saltar en el aire y mantener |
| Tormenta | `\` (tecla `}` en teclado latinoamericano) |
| Llamarlo | `'` (tecla `{` en teclado latinoamericano) |

### Novedades del martillo (3.18)

- **Tres formas de lanzarlo:** vuelve solo, se queda donde cae hasta que lo llames, o rompe la barrera y cae en otra dimensión.
- **Fuerza de Odín:** `/odinforce` (o `/odin force`) la prende y la apaga, con permiso de operador y solo para dignos. Golpes y poderes hacen 2,5 veces más daño; suma 10 corazones, velocidad y regeneración, con rayos y runas dorados.
- **Vuelo rápido:** unos 48 bloques por segundo.
- **Armadura a voluntad:** se apaga y se prende sin soltar el martillo, y se puede volar sin ella.
- **Cinemática:** cámara de cine para ver llegar el martillo, en el mismo mundo o rompiendo dimensiones. Se salta con Espacio.
- **Corregido:** soltar el vuelo desde muy alto ya no te expulsa de los servidores que no permiten volar.

| Acción | Control |
|---|---|
| Cambiar la forma de lanzarlo | Flecha arriba |
| Elegir la dimensión de destino | Flecha izquierda |
| Mostrar u ocultar la armadura | Flecha abajo |
| Llamarlo con cinemática | Flecha derecha |
| Vuelo rápido | Correr, mientras volás |

Servidor y clientes tienen que usar la 3.18.

## Créditos

La forma de moverse de los tentáculos está inspirada en F-Tech: Equipment (BillBodkin, port a Forge de b04, licencia MIT). Ver [`CREDITOS.md`](CREDITOS.md).

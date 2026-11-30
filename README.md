# SCIFI MAROMA 3.3.0

Mod para **Minecraft 1.20.1 con Forge** (mod id `primeimmortality`).

## Descarga

[`mods/scifi-maroma-3.3.0.jar`](mods/scifi-maroma-3.3.0.jar): abrilo y tocá **Download raw file**.

## Instalación

1. Copiá el `.jar` a la carpeta `mods` de tu Minecraft 1.20.1 con Forge.
2. Borrá de esa carpeta cualquier versión anterior (`scifi-maroma-3.x` o `primeimmortality-2.x`): comparten el mismo mod id y Forge no arranca con las dos.

## Teclas

- **R / V / G:** controles del Simbionte Robótico (V: modo Octopus, G: domo).
- **B:** menú radial de capacidades.
- **H:** acción de la capacidad resaltada.

## Implante Rueda de Adaptación

Instalalo en una ranura de implante: aparece una rueda de ocho rayos sobre tu cabeza.

- Cada tipo de daño (fuego, caída, explosión, proyectil, magia, cuerpo a cuerpo...) suma progreso propio. Al llegar a cada umbral la rueda gira 45° y ese tipo sube una etapa, de 0 a 5. Cada giro cura un poco.
- Cada etapa reduce ese daño un 20%; en la etapa 5 sos inmune a ese tipo.
- Si un golpe de un tipo que todavía no está en 5/5 te mataría, sobrevivís con un corazón: la rueda gira, ese tipo sube una etapa, tenés un instante de invulnerabilidad y te regenerás más rápido cuanto más alta es la etapa. Como máximo cinco salvaciones por tipo.
- El vacío y /kill no se salvan. Una muerte real reinicia la adaptación.
- Todos los valores están en la sección `[adaptation_wheel]` de `primeimmortality-server.toml`.

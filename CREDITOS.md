# Créditos de SCIFI MAROMA

## Referencia de movimiento del Simbionte Robótico (3.5)

La forma de moverse de los tentáculos de movimiento (`symbiont/SurfaceGrip.java`) está inspirada en el sistema de brazos de **F-Tech: Equipment** y **F-Tech: Core**:

- Autor: **BillBodkin**
- Port a Forge: **b04**
- Licencia: MIT

De esos mods se estudió el funcionamiento de `GrabSurfaceDetector`, `LocomotionController` y `LocomotionAction`: cómo se elige la dirección, cómo se buscan las superficies y cómo se puntúan los agarres. La implementación del Simbionte es propia y no copia código, sonidos, texturas ni modelos de F-Tech. Esos mods no son dependencias de SCIFI MAROMA y sus JAR no se incluyen.

Los modelos y las texturas de los tentáculos (`tools/blockbench`) son originales, hechos para este mod.

## Player Animator (dependencia desde la 3.9)

Las animaciones del Instinto Supremo se reproducen con **Player Animator** de KosmX (licencia MIT, `dev.kosmx.player-anim:player-animation-lib-forge:1.0.2-rc1+1.20`). No se incluye dentro del mod: cada cliente lo instala aparte. Las animaciones, modelos, texturas y sonidos del Instinto son originales.

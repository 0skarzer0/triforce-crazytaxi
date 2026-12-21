# Sega Triforce en el mueble de Crazy Taxi

Índice del trabajo para usar una **Sega Triforce Type 1** (NetDIMM, carga por red desde una Raspberry Pi con WiPi)
en un mueble de Crazy Taxi con volante, pedales, palanca de cambios y monitor de 31 kHz.

| Repositorio | Qué es | Estado en la placa |
|---|---|---|
| [mame2003-triforce](https://github.com/0skarzer0/mame2003-triforce) | MAME 0.78 con juegos de coches y frontend propio | Funciona en la placa: menú, juegos y reinicio al enviar otro juego; mandos nuevos y scanlines en prueba |
| [fzerogx-triforce](https://github.com/0skarzer0/fzerogx-triforce) | F-Zero GX (PAL) de GameCube convertido a Triforce: lector, mandos JVS, 480p, reinicio al enviar otro juego, pantalla de diagnóstico y tarjeta de memoria emulada (partida con todo desbloqueado, adaptada al serie de la tarjeta) | Funciona en Dolphin (partida, menús, carrera); pendiente de probar en placa |
| [mkgp-triforce](https://github.com/0skarzer0/mkgp-triforce) | Mario Kart Arcade GP 1 y 2 en un mueble que no es de Namco: parches (sin E20, IP fija, sin espera de LINK, free play, START/palanca, luz de START), recetas y buscador de direcciones para otras versiones | GP 1 funciona en la placa (2026-12-20); GP 2 también (2026-12-21) |
| [fzeroax-triforce](https://github.com/0skarzer0/fzeroax-triforce) | F-Zero AX y F-Zero AX Monster Ride (imágenes originales de Triforce): parche (sin "Motor Initializing", calibración, mandos del mueble, free play, ajustes de fábrica; en Monster Ride, además, sin la búsqueda del asiento Cycraft ni su cambio de IP), código C y receta | F-Zero AX: funciona en la placa (2026-12-21). Monster Ride: llega al título en Dolphin, sin probar en placa |
| [mkdd-triforce](https://github.com/0skarzer0/mkdd-triforce) | Mario Kart: Double Dash!! (PAL) de GameCube convertido a Triforce, con tarjeta de memoria emulada (la partida se guarda en la DIMM) | Funciona en Dolphin (menús, carrera, guardado); pendiente de probar en placa |
| [waverace-triforce](https://github.com/0skarzer0/waverace-triforce) | Wave Race: Blue Storm (PAL) de GameCube convertido a Triforce, con tarjeta de memoria emulada (partida con todo desbloqueado); sin música (streaming del lector) | Funciona en Dolphin (tarjeta, menús, carrera, velocidad correcta); pendiente de probar en placa |
| [burnout2-triforce](https://github.com/0skarzer0/burnout2-triforce) | Burnout 2: Point of Impact (PAL) de GameCube convertido a Triforce, con tarjeta de memoria emulada (partida con todo desbloqueado); música recortada para que quepa | Funciona en Dolphin (partida, menús, carrera, guardado, velocidad correcta); pendiente de probar en placa |
| [wipi-extras/osm-triforce](https://github.com/0skarzer0/wipi-extras/tree/main/osm-triforce) | El menú en pantalla de WiPi (con fotos) para la Triforce: elegir juego desde el mueble | Funciona en la placa: elegir, arrancar, cambiar desde la web, barra de carga; al encender, la Pi manda el menú si sale el error 31 (pendiente de probar) |

Relacionados: [dc2naomi](https://github.com/0skarzer0/dc2naomi) (lo mismo para NAOMI),
[wipi-extras](https://github.com/0skarzer0/wipi-extras), [crazytaxi_cabinet_info](https://github.com/0skarzer0/crazytaxi_cabinet_info).

## Montaje
- **Placa base, DIP switches**: 1-5 OFF, **6 ON**. El 6 es la frecuencia (ON = 31 kHz, OFF = 15 kHz); el 4,
  la orientación; el 5, el sincronismo (compuesto o H/V); 1-3 sin uso. Todo lo que se cargue debe salir a 480p.
- **NetDIMM**: 10.0.0.3 en la red de la Pi. La DIMM se declara en la WiPi como tipo "Sega Triforce" y con juego por
  defecto "none" mientras se hacen pruebas (si no, la WiPi la recarga en cada arranque).
- **Imágenes**: Type 1 (apploader y `boot.id` de Type 1) y en `.bin.gz`.

## Cosas comunes
- **Cifrado de comandos del lector**: la media board espera los comandos DI cifrados. Las claves válidas son las que
  deja SegaBoot en 0x80000000/4/8 al arrancar el juego; las de la cabecera de la imagen solo valen en Dolphin.
- **Entrada en modo real**: la placa salta al programa con la traducción de direcciones apagada.
- **JVS por SI**: paquete 0x70 de 128 bytes en el canal 0, con suma de control en el último byte; la respuesta tarda varios ms (no bloquear).
- **Juegos de GameCube**: el puerto 1 es la placa JVS, así que la biblioteca de mandos de Nintendo (JUTGamePad) lo
  ignora salvo que `SIProbe` diga que hay un mando de GameCube. La tarjeta de memoria se emula sustituyendo las cinco
  funciones de la biblioteca CARD que tocan el hardware y guardando una copia en la DIMM, que la Pi puede leer por la
  red (detalles en [mkdd-triforce](https://github.com/0skarzer0/mkdd-triforce)).
- **Reinicio al recibir otro juego**: la NetDIMM pasa las órdenes de la Pi por un buzón en la DIMM (tamaño − 7 MB),
  que el programa consulta con el comando DI 0xAB y una lectura de 32 bytes. Al ver la petición de "modo host",
  contesta y se reinicia. Funciona en el MAME (detalles en [mame2003-triforce](https://github.com/0skarzer0/mame2003-triforce)).
- **Juegos de GameCube** ([mkdd-triforce](https://github.com/0skarzer0/mkdd-triforce),
  [waverace-triforce](https://github.com/0skarzer0/waverace-triforce),
  [burnout2-triforce](https://github.com/0skarzer0/burnout2-triforce)): imagen compacta de menos de 496 MB (alias en el
  FST), comandos del lector cifrados en los sitios donde la biblioteca DVD los lanza, ID del disco repuesto en
  0x80000000, vídeo a 480p por el camino NTSC progresivo del juego y un módulo C en el antiguo inicio de la arena.
  - **Tarjeta de memoria emulada**: se sustituyen solo las primitivas de hardware de la biblioteca CARD; la tarjeta
    vive en RAM, se copia a la DIMM (0x1F400000) y `tf_card.py` la baja o sube por red desde la Pi, como las VMU de
    [dc2naomi](https://github.com/0skarzer0/dc2naomi). Las partidas con todo desbloqueado salen de
    [gc-saves.com](https://gc-saves.com/) (de la misma región que el juego) y entran con `mkcard.py`.
  - **Sin música por streaming** (DTK): la media board no la tiene. Los ficheros de streaming, alineados a 32 KB
    (`--align` del constructor de imágenes de fzerogx-triforce) para que el SDK no se queje.
  - **El juego puede mirar el tipo de mando** con `SIProbe` (Mario Kart DD, Burnout 2): el puerto 1 de la Triforce
    es la placa JVS y hay que hacer que conteste "mando de GameCube" o el juego no lo atiende.
  - **El apploader no carga secciones por encima de 0x80700000**: si la arena empieza más arriba (Burnout 2), el
    módulo viaja más abajo y se copia a su sitio al arrancar.
  - **Pruebas en Dolphin**: borrar `Triforce/tridimm_<ID>.bin` de la carpeta de usuario para empezar con la tarjeta
    de la imagen; usar un Dolphin con su propia carpeta (`-u`) y cerrar solo ese proceso; un modo de prueba que pulse
    START pausa la carrera.

## Fuentes
- [Dolphin: Rise of the Triforce](https://dolphin-emu.org/blog/2026/02/16/rise-of-the-triforce/) y su código
  (AMMediaboard, SI_DeviceAMBaseboard).
- [cdmn1/triforce-ikrg](https://github.com/cdmn1/triforce-ikrg), [OpenGP](https://github.com/OpenGP-dev/OpenGP).
- DIP switches: manual de Sega de Virtua Striker 2002 y
  [arcade-projects](https://www.arcade-projects.com/threads/filterboard-dip-settings-for-video-modes-chihiro-triforce-naomi-1-2.2803/).

# Plants vs. Zombies 2 para Xbox 360 (port de fans)

![Portada](cover/banner.jpg)

Port **no oficial** de *Plants vs. Zombies 2* para Xbox 360, hecho por fans y sin ánimo de lucro. El juego está adaptado al mando y a la televisión, con un motor propio escrito en C++ para la consola.

> [!IMPORTANT]
> Este proyecto **no está afiliado, respaldado ni patrocinado** por Electronic Arts, PopCap Games ni Microsoft.
> Los personajes, modelos, animaciones, canciones, sonidos, textos y marcas **pertenecen a sus respectivos dueños**. Más detalles en [Aviso legal y créditos](#aviso-legal-y-créditos).

## Qué incluye

- **La Casa del Jugador y 11 mundos:** Antiguo Egipto, Mares Piratas, Salvaje Oeste, Futuro Lejano, Edad Oscura, Playa de la Gran Ola, Cuevas Congeladas, Ciudad Perdida, Vueltacasete de Neón, Pantano del Jurásico y Tiempos Modernos.
- **Más de 200 plantas** con sus Nutrientes, además de atuendos.
- **Zombis de cada mundo**, con sus habilidades, y los combates contra el Dr. Zombi.
- **Otros modos:** Rompejarrones, Fiestas de piñatas, Desafíos del Jardín y zonas infinitas.
- **Jardín Zen, almanaque y tienda.** La tienda usa solo monedas y gemas ganadas jugando; no hay compras con dinero real.
- **Cooperativo local** para 2 jugadores.
- **Modo Versus**, plantas contra zombis, en la misma consola o entre dos consolas por System Link.
- **Progreso guardado** en el perfil de la consola.

## Requisitos

- Una Xbox 360 capaz de ejecutar software propio (por ejemplo, RGH), o el emulador [Xenia Canary](https://github.com/xenia-canary/xenia-canary).
- Unos **2 GB** libres.
- Un mando. Hacen falta dos para el cooperativo y el Versus en la misma consola.

## Instalación

Estos archivos deben estar **juntos en la misma carpeta**:

| Archivo | Contenido | Tamaño aproximado |
|---|---|---|
| `default.xex` | El juego | 5 MB |
| `data.pak` | Niveles, datos y animaciones | 40 MB |
| `textures.pak` | Imágenes | 750 MB |
| `audio.pak` | Música y sonidos | 1,27 GB |

### En la consola

1. Copia la carpeta al disco duro o a una memoria USB, por ejemplo en `Hdd1:\Games\PvZ2\`.
2. Abre `default.xex` desde tu lanzador (Aurora, por ejemplo).

**Carátula en Aurora (opcional):** copia `cover/50565A32` dentro de `Aurora\User\Import\` y elige **Settings > Assets > Import**.

### En Xenia Canary

Arrastra `defeault.xex` sobre `xenia_canary.exe`, o ábrelo desde el menú del emulador.

## Controles

Durante la partida:

| Botón | Acción |
|---|---|
| Stick izquierdo | Mover el cursor |
| Cruceta | Mover el cursor casilla a casilla |
| **A** | Plantar y recoger soles |
| **X** (mantener) | Quitar la planta con la pala |
| **Y** | Cambiar la velocidad del juego |
| **B** | Comprar un Nutriente con monedas (púlsalo dos veces) |
| **LB / RB** | Elegir planta |
| **LT** | Dar un Nutriente a la planta bajo el cursor |
| **RT** (mantener) | Arrastrar la vagoneta bajo el cursor |
| **START** | Pausa |

En cooperativo, el segundo jugador entra con **START** y sale con **BACK**.

## Estado del proyecto

El port sigue en desarrollo y puede tener errores. También hay diferencias con el juego original: algunos zombis y eventos todavía no están, y ciertos detalles son una interpretación propia.

Al actualizar, puede que no se pueda continuar una partida guardada a mitad de nivel.

Si encuentras un fallo, abre un *issue* e indica:

- el mundo y el nivel;
- qué ha pasado y qué esperabas;
- si juegas en consola o en Xenia;
- una foto o un vídeo, si puedes.

## Aviso legal y créditos

Este es un **trabajo de fans para fans**, sin fines comerciales. No se vende ni se aceptan pagos por él. **Si has pagado por este port, te han estafado.**

- ***Plants vs. Zombies*** y ***Plants vs. Zombies 2***, junto con sus personajes, modelos, ilustraciones, animaciones, música, efectos de sonido, textos, logotipos y marcas, son propiedad de **Electronic Arts Inc.** y **PopCap Games**, o de sus respectivos titulares.
- **Xbox** y **Xbox 360** son marcas de **Microsoft Corporation**.
- Las demás marcas, canciones y obras que puedan aparecer pertenecen a sus respectivos dueños.

El autor de este port **no reclama ningún derecho** sobre ese material. Lo único propio es el trabajo de adaptación a Xbox 360. Este repositorio no concede ninguna licencia sobre el contenido original.

Si te gusta el juego, apoya a sus creadores y juega a la versión oficial.

**Titulares de derechos:** si eres titular de algún contenido y quieres que se retire, abre un *issue* en este repositorio y se atenderá la petición.

Gracias a PopCap por crear *Plants vs. Zombies*, y a la comunidad que lo mantiene vivo.

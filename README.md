# War Tank

Juego original de tanques en el navegador, creado por NousLogic e inspirado en los clásicos de tanques de los años 80. Sin afiliación con Namco ni con Battle City.

## Jugar

La URL pública es <https://interactivo.nouslogic.xyz/war-tank>. La información del proyecto está en <https://interactivo.nouslogic.xyz/war-tank/acerca-de>.

## Modos

- **Un jugador:** defiende tu base contra oleadas de enemigos.
- **Cooperativo:** dos jugadores contra más enemigos.
- **Versus:** duelo con bases opuestas.

## Controles

- Jugador 1: `WASD` para mover y `Espacio` para disparar.
- Jugador 2: flechas para mover y `0` para disparar.
- Con un jugador también sirven las flechas.
- `P` pausa, `F` pantalla completa, `1`/`2`/`3` eligen modo y `Enter` inicia.
- En móvil: cruceta y botón de fuego, o deslizar sobre el juego y doble toque para disparar.

El récord y las mejores puntuaciones se guardan localmente en el navegador.

## Despliegue

Sitio estático de un solo archivo (`index.html`), sin build. En Cloudflare Pages:

- Framework preset: **None**
- Build command: *(vacío)*
- Build output directory: `/`
- Production branch: `main`

El proyecto de Cloudflare Pages se enmascara desde Interactivo mediante una Pages Function, igual que JavaViva, NousPixel y NousAudio.

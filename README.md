<p align="center">
  <img src="assets/cafetulia-isologo.png" alt="Cafetulia — juego de mesa digital" width="380">
</p>

<h1 align="center">Cafetulia</h1>

<p align="center"><strong>Un juego digital cozy de tertulia y café para 2–4 jugadores.</strong></p>

<p align="center">
  <a href="https://cafetulia.onrender.com"><strong>▶ Jugar ahora</strong></a>
  ·
  <a href="ROADMAP.md">Hoja de ruta</a>
  ·
  <a href="DEVLOG.md">Novedades</a>
  ·
  <a href="PRENSA.md">Prensa</a>
</p>

> **Estado:** v1.2.5 en preparación · v1.1 estable en juego · Proyecto de TFG 2026 · Código fuente privado.

---

## ¿Qué es Cafetulia?

Cafetulia es un juego online para **2–4 personas** inspirado en los clásicos juegos de mesa de cafetería. Cada partida es una tertulia: sientas invitados de distintos países en las mesas, compartes sillas, sirves en la barra y sumas monedas de 1, 5 y 10.

La idea es sencilla: **quedar, conversar y jugar una partida corta** sin instalar nada. Se juega desde el navegador, en móvil o en PC.

El arte es original y cálido: papel, madera, latón, cerámica y un vaso de café que hace de menú. La portada se puede girar para cambiar de mundo: **Tertulia**, **Lluvia** y **Noche**.

## Características

- **Online y sin instalación:** PWA jugable desde el navegador e instalable como aplicación.
- **2–4 jugadores:** salas privadas con código de 6 caracteres.
- **Bots de la casa:** para completar mesa o jugar solo.
- **Tres atmósferas:** Tertulia, Lluvia y Noche, con su propia luz, etiqueta y ambiente.
- **Tablero ilustrado:** 24 mesas, 68 sillas, 28 sillas compartidas y 20 plazas de barra.
- **Fichas y monedas:** invitados de 12 países, monedas de 1/5/10 y puntuaciones claras.
- **Lobby de mesa preparada:** elige asiento, ajusta bots, tiempo y comensales.
- **Móvil cuidado:** tabla de puntuaciones 2×2, cartas táctiles y aviso de orientación vertical.
- **Cosas que molan:** nombres de fundador con aura, retratos ilustrados y una postal final de despedida.

## Novedades de la v1.2.5 (en preparación)

La próxima actualización, todavía en preparación, trae:

- **La portada se revela más ligera:** los textos y botones siguen entrando escalonados, pero el vaso 3D aparece ya quieto en su sitio, sin encogerse ni recolocarse.

Arreglos:

- **Vaso sin saltos al cargar:** corregido el salto del vaso al hacer el primer scroll: la escena 3D ya no se escala en la animación de entrada, que era la causa del tirón.

La v1.2.5 incluye además todo lo de la v1.2.4 (sonido al girar el vaso, comodines con brillo iridiscente y destellos, cambio de mote desde tu ficha, avatar centrado y aviso con Recargar si la carga no llega), lo de la v1.2.3 (cuenta y avatar en un solo botón, ficha de invitado e icono de Ajustes en forma de tuerca), la v1.2.2 (nueva fanfarria de victoria «Victoria» y nota de vibración en iPhone), la v1.2.1 (sonidos renovados con instrumentos reales, monedas de siempre, elegir ficha más a gusto, avisos suaves, botones más vivos, portada más fina, ajustes más despejados y los arreglos del comodín y del vaso) y la v1.2.0 (cuentas opcionales con mote, descarga y eliminación de datos, partidas persistentes, chat más vivo y Novedades dentro del juego). El detalle está en [DEVLOG.md](DEVLOG.md) y en las [notas de la versión v1.2.5](https://github.com/Oli358/cafetulia/releases/tag/v1.2.5).

## Capturas

<p align="center">
  <img src="assets/portada.png" alt="Portada de Cafetulia" width="820">
</p>

<p align="center">
  <img src="assets/lobby.png" alt="Lobby de Cafetulia" width="410">
  <img src="assets/partida.png" alt="Partida de Cafetulia" width="410">
</p>

<p align="center">
  <img src="assets/movil.png" alt="Cafetulia en móvil" width="260">
</p>

## Cómo se juega

1. Entra en [cafetulia.onrender.com](https://cafetulia.onrender.com).
2. Crea una sala o únete con el código de 6 letras que te pasen.
3. Elige tu ficha, tu asiento y los bots si hacen falta.
4. Toca una carta y una silla para sentar al invitado. El servidor comprueba la jugada.
5. Suma monedas, completa mesas y termina con la mejor cuenta de la casa.

> **Nota:** el servicio está en el plan free de Render. Si nadie ha jugado en un rato, el primer acceso puede tardar unos segundos en despertar. Después va normal.

## Hoja de ruta

La versión pública actual es **v1.1**; la **v1.2.5** está en preparación. Después queremos integrar:

- Logros, retos y progresión ligera para las partidas.
- Cosméticos desbloqueables y detalles de personalización.
- Servidor propio (VPS), dominio y copias de seguridad.
- Más contenido y pequeños detalles de ambientación.

Sin fechas prometidas: el proyecto se está construyendo con calma y cuidado. Puedes seguir los avances en [DEVLOG.md](DEVLOG.md).

## Tecnología

Cafetulia es una aplicación web:

- **Cliente:** TypeScript, React, Vite, Tailwind CSS y Three.js para la escena 3D del vaso.
- **Servidor:** Node.js, Express y PostgreSQL 17.
- **Pruebas:** Vitest y Playwright.
- **Despliegue:** Render (y servidor propio en preparación).

El **código fuente es privado**. Este repositorio es solo el escaparate público del juego: información, capturas, hoja de ruta y novedades.

## Créditos

- **Arte, diseño, código y textos:** equipo de Cafetulia.
- **Modelos 3D de grano de café, canela y anís:** [Poly by Google](https://poly.pizza/), licencia [CC BY 3.0](https://creativecommons.org/licenses/by/3.0/), vía Poly Pizza.
- **Sonido:** efectos con muestras de instrumentos de MuseScore General SoundFont (MIT/CC0).
- **Tipografías:** Fraunces y Nunito Sans (SIL Open Font License).

## Licencia

© 2026 Cafetulia. **Todos los derechos reservados.**

El código, las mecánicas, los textos, las ilustraciones y los assets originales son propiedad de sus autores. No se permite copiar, modificar, distribuir, vender ni reutilizar el contenido sin permiso escrito. Consulta [LICENSE.md](LICENSE.md).

## Contacto

¿Feedback, una partida o una colaboración? Abre un issue en este repositorio o escríbeme desde GitHub: [@Oli358](https://github.com/Oli358).

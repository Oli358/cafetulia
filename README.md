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

> **Estado:** v1.2.1 en preparación · v1.1 estable en juego · Proyecto de TFG 2026 · Código fuente privado.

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

## Novedades de la v1.2.1 (en preparación)

La próxima actualización, todavía en preparación, trae:

- **Sonidos nuevos con instrumentos de verdad:** los avisos de la partida y de los menús suenan con marimba, vibráfono, xilófono, arpa, campanas, trompeta con sordina, piano, flauta, fagot, kalimba y acordeón, cada uno con su carácter.
- **Las monedas vuelven a sonar como siempre:** el tintineo original y su aviso de penalización se quedan tal cual te gustaban, y «Listo» gana cuerpo con un toque más profundo.
- **Elegir ficha más a gusto:** un toque corto y claro de madera y xilófono al seleccionar una carta de la mano, pensado para repetirlo sin fatiga.
- **Avisos más suaves:** el aviso de subtítulos de la partida es más corto y grave, y abrir o cerrar ventanas suena con dos notas de arpa tranquilas.
- **Botones más vivos:** todos los botones muestran ahora la manita al pasar por encima, y los de la portada (tu cuenta, Entrar, Tutorial, Reglas y Novedades) se elevan con un halo cálido al señalarlos.
- **Portada más fina:** el vaso ya no da un salto al abrir el menú de salas; gira y se coloca con suavidad.
- **Ajustes más despejados:** menos texto explicativo y un único botón para cerrar.

Arreglos:

- Corregido el aviso de «Mesa completa» que aparecía en todas las casillas al elegir un comodín después de colocar una ficha normal.
- Corregido el salto del vaso de la portada al abrir el menú de salas.
- Mejorado el equilibrio de los sonidos de la interfaz y de la partida.

La v1.2.1 incluye además todo lo anunciado para la v1.2.0: cuentas opcionales con mote, descarga y eliminación de datos, partidas persistentes, chat más vivo y Novedades dentro del juego. El detalle está en [DEVLOG.md](DEVLOG.md) y en las [notas de la versión v1.2.1](https://github.com/Oli358/cafetulia/releases/tag/v1.2.1).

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

La versión pública actual es **v1.1**; la **v1.2.1** está en preparación. Después queremos integrar:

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

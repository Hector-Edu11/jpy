# 🌙 UMBRA: La cueva olvidada

¡Hola, explorador o exploradora! Este documento explica cómo está construido el juego, con palabras sencillas. No hace falta saber programar para empezar a entenderlo.

## 🎮 ¿Qué hace el juego?

Controlas a un pequeño explorador dentro de una cueva. Tienes que:
1. Moverte a izquierda y derecha.
2. Saltar por las plataformas.
3. Recoger los 5 cristales brillantes.
4. Llegar a la puerta del final.

Puedes usar **A y D**, las **flechas**, y para saltar **W**, **flecha arriba** o **espacio**. En móvil aparecen botones táctiles.

## 📁 Archivos del proyecto

- `index.html`: contiene la página, los dibujos, los controles y las reglas del juego.
- `.github/workflows/pages.yml`: le dice a GitHub cómo publicar el juego en GitHub Pages.

## 🧩 Las tres partes de una página web

- **HTML**: pone las piezas en la página, como el título, el marcador y el lienzo donde se juega.
- **CSS**: pinta y coloca esas piezas. Es como elegir los colores y decorar una habitación.
- **JavaScript**: hace que el juego funcione: mueve al personaje, detecta los cristales y decide cuándo ganas.

---

## 🔎 Guía línea por línea de `index.html`

Los números se refieren a las líneas actuales de `index.html`. Algunas líneas son largas porque varias instrucciones están escritas juntas para ahorrar espacio. Aquí explicamos cada línea y, cuando hay muchas instrucciones juntas, qué hace cada grupo.

### Líneas 1–15: preparar la página y vestirla

| Línea | Explicación para principiantes |
|---|---|
| 1 | Le dice al navegador: «Este archivo usa HTML moderno». |
| 2 | Empieza la página y dice que el idioma es español (`es`). |
| 3 | Abre la zona de información que no se ve como contenido normal. |
| 4 | Permite usar letras y símbolos como ñ, ¡ y ✦ correctamente. |
| 5 | Hace que la página se adapte al tamaño de la pantalla, también en móviles. |
| 6 | Elige el color oscuro que puede usar la barra del navegador en algunos móviles. |
| 7 | Pone el nombre que aparece en la pestaña del navegador. |
| 8 | Empieza el CSS, que es la parte que decora la página. |
| 9 | Pide dos tipos de letra de Google Fonts: una para títulos y otra para pequeños datos. Si no se descargan, el navegador usa letras alternativas. |
| 10 | Crea colores con nombres. Así podemos escribir `var(--gold)` en vez de repetir el mismo color dorado. |
| 11 | Ajusta el tamaño de las cajas y el aspecto general del fondo y del cuerpo de la página. `box-sizing` hace más fácil calcular tamaños; `body` ocupa la pantalla y centra el juego. |
| 12 | Da estilo al contenedor, al encabezado, al título, al texto pequeño y a la etiqueta del nivel. Organiza los elementos y define sus tamaños, espacios y colores. |
| 13 | Decora el marco del juego, el lienzo, el marcador, las ventanas de inicio/fin y los botones. También define cómo se ven las teclas y los controles de móvil. |
| 14 | Termina las reglas CSS. |
| 15 | Cierra la zona de información de la página. |

**Palabras de CSS que aparecen aquí:**
- `color`: color de las letras.
- `background`: color o imagen del fondo.
- `margin`: espacio por fuera de una caja.
- `padding`: espacio por dentro de una caja.
- `border`: borde de una caja.
- `display: flex` o `grid`: maneras de ordenar las piezas.
- `@media`: reglas especiales para pantallas pequeñas.
- `#nombre`: busca un elemento por su identificador.
- `.nombre`: busca elementos que tengan esa clase.

### Líneas 16–25: las piezas que vemos

| Línea | Explicación para principiantes |
|---|---|
| 16 | Empieza el contenido visible y crea el contenedor principal del juego. |
| 17 | Dibuja la cabecera: nombre UMBRA, título, frase y etiqueta «Nivel 01». |
| 18 | Crea el marco de juego y el elemento `canvas`. El canvas es como una hoja en blanco donde JavaScript dibuja la cueva y al personaje. Tiene 960 píxeles de ancho y 540 de alto. |
| 19 | Crea el marcador. `status` enseña el estado del nivel y `gems` enseña cuántos cristales llevas. |
| 20 | Crea la pantalla de bienvenida y el botón para entrar en la cueva. |
| 21 | Crea la pantalla que aparece cuando ganas y su botón para volver a jugar. |
| 22 | Crea la pantalla que aparece si el personaje cae y su botón para intentarlo otra vez. |
| 23 | Cierra las cajas del marco y de la pantalla del juego. |
| 24 | Enseña los controles del teclado, una pista y los botones para móviles. |
| 25 | Cierra el contenedor principal. |
 
### Líneas 26–33: preparar el cerebro del juego

| Línea | Explicación para principiantes |
|---|---|
| 26 | Empieza el JavaScript, las instrucciones que hacen funcionar el juego. |
| 27 | Abre una función que se ejecuta inmediatamente. Es como encender el cerebro del juego al cargar la página. |
| 28 | Busca el canvas, prepara su herramienta de dibujo (`ctx`) y guarda el ancho (`W`) y el alto (`H`). |
| 29 | Guarda en `ui` las pantallas y textos que tendremos que cambiar durante la partida. |
| 30 | Crea una lista de plataformas. Cada una tiene posición `x`, posición `y`, ancho `w` y alto `h`. |
| 31 | Crea la lista de los cinco cristales y guarda dónde está cada uno. |
| 32 | Crea al jugador. Guarda su posición, tamaño, velocidad horizontal (`vx)), velocidad vertical (`vy)) y si está tocando el suelo. |
| 33 | Prepara las teclas pulsadas, la cámara, el conjunto de cristales recogidos y varios estados de la partida. |

### Líneas 34–41: funciones y controles

| Línea | Nombre | ¿Qué hace? |
|---|---|---|
| 34 | `reset()` | Empieza o reinicia una partida. Coloca al jugador al principio, pone sus velocidades a cero, devuelve la cámara al inicio, olvida los cristales recogidos, activa el juego y esconde las pantallas de bienvenida, victoria y derrota. |
| 35 | `updateHud()` | Actualiza los textos de arriba. Enseña el número de cristales y si el nivel está en exploración o completado. |
| 36 | `down(e)` | Cuando pulsas una tecla, la guarda como «pulsada». También evita que algunas teclas muevan la página del navegador mientras juegas. |
| 37 | `up(e)` | Cuando sueltas una tecla, la marca como «no pulsada». |
| 38 | — | Conecta las funciones anteriores con el teclado: escucha cuándo pulsas y sueltas teclas. |
| 39 | `bind(id,key)` | Conecta un botón táctil con una tecla del juego. Al tocarlo, activa el movimiento; al levantar el dedo o salir del botón, lo desactiva. |
| 40 | — | Conecta los botones de móvil: izquierda, derecha y salto. |
| 41 | — | Hace que los botones de empezar, volver a jugar y reintentar llamen a `reset()`. |

### Líneas 42–52: dibujar la cueva y sus objetos

| Línea | Nombre | ¿Qué hace? |
|---|---|---|
| 42 | `cave()` | Pinta el fondo de la cueva con un degradado, es decir, un color que cambia poco a poco. |
| 43 | — | Dibuja formas oscuras en el techo para que parezcan rocas puntiagudas. La cámara hace que parezca que avanzamos. |
| 44 | — | Dibuja pequeños puntos suaves que parecen polvo o luces flotando en el aire. |
| 45 | — | Cierra la función `cave()`. |
| 46 | `drawPlatform(p)` | Dibuja una plataforma. Usa la posición de la plataforma y la cámara, y pinta la parte superior y pequeñas marcas de roca. |
| 47 | `draw()` | Empieza a dibujar un fotograma completo: guarda el estado del pincel, pinta la cueva y añade rocas en la parte inferior. |
| 48 | — | Recorre todas las plataformas y dibuja cada una con `drawPlatform()`. |
| 49 | — | Recorre los cristales. Si uno ya fue recogido no lo dibuja. Si sigue ahí, lo hace brillar y flotar un poquito. |
| 50 | — | Dibuja la puerta antigua al final del camino, con su marco dorado y su pomo brillante. |
| 51 | — | Dibuja al jugador: sombra, cabeza, cuerpo, ojos, piernas y una pequeña franja de color. |
| 52 | — | Restaura el estado del pincel y termina `draw()`. |

### Líneas 53–62: las reglas y el bucle del juego

| Línea | Nombre | ¿Qué hace? |
|---|---|---|
| 53 | `tick(t)` | Es el corazón del juego. Calcula cuánto tiempo pasó desde el fotograma anterior. Si la partida está activa, lee izquierda, derecha y salto, mueve al jugador y aplica la gravedad para que caiga cuando está en el aire. |
| 54 | — | Si el jugador toca una plataforma puede volver a saltar. Al saltar, recibe un impulso hacia arriba y se gasta la posibilidad de saltar otra vez hasta tocar suelo. |
| 55 | — | Comprueba si el jugador toca algún cristal que aún no ha recogido. Si lo toca, lo añade a la colección y actualiza el marcador. |
| 56 | — | Si el jugador cae demasiado abajo, termina la partida y enseña la pantalla de reintento. |
| 57 | — | Si llega a la puerta y ya tiene los cinco cristales, gana y aparece la pantalla de victoria. |
| 58 | — | Mueve la cámara para seguir al jugador, sin dejar que se aleje demasiado del escenario. |
| 59 | — | Dibuja el nuevo fotograma y pide al navegador que vuelva a ejecutar `tick()` para el siguiente. |
| 60 | — | Pide el primer fotograma. Así arranca el bucle de animación. |
| 61 | — | Cierra la función que se había iniciado en la línea 27. |
| 62 | — | Cierra el bloque JavaScript y las etiquetas finales de la página HTML. |

---

## 🧠 Diccionario de palabras de programación

- **Variable**: una cajita donde guardamos algo, como la posición del jugador.
- **Función**: una receta de pasos que podemos ejecutar cuando queramos.
- **Lista (array)**: una fila de cajitas, por ejemplo, todas las plataformas.
- **Objeto**: una cajita con varias etiquetas dentro, como el jugador con su posición y tamaño.
- **Bucle**: repetir instrucciones muchas veces.
- **Condición (`if`)**: una pregunta de sí o no. Por ejemplo: «¿Ha recogido todos los cristales?».
- **Evento**: algo que ocurre, como pulsar una tecla.
- **Canvas**: una zona donde el programa puede dibujar.
- **Gravedad**: la fuerza que hace que el personaje baje cuando está en el aire.
- **Cámara**: la parte del mundo que vemos en la pantalla.
- **Fotograma**: una imagen de las muchas que se muestran rápidamente para crear movimiento.

## 🛠️ ¿Cómo cambiar cosas?

- Cambia los textos de las líneas 17–24 para poner tus propias palabras.
- Cambia los colores de las líneas 10–13 para cambiar el aspecto.
- Cambia las posiciones de las plataformas en la línea 30.
- Cambia las posiciones de los cristales en la línea 31.
- Cambia el punto de inicio del jugador en la línea 32.
- Cambia la fuerza del salto en la línea 54. Un número más grande en valor absoluto hace un salto más fuerte.
- Cambia el dibujo del personaje en la línea 51.

**Consejo:** haz una copia antes de cambiar el código. Si algo deja de funcionar, podrás volver a la versión anterior.

## 🌐 Jugar

Cuando GitHub Pages esté publicado, el juego se puede abrir en:

https://hector-edu11.github.io/jpy/

Código fuente: [index.html](./index.html)

---

Hecho para aprender jugando. ¡Cada gran programador empieza con una primera línea! 🚀

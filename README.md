# Memorama de Calidad

Memorama interactivo para la Feria de Calidad de Ingeniería de Manufactura. Cada par une un dibujo o foto con su nombre y una explicación corta, para jugar y aprender sobre producto, piezas y temas de calidad.

Todo está en un solo archivo (`index.html`), sin instalación ni servidor.

## Cómo usarlo

- **Directo en la computadora:** descarga `index.html` y ábrelo con Chrome o Edge.
- **En línea con GitHub Pages:** en el repositorio ve a *Settings → Pages*, en *Source* elige *Deploy from a branch*, rama `main` y carpeta `/ (root)`, y guarda. En un par de minutos queda publicado en `https://erikbandall.github.io/memoramadana/`.

## Modos de juego

- **Individual (stand):** mide tiempo e intentos, da de 1 a 3 estrellas y guarda un ranking del día por tamaño de tablero.
- **Por equipos:** de 2 a 4 equipos. Si un equipo acierta, sigue tirando; si falla, pasa el turno.
- **Tablero:** 6, 8, 10 o 12 pares.
- **Tipo de pareja:** *dibujo o foto ↔ nombre* (para aprender) o *dos cartas iguales* (clásico).
- Opción para mostrar todas las cartas 3 segundos al inicio.

## Pares incluidos (21)

- **Producto:** eje trasero, eje delantero, barra cardán.
- **Piezas:** cruceta, yugo, corona y piñón, junta homocinética, rodamiento.
- **Calidad:** 5S, Poka-Yoke, Andon, Pareto, Ishikawa, torquímetro, vernier, etiqueta roja, PDCA, gráfica de control, pasa/no pasa, primera pieza, marca de torque.

Los dibujos son ilustraciones genéricas hechas para este juego.

## Fotos reales y logos de clientes

Desde el botón **Fotos y pares**:

- Elige el tema (Producto, Piezas, Clientes o Calidad) y sube una o varias fotos; cada foto se vuelve un par y solo hay que escribir su nombre.
- En cualquier par de ejemplo, **Poner foto** cambia el dibujo por una foto real.
- El logo de la empresa se carga en *Nuevo juego → Cargar logo* y aparece en el reverso de las cartas.

## Inicio de sesión

Al abrir la página aparece una pantalla de acceso con dos perfiles:

- **Jugador:** escribe su nombre (y, si quiere, su número de empleado) y entra directo a una partida individual. No ve los botones de configuración ni de edición. Al terminar, la sesión se cierra para el siguiente jugador.
- **Organizador:** entra con PIN. Puede configurar el juego, editar el contenido y borrar el ranking. **El PIN de fábrica es `1234`**: cámbialo en *Nuevo juego → Nuevo PIN de organizador* en la computadora que se usará en la feria.

> Es un control de acceso sencillo para la feria, no una medida de seguridad: el código es visible en el repositorio y el PIN se guarda solo en el navegador.

## Notas

- Las fotos, el logo y el ranking se guardan solo en el navegador donde se cargaron. Prepara el juego en la misma computadora que se usará en la feria.
- Usa fotos ligeras: el navegador tiene espacio limitado y la app avisa si se llena.

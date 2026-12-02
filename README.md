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

Al abrir la página se pide usuario y contraseña de administrador. Una vez dentro, todo funciona igual.

- **Usuario:** `admin`
- **Contraseña de fábrica:** `1234`. Cámbiala en *Nuevo juego → Cambiar contraseña de administrador*, en la computadora que se usará en la feria.
- La sesión se mantiene mientras la pestaña esté abierta; el botón **Cerrar sesión** vuelve a pedir el acceso.

> Es un control de acceso sencillo para la feria, no una medida de seguridad: el código es visible en el repositorio y la contraseña se guarda solo en el navegador.

## Base de datos (Turso)

La página puede guardar todo en una base de datos [Turso](https://turso.tech). Así no se pierde nada al cambiar de computadora o borrar el navegador.

**1. Crear la base y el token** (con el [CLI de Turso](https://docs.turso.tech/cli/introduction)):

```bash
turso db create feria-calidad
turso db show feria-calidad --url      # libsql://feria-calidad-TU-ORG.turso.io
turso db tokens create feria-calidad   # token de lectura y escritura
```

También se puede hacer desde el panel web de Turso.

**2. Conectar:** inicia sesión y en *Nuevo juego → Base de datos Turso* pega la URL y el token. Luego toca **Conectar y probar**. Las tablas se crean solas. La ruleta y el memorama pueden usar la misma base.

**3. Guardar la conexión para cualquier computadora (recomendado):** la URL y el token se guardan en el navegador, y cada dirección o computadora nueva empieza sin ellos. Para no volver a pegarlos:

1. Cambia la contraseña de administrador por una de al menos 8 caracteres.
2. En el recuadro de Turso, en *Guardar la conexión en el repositorio (cifrada)*, escribe esa contraseña y toca **Generar conexión cifrada**.
3. Copia el texto y pégalo como contenido completo de `conexion.json` en este repositorio. Al guardar, Vercel o GitHub Pages publican de nuevo.

Desde ese momento, en cualquier computadora basta con iniciar sesión (`admin` y tu contraseña) para entrar y conectarse a Turso. El archivo está cifrado con AES-256 y solo se abre con la contraseña. Si `conexion.json` existe, la contraseña de fábrica deja de funcionar. Si cambias la contraseña, genera y guarda el archivo otra vez.

**Qué se guarda**

- `ajustes`: configuración, nombre del evento y logo.
- `memorama_pares`: todos los pares con sus nombres, descripciones y fotos.
- `partidas`: cada partida terminada (modo, jugador o equipo ganador, puntaje, aciertos, intentos, duración y fecha). El ranking del día se calcula de aquí. "Borrar ranking" solo oculta las partidas, no las elimina.
- `accesos`: cada inicio y cierre de sesión.

Si se cae el internet, los registros se guardan en el navegador y se envían solos al reconectar. El indicador del encabezado muestra el estado.

**Consultas útiles** (en `turso db shell feria-calidad`):

```sql
-- Partidas del día
SELECT app, modo, jugador, puntaje, aciertos, total, intentos, duracion_s, fin
FROM partidas WHERE fecha = date('now','localtime') ORDER BY fin;
```

> **Seguridad:** el token se guarda en el navegador de la computadora donde lo capturaste, no en este repositorio. Nunca lo escribas en el código, porque el repositorio es público. Con el token, cualquiera puede leer y modificar la base: úsala solo para la feria y revoca el token al terminar (`turso db tokens invalidate feria-calidad`).
>
> La conexión funciona desde GitHub Pages o abriendo el archivo en la computadora.

## Logo

Para que el logo aparezca siempre, en cualquier computadora, súbelo al repositorio con el nombre **`logo.png`**, junto a `index.html`. En GitHub se hace con *Add file → Upload files*. La página lo carga sola. Un logo cargado desde la app con *Cargar logo* tiene prioridad, pero solo se ve en ese navegador o en Turso si está conectado.

## Notas

- Las fotos, el logo y el ranking se guardan solo en el navegador donde se cargaron. Prepara el juego en la misma computadora que se usará en la feria.
- Usa fotos ligeras: el navegador tiene espacio limitado y la app avisa si se llena.

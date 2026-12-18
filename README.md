# Songlab · CAA

Sitio de autoestudio para que estudiantes universitarios practiquen inglés con canciones. Tiene 60 lecciones, 10 por nivel de A1 a C2, y funciona en celular y en computadora. Todo está en un solo `index.html`: no hay que instalar ni compilar nada.

## Publicar en GitHub Pages

1. Crea un repositorio público en GitHub (por ejemplo, `songlab-caa`).
2. Sube `index.html` y este `README.md` a la raíz del repositorio (**Add file → Upload files → Commit changes**).
3. Entra en **Settings → Pages**. En *Build and deployment* elige **Deploy from a branch**, rama **main**, carpeta **/(root)**, y pulsa **Save**.
4. En uno o dos minutos el sitio estará en `https://TU-USUARIO.github.io/songlab-caa/`.

Para actualizarlo, vuelve a subir el `index.html`. El progreso de los alumnos no se pierde, porque se guarda en el navegador de cada uno.

## Cómo funciona

- **Catálogo:** filtros por nivel (A1–C2), buscador por canción o artista y filtro por progreso.
- **Cada lección dura unos 45 minutos:** Warm-up (5) → Vocabulary Match (4) → Lyric Bingo (4, primera escucha) → Listen & Answer (5, segunda escucha) → Complete the Lyrics + Catch the Word (10) → Build New Sentences (6) → Say It! (4) → Memory Game (3) → Wrap-up: Final Check (4) + Exit Ticket (2). Hay un temporizador opcional. El progreso cuenta 10 partes.
- **Listen & Answer:** cinco preguntas de opción múltiple por canción (300 en total) sobre el sentido general, no sobre la letra exacta. En A son de quién, qué y dónde; en B piden el porqué y un detalle; en C tratan de tono, registro y la diferencia entre lo que la canción dice y lo que podría significar. Están en `const QUIZ`.
- **Say It! (con reconocimiento de voz):** el alumno pulsa «🗣️ Say it» y dice tres palabras de la canción y dos oraciones de la lección. El navegador convierte la voz en texto y el sitio la compara con la frase: las palabras entendidas salen en verde y las que faltan, subrayadas en rojo. Una palabra o frase corta debe reconocerse completa; en una oración basta con el 80 % de las palabras. Da 5 puntos al primer intento y 3 después. Después de 3 intentos fallidos, o si el micrófono está bloqueado, aparece «Skip: I practised it (no points)» para que nadie se quede atorado. El alumno también puede grabarse con «🎙️ Record» y escucharse.
  - Funciona en **Chrome** (computadora y Android) y **Safari** (iPhone y Mac; en iPhone hay que tener activados Siri y Dictado). No funciona en Firefox: ahí el alumno se graba y marca «I practised it».
  - **Privacidad:** para reconocer la voz, el navegador envía el audio al servicio de voz de Google (Chrome) o de Apple (Safari). Songlab no guarda ni envía el audio. El aviso aparece en la lección y en *How it works*. Necesita internet.
  - Reconoce si la frase se entiende, no si la pronunciación es perfecta. Puede fallar con ruido o con palabras sueltas muy cortas.
- **Memory Game:** 12 cartas con las 6 palabras y sus significados. Con menos movimientos gana más puntos (20, 15 o 10).
- **Final Check (autocalificable):** seis preguntas al final de cada lección: tres sobre el significado de palabras del vocabulario y tres para elegir la palabra que se oye en una línea descrita. El sitio califica, muestra las respuestas correctas, da estrellas y guarda la mejor calificación. El alumno puede repetirlo.
- **Todo se califica en la plataforma.** No hay entregas en Classroom. Los resultados se guardan solo en el navegador del alumno, así que tú no los ves desde tu cuenta. Si necesitas registrarlos, pide una captura de la pantalla de progreso o de la calificación.
- **Exit Ticket:** autoevaluación del «I can…» (😊/😐/😟) más una oración sobre lo que costó. Se guarda en el navegador.
- **Lyric Bingo:** cartón de 3×3 con palabras de la canción y una estrella libre en el centro. El alumno las toca cuando las oye; tres en línea es BINGO. Es autorreportado: el sitio no puede comprobar que de verdad las oyó.
- **Catch the Word:** con el video sonando en la página, el alumno pulsa «🎯 I heard it!» cuando oye la línea. El sitio guarda ese segundo y le pone un botón «Replay that moment». Una barra fija abajo permite pausar y retroceder 5 segundos. Si el alumno abre el video en YouTube, esta función no está disponible, porque necesita el reproductor incrustado.
- **Puntos e insignias:** puntos por actividad (más si acierta a la primera), bonos por rachas, confeti y 17 insignias, entre ellas una por cada nivel completado. Se consultan en *How it works*. Se guardan en el navegador igual que el progreso.
- **Progreso:** las respuestas, las oraciones, las calificaciones y el Exit Ticket se guardan en `localStorage` del mismo navegador y no se envían a ningún lado. En modo privado el sitio funciona, pero no guarda nada.

## Letras y grabaciones

- Cada lección incrusta una grabación oficial (canal del artista, VEVO, sello discográfico o canal «Topic» oficial de YouTube) y da un enlace directo a YouTube, una búsqueda en Spotify y los créditos. El 17 de diciembre de 2026 se comprobaron los 60 videos: todos existen, vienen de un canal oficial y permiten la incrustación.
- **El sitio no reproduce letras.** Cada ítem de «Complete the Lyrics» describe la línea con nuestras propias palabras, y el alumno escribe la palabra exacta que oye en la grabación. La respuesta siempre es una sola palabra.
- Tres respuestas no pudieron confirmarse contra la grabación y aparecen marcadas como «Not fully verified»: *Beautiful Things* (Decembers), *This Is America* (police) y *21st Century Schizoid Man* (poets).
- Si quieres mostrar un fragmento breve de la letra, añádelo como quinto elemento del ítem en `g:`, por ejemplo `["Chorus","pista","respuesta",false,"fragmento breve con ___"]`. Aparece encima de la pista.
- Las canciones con lenguaje explícito o imágenes violentas llevan un aviso de contenido.

## Editar el contenido

Las 60 lecciones están en el arreglo `LESSONS`, dentro de `index.html`. Campos de cada lección:

- `w`: warm-up.
- `v`: 6 palabras (palabra, significado, emoji).
- `g`: 3 ítems de escucha (sección, pista, respuesta). Separa con `|` las respuestas alternativas aceptadas.
- `x`: palabras extra para el banco.
- `b`: 3 oraciones. Usa `~` para unir palabras en una sola tarjeta.

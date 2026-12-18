# Songlab · CAA

Sitio de autoestudio para que estudiantes universitarios practiquen inglés con canciones. Tiene 60 lecciones, 10 por nivel de A1 a C2, y funciona en celular y en computadora. Todo está en un solo `index.html`: no hay que instalar ni compilar nada.

## Publicar en GitHub Pages

1. Crea un repositorio público en GitHub (por ejemplo, `songlab-caa`).
2. Sube `index.html` y este `README.md` a la raíz del repositorio (**Add file → Upload files → Commit changes**).
3. Entra en **Settings → Pages**. En *Build and deployment* elige **Deploy from a branch**, rama **main**, carpeta **/(root)**, y pulsa **Save**.
4. En uno o dos minutos el sitio estará en `https://TU-USUARIO.github.io/songlab-caa/`.

Para actualizarlo, vuelve a subir el `index.html`. El progreso de los alumnos no se pierde, porque se guarda en el navegador de cada uno.

## Antes de compartirlo

- **Enlace de Classroom:** abre `index.html`, busca `CLASSROOM_URL` y cambia `https://classroom.google.com/` por el enlace de tu clase (por ejemplo, `https://classroom.google.com/c/XXXXXXXX`).
- En Google Classroom, crea **una tarea por lección** (o por nivel). El alumno solo adjunta la evidencia final: una nota de voz, un texto o una foto.

## Cómo funciona

- **Catálogo:** filtros por nivel (A1–C2), buscador por canción o artista y filtro por progreso.
- **Cada lección dura unos 40 minutos:** Warm-up (5) → Vocabulary Match (4) → Lyric Bingo (5, primera escucha) → Complete the Lyrics + Catch the Word (14) → Build New Sentences (9) → Evidence for Google Classroom (3). Hay un temporizador opcional.
- **Lyric Bingo:** cartón de 3×3 con palabras de la canción y una estrella libre en el centro. El alumno las toca cuando las oye; tres en línea es BINGO. Es autorreportado: el sitio no puede comprobar que de verdad las oyó.
- **Catch the Word:** con el video sonando en la página, el alumno pulsa «🎯 I heard it!» cuando oye la línea. El sitio guarda ese segundo y le pone un botón «Replay that moment». Una barra fija abajo permite pausar y retroceder 5 segundos. Si el alumno abre el video en YouTube, esta función no está disponible, porque necesita el reproductor incrustado.
- **Puntos e insignias:** puntos por actividad (más si acierta a la primera), bonos por rachas, confeti y 14 insignias, entre ellas una por cada nivel completado. Se consultan en *How it works*. Se guardan en el navegador igual que el progreso.
- **Progreso:** las respuestas, las oraciones, los borradores y las casillas se guardan en `localStorage` del mismo navegador y no se envían a ningún lado. En modo privado el sitio funciona, pero no guarda nada.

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
- `e`: evidencia (tipo `voice`, `text` o `photo`, consigna y 2 criterios). El tercer criterio, de claridad o legibilidad, se añade solo.

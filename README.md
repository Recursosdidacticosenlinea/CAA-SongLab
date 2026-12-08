# Songlab

Página para practicar inglés con 60 canciones de A1 a C2. Cada lección dura aproximadamente 40 minutos e incluye objetivos vinculados al MCER, cuatro rondas en la actividad principal, seis expresiones y un reto de reescucha con huecos en líneas completas y tres ejercicios para construir oraciones, una explicación de gramática con ejemplos de la letra y un ejemplo para el cierre, reproductor, créditos y una evidencia breve con lista de cotejo para Google Classroom.

## Publicar en GitHub Pages

1. Crea un repositorio público en GitHub, por ejemplo `songlab`.
2. Descomprime el paquete. En el repositorio, elige **Add file → Upload files** y sube `index.html` y `README.md` directamente a la raíz. Guarda los cambios con **Commit changes**.
3. En **Settings → Pages**, selecciona **Deploy from a branch**. Elige la rama `main` y la carpeta `/(root)`, y pulsa **Save**. Si tu rama tiene otro nombre, elige la rama donde subiste los archivos.
4. Cuando termine el despliegue, abre el enlace que muestra GitHub Pages. Para un repositorio llamado `songlab`, la URL habitual tiene el formato `https://TU-USUARIO.github.io/songlab/`.

## Editar y probar

Todo el sitio está en `index.html`, incluido el catálogo, el diseño y el código de las actividades. No requiere instalar dependencias ni configurar un servidor para GitHub Pages. Para probar con un servidor local, ejecuta `python -m http.server 8000` desde la carpeta del archivo y visita `http://localhost:8000/`.

El progreso se guarda en el navegador para cada sitio. El progreso de la vista previa de Codex no se transfiere a la dirección de GitHub Pages. Los reproductores requieren conexión a sus plataformas y cada ficha ofrece un enlace directo. El botón de Classroom abre la página general para que el alumno elija la tarea y entregue su evidencia.

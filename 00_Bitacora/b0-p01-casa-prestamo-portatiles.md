# b0-p01 · Casa · Préstamo de portátiles con Git y GitHub

- **Alumno:** Youcef Bourek Kaid Omar
- **Bloque:** B0 — Prerrequisitos
- **Fase / ejercicio:** Fase 0.8 · Práctica 01 · Casa (préstamo de portátiles)
- **Fecha de inicio:** 19/10/2026
- **Fecha de entrega:** 19/10/2026 (primera entrega) · 11/12/2026 (corrección y cierre de la bitácora)

---

## 🎯 Qué se pedía

Crear desde cero, en casa, la bóveda `Boveda_HTML_Casa` con una web interna de préstamo de portátiles dentro de `01_Proyecto`, con su propio repositorio Git conectado por SSH a un repositorio vacío de GitHub (`sor-web-prestamo-portatiles-casa`). Había que guardar y subir tres versiones de la web (página inicial; equipo 01 reservado para mantenimiento; normas, contacto e imagen), dejar dos clips de vídeo locales ignorados con `.gitignore`, visitar el primer commit y volver a `main` sin perder el historial. Todo grabado y explicado en voz alta en un vídeo No listado con marcas de tiempo, y cerrar con un cuarto commit que completa esta bitácora con los enlaces.

## ⌨️ Comandos y pasos importantes

- `git --version` — muestra la versión de Git instalada; no instala nada.
- `git config --global user.name` / `git config --global user.email` — muestran el nombre y el correo con los que se firman mis commits.
- `ls -l ~/.ssh/id_ed25519 ~/.ssh/id_ed25519.pub` — comprueba que existen la clave privada y la pública sin enseñar su contenido.
- `ssh -T git@github.com` — prueba la autenticación SSH. GitHub responde `Hi litarvoid! You've successfully authenticated, but GitHub does not provide shell access.` y sale con código 1, que es normal porque no da shell.
- `pwd` — muestra la carpeta actual; antes de `git init` debe terminar en `Boveda_HTML_Casa/01_Proyecto`.
- `git init` — crea el repositorio (la carpeta oculta `.git`) en `01_Proyecto`.
- `git branch -M main` — pone el nombre `main` a la rama.
- `git remote add origin git@github.com:litarvoid/sor-web-prestamo-portatiles-casa.git` — guarda con el nombre `origin` la dirección SSH del repositorio de GitHub de este proyecto. Solo se hace una vez.
- `git remote -v` — comprueba que `origin` termina en `sor-web-prestamo-portatiles-casa.git`.
- `git status` — dice qué está sin seguimiento, modificado o preparado, y si la rama va por delante de `origin/main`.
- `git status --short --untracked-files=all` — lo mismo en formato corto (`??` nuevo, ` M` modificado sin preparar, `A ` nuevo preparado, `M ` modificado preparado) y con cada archivo nuevo por su ruta.
- `git diff -- web/index.html` — compara la portada del disco con el índice: `-` la línea anterior, `+` la nueva.
- `git add web/normas.html` (un archivo) / `git add .` (todo lo no ignorado) — prepara contenido para el siguiente commit.
- `git diff --cached --stat` — resume lo que ya está preparado (archivos y líneas) antes del commit.
- `git commit -m "mensaje"` — guarda en local una versión con lo preparado.
- `git push -u origin main` — primera subida a GitHub; `-u` deja configurado el seguimiento para que después baste con `git push`.
- `git check-ignore -v web/videos/revision-01.mp4 web/videos/revision-02.mp4` — dice qué fichero, línea y patrón de `.gitignore` ignora cada clip.
- `git log --oneline` — historial con el código corto y el mensaje de cada commit.
- `git switch --detach CODIGO` — coloca los archivos como estaban en ese commit, sin estar en ninguna rama, solo para consultar.
- `git switch main` — vuelve a la rama `main` y a la última versión.
- `git mv viejo nuevo` — renombra un archivo versionado; lo usé para corregir las extensiones (`gitignore.md` → `.gitignore`, `index.html.md` → `index.html`...).
- `git rm ruta` — retira un archivo del repositorio; lo usé para quitar las notas de Obsidian que sobraban.

## 🛠️ Qué he hecho

1. **Comprobaciones (H0):** versión de Git, mi identidad y la conexión SSH con mi cuenta `litarvoid`.
2. **Bóveda (H1-H2):** creé en Obsidian `Boveda_HTML_Casa` con `00_Grabaciones`, `01_Proyecto`, `01_Proyecto/00_Bitacora` y `01_Proyecto/web`. Mi error principal fue crear los ficheros desde Obsidian: Obsidian guarda todo como nota Markdown y añadió `.md` a cada nombre (`gitignore.md`, `index.html.md`, `b0-p01-casa-prestamo-portatiles.md.md`). Además creé ya notas vacías para normas, contacto, imagen y vídeos, que no tocaban hasta la tercera versión.
3. **Git y GitHub (H3-H4):** `git init` en `01_Proyecto`, rama `main`, repositorio vacío `sor-web-prestamo-portatiles-casa` en GitHub y `origin` por SSH.
4. **Tres versiones (H5-H7), el 19/10/2026:**
   - `d0b3a80` «Crear pagina inicial de prestamos» y `git push -u origin main`.
   - `aa8c834` «Reservar equipo 01 para mantenimiento»: por error solo cambió `gitignore.md`; la portada siguió en «disponible».
   - `0c8a6fb` «Anadir normas contacto e imagen de prestamos»: entraron como `.html.md` y la imagen como una nota con `![[portatil.png]]`.
5. **Vídeo:** grabé el proceso y lo subí a YouTube con la playlist de Casa.
6. **Corrección (11/12/2026), después de leer los comentarios del profesor:**
   - Cloné el repositorio en `Boveda_HTML_Casa/01_Proyecto` con el remoto SSH y vi con `git ls-files` que todos los archivos tenían `.md` al final.
   - Con `git mv` dejé `.gitignore`, `web/index.html`, `web/normas.html`, `web/contacto.html` y la bitácora con su nombre correcto. Reescribí `.gitignore` sin espacios sobrantes.
   - En la portada puse «Equipo 01: reservado para mantenimiento.» y moví la imagen y los dos enlaces de `<head>` a `<body>`.
   - Guardé una imagen PNG real en `web/imagenes/portatil.png` y quité con `git rm` las notas `imagenes_portatil.png.md` y `videos_.md`.
   - Lo comprobé en el navegador: la imagen carga, los dos enlaces abren su página y «Volver a la portada» funciona en las dos.
   - `git check-ignore -v` confirma que los `.mp4` quedan ignorados por la línea 1 de `.gitignore`.
   - Lo guardé en un commit nuevo, `89c7f9b` «Corregir gitignore paginas html estado reservado e imagen». No reescribí el historial: los tres commits originales ya estaban publicados y corregidos, y la guía dice que no se borra ni se reescribe el historial.
   - Repetí la consulta de la primera versión con el código correcto (`git switch --detach d0b3a80`) y volví con `git switch main`.
   - Completé esta bitácora y la subí con el commit de cierre «Completar bitacora y enlace del video de casa».

## 🚩 Qué me ha fallado y cómo lo he resuelto

1. **Obsidian añadió `.md` a todos los ficheros.** Git no da ningún error: simplemente `gitignore.md` no es `.gitignore`, así que no aplicaba ninguna regla, y los enlaces `normas.html` y `contacto.html` apuntaban a archivos que no existían (eran `normas.html.md` y `contacto.html.md`). Lo vi con `git ls-files`:
   ```
   00_Bitacora/b0-p01-casa-prestamo-portatiles.md.md
   gitignore.md
   web/contacto.html.md
   web/imagenes_portatil.png.md
   web/index.html.md
   web/normas.html.md
   web/videos_.md
   ```
   **Solución:** renombrarlos con `git mv` (por ejemplo `git mv web/index.html.md web/index.html`). A partir de ahora creo los HTML y el `.gitignore` con un editor de texto y miro la extensión en el explorador con «Extensiones de nombre de archivo» activado.
2. **La imagen y la carpeta de vídeos eran notas de Obsidian.** En vez de la carpeta `web/imagenes/` con `portatil.png` se creó `web/imagenes_portatil.png.md` con `![[portatil.png]]`, y `web/videos_.md` con enlaces a los clips. La imagen real no llegó a subirse. **Solución:** carpeta `web/imagenes/` con un `portatil.png` real y `git rm` de las dos notas. Los clips se quedan solo en local e ignorados.
3. **El commit «Reservar equipo 01 para mantenimiento» no cambiaba la portada.** Edité el archivo equivocado. `git show aa8c834` solo muestra esto en `gitignore.md`:
   ```
   -Thumbs.db
   + Thumbs.db
   ```
   Un espacio delante de `Thumbs.db`, que además rompía esa regla. La portada seguía en «disponible». Me faltó leer `git diff -- web/index.html` antes del `git add`: habría salido vacío. **Solución:** la frase «Equipo 01: reservado para mantenimiento.» está en el commit de corrección `89c7f9b`.
4. **La imagen y los enlaces estaban dentro de `<head>`.** Los pegué antes de `</head>` en lugar de antes de `</body>`. **Solución:** movidos dentro de `<body>`, debajo del estado del equipo.
5. **Archivos adelantados en el primer commit.** El primer commit ya incluía notas vacías de normas, contacto, imagen y vídeos, que debían aparecer en la tercera versión. No lo he cambiado reescribiendo el historial porque ya estaba publicado; queda documentado aquí.
6. **Bitácora vacía y sin cuarto commit.** Se quedó vacía y con doble extensión `.md.md`. **Solución:** renombrada, completada en este archivo y subida con el commit de cierre.
7. **En el vídeo visité el commit equivocado.** Para volver a la primera versión usé el código del segundo commit. **Solución:** lo he repetido con el código del primero, `d0b3a80` (ver pregunta 7).
8. **El vídeo no cumplía lo pedido:** no lo expliqué en voz alta; algunos pasos (`git init` y `git status`, el cambio a «reservado», las páginas, la imagen y los vídeos ignorados) solo los enseñé en el PDF sin ejecutarlos; y lo subí como Público en vez de No listado. **Solución:** la visibilidad se cambia a No listado en YouTube Studio. Lección: enseñar la orden en el PDF no es ejecutarla.
9. **Los clips no se renombraron:** se llamaban `2026-10-04 22-10-15.mp4` y `2026-10-19 22-00-00.mp4` en vez de `revision-01.mp4` y `revision-02.mp4`.

## 🤔 Respuestas a las preguntas

1. **¿Por qué `git init` se hizo en `01_Proyecto` y no en la raíz de la bóveda?**
   Porque el repositorio solo debe contener el proyecto: la web, su `.gitignore` y la bitácora. En la raíz de la bóveda están `.obsidian/`, la configuración de Obsidian, que cambia sola cada vez que abro la bóveda, y `00_Grabaciones/`, con el vídeo de entrega, que pesa mucho y no se versiona. Con `git init` en la raíz, Git vería todo eso como cambios y podría acabar en GitHub. Con `git init` en `01_Proyecto`, lo que queda fuera de esa carpeta ni siquiera existe para Git. Por eso miro antes con `pwd` que la ruta termina en `Boveda_HTML_Casa/01_Proyecto`.

2. **¿Qué mostró `git status` antes de `add`, después de `add` y después de `commit`?**
   - **Antes de `add`:** en el primer commit, `No commits yet` y los archivos en *Untracked files* (en rojo); Git agrupa los nuevos por carpeta (`00_Bitacora/`, `web/`). En las versiones siguientes, la portada sale en *Changes not staged for commit* como `modified` (` M` en formato corto) y los archivos nuevos con `??`.
   - **Después de `add`:** pasan a *Changes to be committed* (en verde): `new file` (`A `) o `modified` (`M `). En la corrección salían como renombrados preparados, por ejemplo `R  web/normas.html.md -> web/normas.html`.
   - **Después de `commit`:** `nothing to commit, working tree clean`. Antes del push también decía `Your branch is ahead of 'origin/main' by 1 commit.`: limpio no significa subido. Después del push vuelve a `Your branch is up to date with 'origin/main'`.

3. **¿Por qué creaste un repositorio de GitHub propio y lo conectaste con `git remote add origin`?**
   Porque este es un proyecto independiente del del centro, con su propia bóveda, su historial y su entrega. Si usara el repositorio del cole mezclaría dos historiales y dos entregas. El repositorio de GitHub tenía que estar vacío (sin README, `.gitignore` ni licencia) para que el primer push no chocara con commits que no tengo en local. `git remote add origin` guarda con el nombre `origin` la dirección SSH `git@github.com:litarvoid/sor-web-prestamo-portatiles-casa.git`; así `git push` sabe adónde enviar los commits y se autentica con mi clave SSH, sin contraseña. Se hace una vez por proyecto y se comprueba con `git remote -v`.

4. **¿Por qué las páginas nuevas aparecen en `git status` pero no en `git diff -- web/index.html`?**
   Porque `git diff -- web/index.html` solo compara ese archivo, lo que hay en el disco frente al índice (el `--` separa el comando de la ruta). Además `git diff` solo compara archivos que Git ya sigue: `normas.html`, `contacto.html` y `portatil.png` son nuevos y no tienen versión anterior con la que compararse. `git status` revisa todo el proyecto y por eso lista los archivos nuevos con `??`. En el diff de la portada solo se ven las líneas añadidas con `+`: la imagen y los dos enlaces.

5. **¿Cómo has comprobado que los vídeos existen pero no se van a subir?**
   Con `git check-ignore -v web/videos/revision-01.mp4 web/videos/revision-02.mp4`, que da para cada ruta el fichero de reglas, la línea y el patrón:
   ```
   .gitignore:1:*.mp4	web/videos/revision-01.mp4
   .gitignore:1:*.mp4	web/videos/revision-02.mp4
   ```
   Eso demuestra que los ignora la regla `*.mp4` de la línea 1. Que existen lo compruebo en el explorador de archivos, porque ignorar no borra nada, y `git status --short --untracked-files=all` no los lista. En GitHub no aparece la carpeta `videos/` porque Git versiona archivos, no carpetas, y dentro solo hay archivos ignorados. En mi primera entrega esto no funcionaba, porque el archivo se llamaba `gitignore.md` y Git no lo lee.

6. **¿Qué muestra `git diff --cached --stat` después de preparar los cuatro archivos?**
   Un resumen de lo que hay en el índice: una línea por archivo con las líneas añadidas (`+`) y quitadas (`-`), y un total. Tendría que mostrar cuatro archivos: `web/normas.html` y `web/contacto.html` nuevos (9 líneas cada uno), `web/index.html` con 3 líneas añadidas (imagen y dos enlaces) y `web/imagenes/portatil.png` como `Bin`, porque es binario y se cuenta en bytes. Ningún vídeo. En mi tercer commit (`git show --stat 0c8a6fb`) entró esto:
   ```
   web/contacto.html.md         | 9 +++++++++
   web/imagenes_portatil.png.md | 1 +
   web/index.html.md            | 6 +++++-
   web/normas.html.md           | 9 +++++++++
   web/videos_.md               | 3 +++
   5 files changed, 27 insertions(+), 1 deletion(-)
   ```
   Cinco notas `.md` y ningún PNG: ahí se veía el error. En el commit de corrección ya aparece `web/imagenes/portatil.png | Bin 0 -> 28703 bytes`.

7. **¿Qué cambia al visitar el primer commit y qué recuperas al volver a `main`?**
   Con `git switch --detach d0b3a80` Git deja los archivos seguidos como estaban en ese commit y `git status` dice `HEAD detached at d0b3a80`. La portada vuelve a «Equipo 01: disponible.», sin imagen ni enlaces, y desaparecen del disco las páginas nuevas y la imagen (en mi primer commit solo estaban las notas `.md`). Los clips ignorados no cambian porque no forman parte del historial. Ahí no se edita ni se hace commit. Con `git switch main` vuelven todos los archivos de la última versión (estado de mantenimiento, imagen y enlaces) y `git log --oneline` sigue mostrando todos los commits: no se pierde nada.

8. **¿Por qué esta web necesita historial? ¿Qué aportaría GitHub si otro técnico trabajase contigo?**
   Porque la empresa necesita saber qué se publicó en cada momento (disponible → mantenimiento → normas y contacto), quién hizo cada cambio y por qué (autor y mensaje de cada commit), y poder volver a una versión que funcionaba si algo sale mal. Mi caso lo demuestra: gracias al historial he visto exactamente en qué commit me equivoqué (`aa8c834` cambió `gitignore.md` en vez de la portada) y lo he corregido con un commit nuevo sin perder nada. GitHub aporta una copia remota (si se estropea mi equipo, el proyecto sigue ahí) y un sitio común: el otro técnico puede clonarlo, traer mis cambios con `git pull`, subir los suyos, ver el historial y las diferencias de cada commit en el navegador y, más adelante, trabajar con ramas y pull requests para revisar cambios antes de juntarlos. Tener un remoto no evita los conflictos por sí solo.

9. **Si mañana corriges una errata en `normas.html`, ¿qué pasos repites y cuáles no?**
   **Repito** el ciclo de cada cambio: editar `web/normas.html` con el editor de texto y mirarlo en el navegador; `git status` (modificado); `git diff -- web/normas.html` para revisar el cambio; `git add web/normas.html`; `git status` (preparado); `git commit -m "Corregir errata en normas"`; `git push`; y comprobarlo en GitHub.
   **No repito** lo que se hace una vez por proyecto: crear la bóveda y las carpetas, `git init`, `git branch -M main`, crear el repositorio en GitHub, `git remote add origin`, el `push -u` (el seguimiento ya está configurado) ni el `.gitignore`. Tampoco genero claves SSH nuevas.

## 🔗 Enlaces

- **Vídeo de esta práctica:** https://youtu.be/ajr7Rrx_nnM
- **Playlist «B0.P01 · Casa · Préstamo de portátiles con Git y GitHub»:** https://www.youtube.com/playlist?list=PLPUTy3ZlgoxY
- **Repositorio:** https://github.com/litarvoid/sor-web-prestamo-portatiles-casa

## 💭 Dudas / a repasar

- ¿Se puede crear un `.html` o un `.gitignore` desde Obsidian sin que añada `.md`, o hay que usar siempre un editor de texto?
- Cuándo conviene corregir con un commit nuevo, como he hecho, y cuándo se usaría `git revert`, o `git commit --amend` si el commit todavía no se ha subido.
- Si un archivo ya estaba versionado antes de crear el `.gitignore`, ¿cómo se deja de seguir sin borrarlo del disco? Creo que con `git rm --cached`, pero tengo que probarlo.
- Diferencia entre `git switch --detach CODIGO` y `git checkout CODIGO`.

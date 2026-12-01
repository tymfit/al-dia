# Al día

App para iPhone con la fuerza en casa, el menú de dos semanas, las recetas, la lista de la compra y los pasos. Funciona sin conexión y todo se guarda en el propio iPhone.

## 1. Publicarla gratis con GitHub Pages

1. En github.com, **New repository**. Nombre, por ejemplo, `al-dia`. Márcalo como **Public** (GitHub Pages gratis solo funciona con repositorios públicos; en el código no hay ningún dato personal, los datos se quedan en el iPhone).
2. Pulsa **uploading an existing file** y arrastra todo lo que hay dentro de esta carpeta: `index.html`, `manifest.webmanifest`, `sw.js` y las carpetas `fonts` e `icons`. **Commit changes**.
3. Ve a **Settings → Pages**. En «Build and deployment», elige **Deploy from a branch**, rama **main**, carpeta **/ (root)**, y **Save**.
4. En 1–2 minutos aparece arriba la dirección, del tipo `https://tu-usuario.github.io/al-dia/`.

## 2. Instalarla en el iPhone

1. Abre esa dirección en **Safari** (tiene que ser Safari).
2. Pulsa el botón **Compartir** (el cuadrado con la flecha) → **Añadir a pantalla de inicio** → **Añadir**.
3. Ábrela siempre desde el icono amarillo de la pantalla de inicio, no desde Safari: son almacenes distintos y lo apuntado en uno no aparece en el otro.
4. Dentro, en **Progreso → Ajustes**, revisa la fecha de inicio del plan y la semana del menú.

## 3. Aviso de las 19:30 (con Atajos)

Una app web no puede programar avisos en el iPhone, así que se hace con la app **Atajos**:

1. Atajos → pestaña **Automatización** → **Nueva automatización** → **Hora del día**.
2. 19:30, **Diariamente**, y marca **Ejecutar inmediatamente**.
3. Acción: **Mostrar notificación**, con el texto: «Abre Al día: mira qué cenas, qué dejas cocinado para mañana y qué sacas del congelador».
4. Guarda. Si quieres, crea otras dos igual para la hora de comer y la de cenar, como dice el plan.

## Actualizarla

Si cambias algún archivo, súbelo al repositorio y cambia también el número de `VERSION` en `sw.js` (por ejemplo, `al-dia-2`). La próxima vez que abra la app con conexión se actualiza sola, sin perder lo apuntado.

## Lo que no puede hacer en iPhone

- Leer los pasos de Salud: se apuntan a mano (lo ideal, antes de dormir).
- Vibrar al terminar el descanso: el temporizador se ve en pantalla, pero el iPhone no deja vibrar a las apps web.

# Lambda · organizador de estudios

App web para organizar la carrera: asignaturas con su temario y progreso, tareas y PEC, exámenes con cuenta atrás y calendario, y apuntes tipo Notion. Funciona en Windows y en iPhone, y se instala como una app.

## Dos interfaces

En **Ajustes → Apariencia** puedes elegir el diseño: **Bento** (tarjetas redondeadas, barra de navegación flotante, fuente Manrope) o **Cuaderno** (estilo Notion, con barra lateral). Las dos tienen exactamente las mismas funciones y los mismos datos. En **Colores** eliges la paleta (Grafito y ocre, Azul noche, Verde inglés, Burdeos académico o Monocromo) y en **Tipografía** la fuente.

## Qué hay en esta carpeta (y para qué sirve cada archivo)

| Archivo | Para qué sirve |
|---|---|
| `index.html` | La app entera. Dentro hay tres partes: **HTML** (la estructura), **CSS** (el aspecto: colores, tamaños, modo oscuro) y **JavaScript** (la lógica: guardar, calcular días, el editor…). |
| `manifest.webmanifest` | La "ficha" de la app: nombre, icono y que se abra a pantalla completa, sin barra del navegador. Es lo que permite instalarla. |
| `sw.js` | El *service worker*: guarda una copia de la app para que abra aunque no tengas internet. |
| `icon-192.png`, `icon-512.png`, `icon-maskable-512.png` | Iconos para Windows y Android. |
| `apple-touch-icon.png` | Icono que usa el iPhone en la pantalla de inicio. |

**¿Dónde se guardan mis datos?** En el `localStorage` del navegador: un pequeño almacén que cada navegador tiene en cada dispositivo. Por eso los datos del ordenador y los del iPhone son independientes, y por eso existen los botones de Exportar e Importar.

## 1. Publicarla en GitHub Pages (una sola vez)

1. Entra en github.com con tu cuenta y pulsa **New repository**. Ponle de nombre `estudios`, márcalo como **Public** y pulsa **Create repository**.
2. En el repositorio vacío, pulsa **uploading an existing file**, arrastra **todos** los archivos de esta carpeta y pulsa **Commit changes**.
3. Ve a **Settings → Pages**. En *Source* elige **Deploy from a branch**, rama **main**, carpeta **/ (root)**, y pulsa **Save**.
4. Espera uno o dos minutos. Tu app quedará en `https://TU-USUARIO.github.io/estudios/`.

¿Por qué GitHub Pages? Porque sirve la web gratis y con **https**, que es obligatorio para que la app se pueda instalar y funcione sin conexión.

## 2. Instalarla

- **Windows:** abre la dirección en Edge o Chrome. En la barra de direcciones aparece un icono de instalar (un monitor con una flecha). Púlsalo → **Instalar**. Tendrás "Lambda" en el menú Inicio y podrás anclarla a la barra de tareas.
- **iPhone:** abre la dirección en **Safari** (tiene que ser Safari). Pulsa **Compartir** (el cuadrado con la flecha) → **Añadir a pantalla de inicio** → **Añadir**.

## 3. Pasar los datos de un dispositivo a otro

1. En el dispositivo que tiene los datos: **Ajustes → Exportar copia**. Se crea un archivo `lambda-copia-AAAA-MM-DD.json`.
   - En el iPhone se abre el menú de compartir: guárdalo en *Archivos* (iCloud Drive) o envíalo por AirDrop o correo.
2. Lleva el archivo al otro dispositivo (OneDrive, iCloud Drive, correo…).
3. En el otro dispositivo: **Ajustes → Importar copia** y elige el archivo. Los datos de ese dispositivo se **sustituyen** por los de la copia (puedes deshacerlo justo después con el botón *Deshacer*).

Alternativa sin archivos: **Copiar como texto** en uno y **Pegar texto** en el otro (por ejemplo, mandándote el texto por WhatsApp o en una nota).


## Traer tus datos de Notion

1. En Notion, abre la página principal que quieras traer y pulsa **⋯** (arriba a la derecha) → **Exportar**.
2. Formato **Markdown y CSV**, con **Incluir subpáginas** activado. Te descarga un `.zip`.
3. En Lambda: **Ajustes → Importar desde Notion** y elige ese `.zip` sin descomprimir.
4. La app te enseña qué ha encontrado y te deja decidir a dónde va cada base de datos (Tareas, Exámenes, Asignaturas o Apuntes). Se **añade** a lo que tengas; si no te gusta el resultado, pulsa **Deshacer**.

## 4. Cuando cambies algo de la app

Sube el `index.html` nuevo al repositorio (sustituyendo el anterior) y, en `sw.js`, sube el número de `lambda-v4` (a `lambda-v5`, etc.) (y así cada vez). Eso avisa al navegador de que hay una versión nueva. Tus datos no se tocan: viven en el navegador, no en los archivos.

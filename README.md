# 🐐 ITQweb · Instituto Tecnológico de Quentar

> **"El Caos es nuestro Colega™"**

Web satírica del **Instituto Tecnológico de Quentar (ITQ)**, una consultora tecnológica ficticia que ha convertido el caos corporativo en modelo de negocio. Parodia la consultoría, las metodologías ágiles, la cultura startup y la jerga de empresa, con mucho pacharán y una cabra como Lead Developer.

Está inspirada en el canal de YouTube **[ITQuentar](https://www.youtube.com/@ITQuentar/videos)**.

📦 Este repositorio es el **almacén del código**: la web no se publica en GitHub Pages. Para verla, ábrela en local (ver [Probar en local](#-probar-en-local)).

---

## 🆕 Novedades (diciembre de 2026)

- **Campus PACHAROS** (`Campus/`): nuevo campus virtual distópico de formación obligatoria. Ver [Campus PACHAROS](#-campus-pacharos).
- **ITQ Hub**: el botón de cancelar ya no se puede pulsar. Huye antes de que el puntero lo toque, salta por la zona de los botones sin tapar el texto y tampoco se activa con el teclado.
- **Blog**: nuevo artículo destacado, *Lanzamos el Campus PACHAROS*, también en portada.
- **Muro de la Vergüenza**: nuevos commits de La Cabra y la Dra. Mari Chantal sobre los lanzamientos.
- **Web principal**: el Muro de la Vergüenza recupera su título, «Modo Resaca» ya no tapa el logo, los botones del hero se alinean, el texto rojo cumple el contraste WCAG AA, `fundadora.jpg` pasa de 2,4 MB a 125 KB y `favicon.ico` deja de estar vacío.
- **Repositorio**: deja de publicarse en GitHub Pages y queda solo como almacén. Los enlaces internos usan rutas relativas y se ha retirado `sitemap.xml`.

---

## 📚 Índice

- [Novedades](#-novedades-diciembre-de-2026)
- [Qué hay en la web](#-qué-hay-en-la-web)
- [La web principal](#-la-web-principal)
- [El blog](#-el-blog)
- [Generador de Excusas](#-generador-de-excusas-corporativas)
- [ITQ Hub](#-itq-hub)
- [Goat-GPT](#-goat-gpt-enterprise)
- [Campus PACHAROS](#-campus-pacharos)
- [Estructura del repositorio](#-estructura-del-repositorio)
- [Probar en local](#-probar-en-local)
- [Cómo añadir contenido](#-cómo-añadir-contenido)
- [Convenciones del código](#-convenciones-del-código)
- [Despliegue](#-despliegue)
- [Pendientes conocidos](#-pendientes-conocidos)
- [Licencia y créditos](#-licencia-y-créditos)

---

## 🗺 Qué hay en la web

| Sección | Ruta | Qué es |
|---|---|---|
| **Web principal** | [`/`](./) | Web corporativa del ITQ: la fundadora, carreras, tecnología, soluciones, testimonios y casos de éxito (fracasos épicos) |
| **Blog** | [`/blog/`](blog/) | 9 artículos satíricos sobre metodologías, tecnología y cultura ITQ |
| **Generador de Excusas** | [`/js/excuses.html`](js/excuses.html) | Excusas corporativas por categoría, con historial |
| **ITQ Hub** | [`/Portal_v02/`](Portal_v02/) | Intranet de "aplicaciones corporativas" donde el botón de cancelar huye y la terminal no perdona una errata |
| **Goat-GPT** | [`/Goat_GPT_2/`](Goat_GPT_2/) | Parodia de chat de IA entrenada "con posos de pacharán y desprecio corporativo" |
| **Campus PACHAROS** | [`/Campus/`](Campus/) | Campus virtual de formación obligatoria: vídeos que no se pueden adelantar, test imposibles y certificados de pago que no valen para nada |

Todo es **HTML, CSS y JavaScript sin frameworks, sin dependencias y sin paso de compilación**. Basta con abrir los archivos en un servidor estático.

---

## 🏢 La web principal

`index.html` + `styles/main.css` + `js/main.js`

**Secciones:** Perspectiva · La Fundadora (CV de la Dra. Mari Chantal) · Carreras ("Buscamos Becarios Perpetuos") · Tecnología (Framework P.A.C.H.A.R.A.N., Endrin-OS, Cloud Caprino, Goat-GPT) · Soluciones · Testimonios · Casos de Éxito · Blog · Ecosistema (Goat-GPT, ITQ Hub y Campus PACHAROS) · Muro de la Vergüenza · Contacto.

**Interactividad (`js/main.js`):**

- **Barra de estado del sistema**: servidores caprinos, latencia, nivel de pacharán, cabras en línea y estado. Cambia cada 5 segundos.
- **Modo Resaca**: emborrona la web. Se recuerda entre visitas. No disponible en móvil.
- **Logros**: 🏆 *Cabra Novata*, *Resistente al Pacharán* (5 minutos en la web), *Héroe del Caos* (5 clics en botones), *Experto en Excusas* y *Superviviente de la Resaca*.
- **Botón "NO HACER CLICK"**, que se mueve de vez en cuando, y efecto *glitch* aleatorio en algunos títulos.
- **Balidos**: al abrir el menú móvil, en el botón de contacto y, de vez en cuando, por sorpresa.
- **Muro de la Vergüenza**: commits ficticios del "repositorio" del ITQ.
- Una docena de alertas humorísticas en botones que, por supuesto, no hacen nada útil (y más en el blog).

---

## 📝 El blog

`blog/` + `styles/blog.css`

| Categoría | Artículo |
|---|---|
| 🐐 Metodologías | [Agile vs. P.A.C.H.A.R.A.N.: por qué tu equipo necesita menos reuniones y más pacharán](blog/agile-vs-pacharan.html) |
| 🐐 Metodologías | [Cómo implementar Scrum en una granja de cabras](blog/scrum-cabras.html) |
| 💻 Tecnología | [Cómo implementar Blockchain en tu empresa (sin que nadie note la diferencia)](blog/blockchain.html) |
| 💻 Tecnología | [Lanzamos Endrin-OS 2.0: ahora con 30% más latencia y 100% más resaca](blog/endrin-os-2.html) |
| 💻 Tecnología | [El Framework P.A.C.H.A.R.A.N. ahora es compatible con Excel](blog/pacharan-framework.html) |
| 🍷 Cultura ITQ | [El arte de la procrastinación productiva](blog/procrastinacion-productiva.html) |
| 🚨 Noticias Urgentes | [Lanzamos el Campus PACHAROS: la formación obligatoria, ahora más obligatoria](blog/campus-pacharos.html) |
| 🚨 Noticias Urgentes | [ALERTA: se ha filtrado el código de P.A.C.H.A.R.A.N. en GitHub](blog/alerta-codigo-filtrado.html) |
| 📜 Normativa | [Instrucción Técnica ITQ-404: código con interacción mínima del usuario final](blog/itq-404.html) |

---

## 🎭 Generador de Excusas Corporativas

`js/excuses.html` (página independiente que usa `styles/main.css`)

Genera excusas técnicas, de reuniones o personales (o de cualquier tipo), guarda las 10 últimas en un historial y permite copiarlas al portapapeles o compartirlas en Twitter/X. A la tercera excusa se desbloquea el logro *Experto en Excusas*.

---

## 🏭 ITQ Hub

`Portal_v02/index.html` (un solo archivo con su propio CSS y JS)

El "Des-Workspace Enterprise" del ITQ: un portal de aplicaciones corporativas en el que **todas funcionan perfectamente... salvo cuando intentas decir que no**. El botón de cancelar es imposible de pulsar: se aparta en cuanto el puntero se acerca a menos de 40 px, salta a una posición al azar dentro de la zona de los botones (sin tapar nunca el texto, lejos del puntero y nunca detrás del botón de «Sí»), si lo pulsan por sorpresa salta sin animación para que el clic no se complete, y con el teclado Enter y Espacio solo lo hacen huir.

| Aplicación | Parodia de | Qué pasa |
|---|---|---|
| 📊 SAP-enco Enterprise | SAP | Te propone donar el superávit al Fondo de Pacharán |
| 🗂️ Jira-Lag™ | Jira | Guardia de fin de semana porque la CTO muerde un cable |
| 🔥 HerdMatch Corporate | Tinder | Match con La Cabra (CTO). Esta ventana no se puede cerrar |
| 📝 Word-Parda Cloud | Word | Sustituye tu informe por "BAAAA" |
| 📈 Ex-Celos™ Matrix | Excel | Una `=SUMA()` que se descuenta de las nóminas |
| 📉 Power-Pointless Pro | PowerPoint | Inserta una foto de la CTO masticando cables |
| 📟 Endrin-OS Terminal | Terminal Linux | Ver abajo |

**Terminal de Endrin-OS.** Escribe `help` para ver los comandos: `ls`, `resaca-check`, `becario-status`, `agile-ban`, `pacharan-order`, `parda-get install`, `kill` y `clear`. Hay algún comando oculto más. Tiene historial con ↑ y ↓. ⚠️ **Cualquier comando desconocido provoca un KERNEL PANIC** que purga el portal entero. Se recupera recargando la página.

---

## 🤖 Goat-GPT Enterprise

`Goat_GPT_2/index.html` (un solo archivo con su propio CSS y JS)

Una imitación de la interfaz de ChatGPT en la que la IA del ITQ **te escucha atentamente para ignorarte mejor**. Tiene unas 180 respuestas en 28 categorías, escritas letra a letra.

- **Responde según el tema**: saludos, quién es, despedidas, quejas, RRHH (aumento, vacaciones…), redactar emails, otras IA, amor, comida, el tiempo, preguntas técnicas (a veces con un bloque de código) y temas del ITQ. Nunca repite una respuesta hasta agotar su categoría.
- **Usa tus palabras**: "¿Python? En el ITQ solo aceptamos COBOL y balidos"; resuelve tus cuentas (mal) y aplica el Multiplicador Caprino (×365) a tus plazos; recoge el tema del que hablas ("la reunión del lunes").
- **Reacciona a la forma del mensaje**: mayúsculas, mensajes de una palabra o un emoji, textos larguísimos y preguntas repetidas.
- **Parodia los tics de las IA**: peloteo ("¡Excelente pregunta!"), listas de pasos inútiles, negativas "por seguridad", descargos y estudios inventados.
- **La conversación evoluciona**: empieza "suave", se vuelve más hostil con cada mensaje y en el mensaje 12 **la CTO toma el control**. Recuerda temas anteriores ("¿Esto tiene que ver con lo de tu aumento?"), comenta la hora (madrugada, viernes por la tarde, lunes por la mañana…) y, de vez en cuando, tiene un **momento de lucidez** del que enseguida se arrepiente.
- **Gaslighting con tus propias palabras**: de vez en cuando cita mal lo que escribiste antes.
- **Selector de modelo**: *Goat-GPT 4.0*, *4.0-resaca* (lento y con erratas) y *cabrito-mini* (solo dice BAAA).
- **Botones bajo cada respuesta**: 📋 copiar (copia "BAAAA"), 👍, 👎 (abre una incidencia en Jira-Lag™ contra ti) y 🔄 regenerar (da una respuesta peor).
- **Límite de mensajes falso**: a los 8 mensajes te ofrece Goat-GPT Plus por una botella de pacharán al mes, o seguir gratis con cabrito-mini.
- **Historial que se llena solo** con títulos absurdos sacados de tus mensajes.
- Funciona en móvil, con la barra lateral plegable tras el botón ☰.

> La web principal enlaza a la copia desplegada en <https://goatgpt.netlify.app/>.

---

## 🎓 Campus PACHAROS

`Campus/index.html` (un solo archivo con su propio CSS y JS)

**P**lataforma de **A**prendizaje **C**orporativo **H**ostil, **A**doctrinamiento y **R**eciclaje **O**bligatorio **S**upervisado: el campus virtual de formación del ITQ, en la línea de las plataformas de formación corporativa (itinerarios asignados, vídeos obligatorios, test, ranking y certificados), pero distópico.

| Sección | Qué pasa |
|---|---|
| 🏠 **Mi panel** | Cumplimiento formativo del 12 % (mínimo exigido: 110 %), racha de 0 días "porque has parpadeado" y Puntos de Sumisión que bajan solos |
| 📚 **Mis cursos** | Ciberseguridad, PRL Caprino, Código Ético del Pacharán, Máster en Procrastinación Productiva (atascado al 99 %), Ex-Celos™ avanzado y Liderazgo Vertical, bloqueado porque su requisito previo es él mismo |
| ▶️ **Vídeo obligatorio** | 47:13 minutos que no se pueden adelantar (si lo intentas, retrocede un 10 %). Velocidad máxima 0,5× (1× es Premium y 2× solo para directivos). Cada poco pregunta "¿Sigues ahí?" con 5 segundos para contestar, y cambiar de pestaña lo reinicia |
| 📝 **Evaluación** | 4 preguntas con temporizador que se acelera. La respuesta correcta cambia de sitio al intentar elegirla (ratón, dedo o teclado). La nota siempre es un suspenso entre 4,00 y 4,99; la revisión cuesta 35 € y la hace La Cabra |
| 🏆 **Ranking** | La Cabra y la Dirección arriba; tú, en el puesto 4.029. Insignias como "Asistente pasivo" o "Pausador compulsivo" |
| 💬 **Foro** | Tus dudas quedan "pendientes de moderación (6-8 semanas)" y el Tutor Automático contesta enseguida con respuestas inútiles |
| 📝 **Encuesta** | Las notas por debajo de 9 se corrigen solas a 10, y el corrector de tono cambia "aburrido" por "apasionante" mientras escribes |
| 🎓 **Certificados** | Certificado de asistencia "física, que no mental" con tu nombre, firmado por Mari Chantal y La Cabra, con el sello "NO VÁLIDO". Descargarlo cuesta 49,99 € y abre el diálogo de impresión |

Además, una banda superior avisa de que una formación obligatoria vence en 59 segundos (y cuando vence, empieza otra), y la campana de notificaciones genera 3 nuevas cada vez que las marcas como leídas.

**Truco:** en la pantalla del vídeo, escribe `pacharan` para dar el vídeo por visto ("código secreto de directivo").

---

## 📁 Estructura del repositorio

```
ITQweb/
├── index.html                 # Web principal
├── js/
│   ├── main.js                # Interactividad de la web principal
│   └── excuses.html           # Generador de Excusas Corporativas
├── styles/
│   ├── main.css               # Estilos de la web principal y del generador
│   └── blog.css               # Estilos del blog
├── blog/
│   ├── index.html             # Portada del blog
│   ├── *.html                 # 9 artículos
│   └── balido.mp3
├── Portal_v02/index.html      # ITQ Hub
├── Goat_GPT_2/index.html      # Goat-GPT
├── Campus/index.html          # Campus PACHAROS
├── fundadora.jpg              # Foto de la Dra. Mari Chantal (también imagen para redes)
├── balido.mp3                 # El balido oficial
├── favicon.svg / favicon.ico
├── robots.txt
├── googlea5da5b5b1423e411.html  # Verificación de Google Search Console
├── netlify.toml               # Configuración por si se despliega en Netlify
├── LICENSE                    # Apache License 2.0
└── README.md
```

Las versiones antiguas (`v0`–`v2`, `Portal_v01`, `Goat_GTP`) se eliminaron en diciembre de 2026 y siguen disponibles en el historial de Git.

---

## 💻 Probar en local

No hace falta instalar nada. Desde la carpeta del repositorio:

```bash
python -m http.server 8000      # o: npx serve   ·   o: php -S localhost:8000
```

y abre <http://localhost:8000>.

> Mejor usar un servidor que abrir `index.html` con doble clic: así funcionan bien las rutas relativas, el audio y el almacenamiento local.

**Reiniciar logros y preferencias.** La web guarda su estado en el `localStorage` del navegador, en estas claves: `itq_achievements`, `itq_button_clicks`, `itq_resaca_mode`, `itq_excusas_count` e `itq_excuse_history`. Para empezar de cero, ejecuta en la consola del navegador:

```js
Object.keys(localStorage).filter(k => k.startsWith('itq_')).forEach(k => localStorage.removeItem(k));
```

---

## ✍️ Cómo añadir contenido

### Un artículo nuevo en el blog
1. Copia un artículo existente de `blog/` como plantilla (ej. `blog/nuevo-articulo.html`).
2. Cambia `<title>`, la `description` y las etiquetas `og:` del `<head>`, la categoría, la fecha y el contenido.
3. Enlázalo en **dos sitios**:
   - `blog/index.html` (en su categoría)
   - la sección Blog de `index.html` (si debe salir en portada)
4. Si usas imágenes, guárdalas en una carpeta `images/` (créala si no existe) y comprueba que existen. Una ruta rota deja un hueco en el artículo.
5. Requisito editorial del ITQ: al menos un botón con su `alert` satírico y una referencia al pacharán, las cabras o el caos corporativo.

### Una aplicación nueva en el ITQ Hub
1. Añade una tarjeta `.app-card` en `Portal_v02/index.html` con su botón `openModal('clave')`.
2. Añade la entrada `clave` en el objeto `appConfigs` (título, descripción y botones).
3. Añade el mensaje de confirmación en `triggerAction()`.

### Un comando nuevo en la terminal de Endrin-OS
Añade un bloque `if (lowerCmd === 'mi-comando') { … return; }` en `executeCommand()`, antes del *fallback* del KERNEL PANIC, y documéntalo en la ayuda de `help`.

### Una respuesta nueva para Goat-GPT
Añade una cadena a la categoría que corresponda del objeto `RESPUESTAS` en `Goat_GPT_2/index.html` (`lore`, `gaslighting`, `tech`, `chantal`, `saludo`, `identidad`, `despedida`, `queja`, `redactar`, `comida`, `clima`, `amor`, `otrasIA`, `tics`, `cto`…). Las cadenas pueden llevar los huecos `{tema}`, `{lenguaje}` y `{hora}`, que se rellenan con lo que escribió el usuario. Para una respuesta con código, añade `{ text: '…', code: '…' }` a `RESPUESTAS.codigo`. Las palabras clave de cada tema están en `TEMAS` (el primero que coincide gana; saludo y gracias van al final).

---

## 🧭 Convenciones del código

- **Sin frameworks ni dependencias.** Si algo necesita una librería, probablemente no lo necesita.
- **Botones de broma con `<button type="button">`**, nunca `<a>` sin `href`, para que funcionen con el teclado:
  ```html
  <button type="button" class="btn" onclick="alert('Error 404: Funcionalidad no encontrada. Inténtalo de nuevo nunca.')">Haz clic aquí</button>
  ```
- **Nada de estilos en línea** en la web principal: usa clases en `styles/main.css`. Allí hay utilidades listas (`.section-intro`, `.btn-small`, `.tech-card`…).
- **Colores en variables CSS** dentro de `:root`. El color de la casa es el **rojo pacharán `#8b0029`** (`--pacharan-red`).
- **Rutas relativas** (`../styles/…`, `blog/…`) para que todo funcione igual en local y en cualquier servidor (por ejemplo, Netlify). No uses URL absolutas a un dominio concreto.
- Cada evento se registra **una sola vez**. La lógica de la web principal vive en `js/main.js`; no la dupliques en `<script>` dentro del HTML.
- Todo el texto, en español y con el tono del ITQ.

---

## 🚀 Despliegue

**El repositorio no se publica en GitHub Pages**: sirve solo para guardar el código. Goat-GPT tiene una copia desplegada en Netlify (<https://goatgpt.netlify.app/>) y el ITQ Hub, otra (<https://portalkaprino.netlify.app/>).

Como no hay un dominio fijo, las páginas no llevan `og:url` ni `sitemap.xml`, y las vistas previas en redes usan rutas relativas. Si algún día la web tiene dominio propio, conviene volver a poner `og:url` e imágenes con URL absoluta y crear un `sitemap.xml`.

**Netlify.** El repositorio incluye `netlify.toml`, con cabeceras de seguridad y de caché. Ojo: marca CSS y JS como `immutable` durante un año. Si se despliega allí, conviene versionar los nombres de archivo (ej. `main.css?v=2`) para que los cambios lleguen a los visitantes.

---

## 🧹 Pendientes conocidos

- Las carpetas `Portal_v02/` y `Goat_GPT_2/` mantienen su nombre para no romper los enlaces existentes. Si se renombran (ej. `hub/`, `goat-gpt/`), hay que actualizar los enlaces de `index.html` y de este README.

---

## 📜 Licencia y créditos

Publicado bajo la **[Apache License 2.0](LICENSE)**: puedes usarlo, modificarlo y redistribuirlo, siempre que no culpes a la cabra cuando algo salga mal.

- **Inspiración:** el canal de YouTube [ITQuentar](https://www.youtube.com/@ITQuentar/videos).
- **Reparto:**
  - **Dra. Mari Chantal**: CEO, Chief Visionary Dictator y Arquitecta del Caos.
  - **La Cabra**: Lead Developer, CTO y responsable de la latencia en los servidores.
  - **El Endrino**: combustible oficial del ITQ.

*El ITQ no se hace responsable de la pérdida de productividad, la adicción al pacharán, el síndrome del impostor ni de las cabras que hackeen tus sistemas.*

Toda semejanza con empresas reales es pura coincidencia (o no).

---

> **"Si el código compila a la primera, algo has hecho mal."** — Dicho popular del ITQ, según Goat-GPT

# ArtWellness · Notas de proyecto y plan de trabajo

> Documento de referencia rápida para futuras sesiones.
> Fuente de contenidos actualizada (16 dic 2026): `ArtWellness_Continguts_Web_per_validar3 (robert fins a la plana 8).docx`
> Documento anterior: `cabra_artwellness/ArtWellness_Continguts_Web_sense_Gowwing.docx`

---

## 0. Actualizaciones del documento «validar3» (16 dic 2026)

Cambios/validaciones respecto a la versión anterior:

- **Sello/lema validado**: «Cada cliente es exclusivo; Cada proyecto es único».
- **WhatsApp**: número validado **695 269 844**, pero el cliente todavía no sabe si lo quiere. NO incluir botón flotante ni enlaces de WhatsApp por ahora.
- **Páginas que no se mantienen**: Parques acuáticos (colaboraciones esporádicas), cabinas de infrarrojos / caminos de sensaciones y pediluvios (dentro de Espacios wellness), catálogo PDF 2020 (retirar; proponen subir el Cuatríptico).
- **Vídeos para la home**: el cliente tiene vídeos de Hovima Cool Spa (Tenerife), Moixaina Spa (Llop Gris), Serras Spa (Soldeu), Hotel Spa Grau Roig y Casa Wellness (Andorra la Vella), además de suelos/tarimas móviles exteriores e interiores. Los enviará por WeTransfer.
- **Tecnología e IA**: ejemplos validados como reales; añadir también baño de vapor (sauna húmeda).
- **Sostenibilidad**: darle importancia explícita (eco-friendly) con imagen de naturaleza/materiales.
- **Año de inicio**: comunicar **desde 2005** y explicar 1999 como origen personal del fundador.
- **Países donde han trabajado**: París (Francia), Pinheiro/Penafiel (Portugal), Punta Cana y Cap Cana (República Dominicana), Riviera Maya (México), Cartagena de Indias (Colombia), Montego Bay (Jamaica, quizás próximo).
- **Nueva lista de clientes/logos** (la anterior ya no es representativa): Hipotels Hotels & Resorts; Melià Hotels; Serras Collection; Hovima Hotels; Grau Roig, Plaza Hotels & Resorts; Marriott Hotels; Secrets Resorts & Spas; Catalonia Hotels & Resorts; Barceló; Mandarin Oriental; Iberostar.
- **Opiniones/testimonios**: faltan 2-3 reseñas reales; posibles contactos en Llop Gris, Plaza Hotels y Hovima.
- **Proyectos**: enlace de Drive enviado; Spa White Angel tiene 42 fotos y se propone como destacado; para cada ficha bastan 5 preguntas (cliente/ubicación, año, encargo, intervención, colaboradores) + fotos.
- **Espacios wellness**: cada espacio tendrá una foto grande, texto corto y emocional y máximo 3-4 detalles clave (sin listas de características). Estructura fija de subpáginas: 1) hero con una frase, 2) experiencia, 3) qué la hace única (3-4 ideas), 4) galería de proyectos, 5) CTA final. Fichas técnicas solo bajo petición desde Profesionales.
- **SteamPool**: darle también protagonismo en la home.
- **Equipo (Nosotros)**: pendiente nombre, cargo, foto y 2-3 líneas de cada responsable de departamento.
- **Profesionales**: las fichas técnicas solo se envían bajo petición desde esta página (pendiente validar descarga directa o solicitud).

---

## 1. Estado actual

### Páginas existentes
- `index.html` — **Home muy avanzada** (incluye bloques nuevos de Tecnología e IA, SteamPool destacado y Sostenibilidad; pendiente retoque pequeño del usuario, animación de texto del hero y material externo: logos nuevos, 2-3 reseñas, vídeos).
- `que-hacemos.html` — **Página creada** (hero, método 5 pasos, filosofía/calidad, servicios y CTA; contenido del Word). El **hero usa como vídeo de fondo** `assets/video/que-hacemos-hero-loop.mp4` (montaje 13,96 s en loop: primero obra/Porexpur 9,36–14,88 s y después spa/piscinas terminadas 22,88–31,32 s; 1280×720, silenciado; póster `assets/img/que-hacemos-poster.jpg`), con pausa por pestaña oculta/movimiento reducido. Se conserva el vídeo completo en `assets/video/que-hacemos-process.mp4`.
- `proyectos.html` — **Listado rediseñado** (hero full screen con imagen fija `assets/img/proyectos/hero.jpg`; se probó vídeo y se revirtió a petición del usuario, intro menta, filtros con Clubs deportivos y estado vacío, rejilla editorial con Llop Gris destacado, otros proyectos y CTA). Faltan fichas individuales nuevas y landings SEO por sector; pendientes 3 proyectos destacados sin datos/fotos (Grau Roig, Finca la Cuesta, Spa White Angel).
- `piscinas.html` — **Página principal actualizada** (hero full screen con vídeo de fondo `assets/video/piscinas-hero-loop.mp4` de 8 s extraído del vídeo de capcalera, intro menta, tipologías, agua, materiales con enlaces a subpáginas, galería de piscinas reales y CTA).
- `piscinas-porexpur.html` — **Subpágina plantilla creada** (hero full screen, qué es Porexpur, por qué lo elegimos, acabados y luz, proyectos, CTA). Decisión del usuario: el resto de subpáginas de piscinas (`piscinas-inox.html`, `piscinas-de-obra.html`, `piletas-de-contraste.html`, `cubiertas-piscinas.html`) NO se crean en estático porque el proyecto migrará a WordPress y se replicarán desde esta plantilla.
- `nosotros.html` — **Rediseñada y actualizada** con contenido del Word: hero editorial en menta con imagen cálida a la derecha, historia, cifras, filosofía, #sostenibilidad (agua/energía/materiales), equipo y showroom. Diseño propio, no hero full screen genérico. Pendientes: fichas individuales del equipo (fotos/nombres/cargos) y validar agradecimiento a Josep Gispert Boix.
- `llop-gris.html` — **Ficha de proyecto rediseñada como plantilla** (hero full screen, datos, El reto/Nuestra propuesta, Qué incluye, galería de 7 fotos, colaboradores y CTA).
- `casa-serras.html` — **Ficha creada con la misma plantilla** (Hotel Casa Serras, Andorra la Vella: reto, propuesta, 4 espacios incluidos y galería con fotos nuevas copiadas de `cabra_artwellness/Fotografias/Hotel Serras Andorra` a `assets/img/proyectos/casa-serras/`).
- `arbre-del-tarter.html` — **Ficha creada con la misma plantilla** (Arbres del Tarter, residencial: reto, propuesta, 11 espacios incluidos y galería con fotos nuevas copiadas de `cabra_artwellness/Fotografias/Residencial Arbre del Tarter` a `assets/img/proyectos/arbre-del-tarter/`).
- Faltan fichas de `caldea.html` y `costa-adeje.html` (enlazadas desde el listado), y Grau Roig, Finca la Cuesta y Spa White Angel cuando haya datos.
- **Animación de entrada de página**: clase `aw-page-enter` en el `<body>` + keyframes en `assets/aw.css` (fade + subida suave de `main` 0.6 s, respetando `prefers-reduced-motion`). Aplicada a páginas interiores (proyectos, qué hacemos, piscinas, espacios wellness, nosotros, profesionales, contacto, llop-gris y plantillas).

- `espacios-wellness.html` — **Página principal creada y actualizada al doc validar3**: hero con vídeo de fondo `assets/video/espacios-wellness-hero-loop.mp4` de 9,3 s extraído del vídeo de capcalera; los 8 espacios llevan foto grande, texto corto emocional y 4 detalles clave en chips (sin listas de características); enlaces a la subpágina plantilla de Saunas, “Otras soluciones” y CTA.
- `profesionales.html` — **Página creada** (hero editorial asimétrico “Tu partner wellness”, perfiles Arquitectos/Interioristas/Promotores/Constructoras, áreas de acompañamiento y CTA solicitar documentación técnica).
- `contacto.html` — **Página creada y ajustada** (hero menta en una columna, subtítulo “Te responderemos personalmente.”, formulario con campos oscuros/bordes sutiles, tarjeta y datos alineados arriba, tipo de proyecto preseleccionable por `?tipo=`, datos Barcelona/Andorra y redes; formulario demo sin backend).
- `espacios-wellness-saunas.html` — **Subpágina plantilla creada y ajustada al doc validar3** (Saunas a medida: hero, la experiencia, qué la hace única con 4 puntos clave, proyectos y CTA). Los 8 enlaces “Descubrir” de `espacios-wellness.html` apuntan temporalmente a esta página; el resto de espacios se crearán más adelante / en WordPress.

### Páginas creadas recientemente (SEO + Tecnología)
- `tecnologia.html` — **Creada** (hero “Tecnología que no se ve, bienestar que se siente”, 3 escenas de storytelling con imagen, gestión autónoma con IA y CTA). Enlazada en el footer.
- Landings SEO por sector (creadas y enlazadas desde `proyectos.html` → “Proyectos por sector”):
  - `proyectos-spa-para-hoteles-resorts.html`
  - `proyectos-balnearios-centros-termales.html`
  - `proyectos-gimnasios-centros-deportivos.html`
  - `proyectos-wellness-residencial-lujo.html`

### Páginas legales creadas
- `faq.html` — **Creada**: hero menta + 12 preguntas frecuentes en acordeón desplegable (proyectos, método, piscinas, espacios wellness, SteamPool, tecnología, países, showroom, profesionales, contacto) + CTA.
- `privacidad.html` — **Creada**: base de política de privacidad (responsable, datos, finalidades, base jurídica, conservación, destinatarios, derechos, cookies, seguridad, cambios). Revisar con asesor legal antes de publicar y completar datos societarios/CIF si procede.

### Enlaces pendientes de resolver en WordPress
- Fichas de proyecto `caldea.html` y `costa-adeje.html` (decisión: se resolverán como plantilla en WordPress, no se crean en estático).
- Subpáginas de piscinas:
  - Piscinas en Porexpur
  - Piscinas en acero inoxidable
  - Piscinas de obra
  - Piletas de contraste
  - Cubiertas, tarimas móviles y fondos hidráulicos

---

## 2. Sistema de diseño y decisiones ya tomadas

### Tipografías
- **Manrope** — marca, interfaz, textos y etiquetas.
- **Newsreader** — toda la tipografía serif (sustituye a Playfair Display).
- **Sin cursivas en la web**: todos los `em` y acentos van en estilo normal. No usar `font-style: italic` ni fuentes script (Italianno eliminada).
- El panel de pruebas tipográficas del hero **ya fue eliminado**.
- Fuentes locales de prueba en `assets/fonts/` (Self Modern trial, Sabon, ITC Century) **no se usan**; solo estaban para el panel. No cargarlas.

### Paleta
- Negro `#000`, blanco `#fff`, escala de grises.
- Acento menta muy suave: `--aw-mint: #e8f3eb` (fondos de secciones claras, hovers, selección, detalles).
- Textos sobre negro: blancos / grises según opacidad. No sustituir el blanco global por menta.

### Variables y escala (`assets/aw.css`)
- `--aw-serif: "Newsreader", Georgia, "Times New Roman", serif;`
- `--aw-display: clamp(2.4rem, 8vw, 5.75rem);` → **92 px en desktop**.
- Usar `--aw-display` en titulares de misma jerarquía (hero, manifiesto, piscinas, cierre, “Hablemos de tu proyecto”, showroom…).
- `--aw-mint: #e8f3eb`.
- Escala proporcional en móvil; no usar alturas de ventana para tamaños de tipografía.

### Convenciones
- Todas las páginas comparten `assets/aw.css` (navbar, menú móvil, botones, sistema editorial, footer, modal móvil, etc.).
- Los estilos específicos de cada página van en un `<style>` dentro del HTML.
- Idiomas: textos en castellano (idioma maestro). El selector ES/CA/EN/FR es demo visual.
- SEO: usar los meta title / meta description del documento Word.
- Mantener el tono: elegante, sensorial, arquitectónico, frases cortas, poca técnica.
- Respetar `prefers-reduced-motion`.

### Footer (estado actual)
- Fondo negro completo.
- Etiquetas pequeñas (BARCELONA, ANDORRA, NAVEGACIÓN, REDES, NEWSLETTER) en opacidad ~0.58.
- Línea copyright encima con borde `rgba(255,255,255,.1)`, texto gris opacidad ~0.57.
- Wordmark gigante “ArtWellness”: `13vw`, color `#1a1a1a`, centrado, letras completas visibles, ~60px de aire respecto al copyright y ~14px de margen inferior.
- Columnas del footer: Barcelona, Andorra, Navegación, Redes + Newsletter.

---

## 3. Home (`index.html`) — bloques actuales

1. **Intro**: logo sobre blanco, se retira con scroll/click/tecla.
2. **Hero**:
   - Vídeo de fondo en loop ping-pong: `assets/video/hero-indoor-pool-loop.mp4` (`0_Indoor_Pool_Spa_1280x720`, ~21 s).
   - Titular: “Creamos emociones, proyectamos bienestar.” (sin cursiva).
   - Subtítulo actual: “Piscinas, saunas y circuitos a medida. Llave en mano.”
   - Barra flotante selector “Tipo de proyecto” + CTA “Ver proyectos”.
   - Pendiente: animación de texto (más adelante) y posible retoque que indicará el usuario.
3. **Escena “Ningún proyecto se parece a otro”**:
   - Vídeo de fondo `assets/video/curtain-sauna-loop.mp4` (`7136826_Sauna_Bench_1280x720`, ping-pong ~14,28 s).
   - Se pausa solo cuando el primer proyecto la tapa por completo.
   - Se eliminó la ficha de Llop Gris de esta escena: pasa directamente al siguiente panel (Caldea).
4. **Proyectos apilados**: Caldea y Hotel Casa Serras (paneles sticky con imagen).
5. **Manifiesto**: “¿Otra vez el mismo spa?” + texto que se enciende al scroll + cierre “No adaptamos tu proyecto a nuestras limitaciones. Nos adaptamos a lo que imaginas.” (todo mismo estilo, sin cursiva).
6. **Dos puertas**:
   - Texto sobre fondo negro con texturas reales (imágenes CC0 de Poly Haven):
     - Hospitality → `assets/img/textures/stone-grey-cartago.jpg`
     - Residencial → `assets/img/textures/wood-teak.jpg`
   - Sin números 01/02. Etiquetas HOSPITALITY / RESIDENCIAL, titulares grandes, descripción, “DESCUBRIR →”, hover con zoom/brillo y flecha.
   - CSS: madera con más contraste que la piedra para compensar; degradado inferior en piedra más oscuro para legibilidad.
7. **Seis elementos**: “Seis elementos, infinitas sensaciones” (Agua, Calor, Vapor, Luz, Aroma, Acabados), sección menta.
8. **Piscinas**: “También somos piscinas. Desde siempre.”
   - Fondo: vídeo `assets/video/hero-spout-ripples-loop.mp4` (`0_Spout_Ripples_1280x720`, ping-pong ~10 s) con póster `assets/img/pool.jpg`.
   - Solo se reproduce cuando está en pantalla; sin parallax JS sobre el vídeo.
9. **Franja de confianza**: logos centrados, cifras +20 / +5.000 y testimonio real:
   - “Te asesoran en todo momento haciendo que cada uno de sus trabajos sean únicos.”
   - Autor: Cliente de ArtWellness.
   - Barra vertical central, cifras compactas y centradas, logos opacidad ~0.65.
10. **Cierre emocional**: “Hablemos de tu proyecto.” + chips + CTA, sección menta `100svh`, centrada.
11. **Showroom**: “Ven a vivir nuestro showroom”
    - Fondo negro, texto a la izquierda (titular 2 líneas, contacto y dirección en columna), foto `assets/img/showroom.jpg` a la derecha a la misma altura.
    - Full-screen retirado para evitar hueco negro; padding inferior 100–120px.
12. **Footer**.

### Franja de confianza rediseñada (16 dic 2026, 2ª iteración)
- Escritorio: columna izquierda con kicker, titular, frase, cifras (+20 / +5.000), testimonio pequeño debajo y logos compactos de cierre; sin líneas horizontales internas. Mapa mundial SVG inline a la derecha, mucho más grande, llegando al borde derecho de la pantalla y con máscara de fundido lateral; centrado verticalmente con el texto.
- Mapa estilo punteado (patrón SVG de puntos para el mundo base) con países destacados en menta con brillo: Francia, Portugal, España (marcada como origen con punto blanco y etiqueta “ESPAÑA · ORIGEN”), República Dominicana, México, Colombia y Jamaica. Andorra añadida como punto + etiqueta (no está en Natural Earth 110m). Etiquetas europeas reorganizadas con líneas cortas sin solapes.
- Textos nuevos propuestos: kicker “Trayectoria internacional”, título “Bienestar sin fronteras”, frase “Más de 20 años creando espacios wellness en España, Andorra y fuera de nuestras fronteras.” y etiqueta de mapa “ESPAÑA · ORIGEN” (el resto de textos/datos se mantiene).
- Animación: países se iluminan al entrar en viewport (`is-in` por IntersectionObserver) y los puntos pulsan; respeta `prefers-reduced-motion`.

### Logos de clientes integrados (16 dic 2026)
- Franja de logos actualizada con 12 marcas en dos filas centradas y compactas (6 + 6): Hipotels, Meliá, Serras Collection, Hovima, Grau Roig, Iberostar, Plaza Hotels & Resorts, Marriott, Secrets Resorts & Spas, Catalonia, Mandarin Oriental y Barceló. Retirados Hyatt y Pullman del HTML.
- Archivos originales en `assets/logos/`: `hipotels.svg`, `melia.svg`, `serras.svg`, `hovima.png`, `grauroig.svg`, `iberostar.svg`, `plaza.png`, `marriott.svg`, `secrets.png`, `catalonia.png`, `mandarin.svg`, `barcelo.svg`. Fuentes: webs oficiales de Hipotels, Serras Collection, Hovima, Grau Roig y Plaza Hotels & Resorts; Marriott e Iberostar vía Wikimedia Commons; Secrets vía Iconape; Catalonia convertido de WebP oficial a PNG; a Iberostar se le quitó el rectángulo de fondo azul original para renderizar en blanco sobre negro. Todos se tiñen a blanco con CSS sin redibujar.
- Pendiente confirmar con cliente si “Grau Roig / Plaza Hotels & Resorts” del documento son dos marcas separadas (se han incluido ambos logos).

### Franja de confianza · logos con más protagonismo (16 dic 2026, 3ª iteración)
- Nuevo título de bloque en serif blanca: **“Han confiado en nosotros”** (sustituye la etiqueta gris pequeña). Texto nuevo visible a revisar.
- Logos ~30–40 % más grandes y ajustados por peso visual individual: Hipotels, Meliá, Serras, Hovima, Grau Roig, Iberostar, Plaza, Marriott, Secrets, Catalonia, Mandarin y Barceló. Dos filas de 6 ocupando el ancho completo del contenido (máx. 84rem); en <=1100px fluyen centrados con wrap.
- Más aire superior (`margin-top` amplio) para separar el bloque del mapa.
- La reseña se ha movido al final, debajo de los logos, centrada y con tamaño medio.
- Comprobado en escritorio y móvil (390px): sin solapes ni scroll horizontal en la sección.

### Franja de confianza · ajuste de escala (16 dic 2026)
- Título “Han confiado en nosotros” reducido a `clamp(1.85rem, 2.7vw, 2.6rem)`.
- Logos reducidos ~20 % respecto a la iteración anterior (manteniendo la mejora de legibilidad) y repartidos con `justify-content: space-between` para que las dos filas sigan ocupando todo el ancho del contenido. Menos aire vertical antes del bloque (`clamp(4rem, 8vh, 6rem)`).

### Franja de confianza · compactado final (16 dic 2026)
- Testimonio de vuelta en la columna izquierda, debajo de las cifras, alineado a la izquierda y en tamaño pequeño (ahorra altura).
- Bloque superior reducido ~12–14 %: titular `clamp(2.2rem, 6.8vw, 4.95rem)` y mapa al 88 % de su contenedor alineado a la derecha.
- Título de logos reducido a `clamp(1.3rem, 1.7vw, 1.55rem)` (~24px en escritorio, aprox. mitad entre la etiqueta gris antigua y el título grande).
- Menos aire entre mapa y logos (`clamp(2.5rem, 5vh, 3.5rem)`) y entre las dos filas (`clamp(0.9rem, 1.5vw, 1.35rem)`). Las filas siguen ocupando todo el ancho con `space-between`.
- Logos prácticamente iguales; Barceló e Iberostar más grandes (56px / 58px de alto máx.) para compensar su menor peso visual. Altura total de la sección: ~899px en escritorio (antes ~1149px).
- Comprobado en escritorio y móvil: sin overflow horizontal en la sección.

### Franja de confianza a pantalla completa en escritorio (16 dic 2026)
- Solo escritorio (`min-width: 961px`): `min-height: 100vh` → `100dvh` → `100lvh` (garantiza ocupar toda la pantalla visible aunque el navegador oculte su interfaz; antes `100svh` podía quedar corto). `padding-top` descuenta `--aw-nav-h` y centrado flex del contenido en el espacio libre bajo el menú. En móvil/tablet la altura es natural (sin `min-height`).
- Titular, mapa, cifras, reseña y espaciados escalan según la altura con unidades `vh`/`svh`: mapa `min(88%, 80svh)`, titular `clamp(2.2rem, min(6.8vw, 9.2vh), 4.95rem)`, etc.
- Comprobado en iframes: 1366×768 (sección 768px, contenido 47px bajo el menú, logos dentro con 53px de margen inferior), 1440×900 (900px, logos con 94px de margen), 1430×869 y móvil 390×844 (altura natural 680px). Sin tocar la sección de sostenibilidad ni añadir scroll-snap/scroll-jacking.

### Home · secciones ocultas y revisión móvil (16 dic 2026)
- Ocultadas (atributo `hidden` + nota HTML) las secciones de la home **Espacios wellness · Producto diferencial** (`x-steam`, “SteamPool”) y **Sostenibilidad** (`x-sustain`, “Bienestar que respeta el entorno”). Se restaura la de **Seis elementos** (`x-elements`), que estaba bien. No se han borrado; se restauran quitando el `hidden`.
- Añadida regla global `[hidden]{display:none !important}` porque `.x-steam` tenía `display:flex` explícito que anulaba el `hidden` por defecto.
- Revisado responsive móvil (390×844, 360×740) y tablet (768×1024): sin scroll horizontal (`document.scrollWidth == clientWidth`), secciones apiladas correctamente. El único elemento que desborda su contenedor es la imagen del carrusel de proyectos, pero está dentro de un scroller horizontal propio y no provoca scroll de página.

### Home · nota de proyectos en 2 líneas (16 dic 2026)
- `.projects__note` (“Cada espacio nace de una necesidad diferente…”) ampliado a `max-width: 50rem` y con `text-wrap: balance` para que quede en dos líneas en pantallas de escritorio/portátil y tablet; en móvil fluye a más líneas de forma natural.

### Home · Tecnología e IA: imagen cuadrada y responsive (16 dic 2026)
- `.x-tech__media` ahora es contenedor cuadrado (`aspect-ratio: 1/1`) con la imagen en `height:100%; object-fit:cover` (antes el atributo `height` de la imagen forzaba un rectángulo alto que rompía el móvil).
- El bloque responsive de `.x-tech__grid` / `.x-sustain__grid` estaba dentro de `<noscript>` y no se aplicaba: movido al `<style>` principal. En móvil la imagen va debajo del texto y en cuadrado (335×335 en 390px).

### Home · Tecnología e IA en tema claro menta (16 dic 2026)
- Sección `.x-tech` pasada de fondo negro a `var(--aw-mint)` con texto `--aw-grey-900`/`--aw-grey-700`, enlace y bordes en gris oscuro, igual que “Seis elementos”. `data-nav` → `light` para que la barra se vuelva oscura sobre ella.

### Home · wordmark del footer sin corte superior (16 dic 2026)
- `.x-foot__mark` pasó de `line-height: 0.9` a `1.04` para que las mayúsculas “ArtWellness” no se corten por arriba (antes el `overflow:hidden` + line-height 0.9 recortaba la parte alta de las letras). El recorte inferior sigue controlado por el borde del footer.
- Añadido versionado al CSS (`assets/aw.css?v=…`) para evitar caché en la vista previa.

### Home · CTA de cierre (16 dic 2026)
- Eliminada la línea “Quiero un spa para…” del bloque de cierre (`.x-close`); se mantienen los chips de categorías y el botón “Contactar”.

### Franja de confianza · feedback cliente (16 dic 2026)
- Cifras (+20 / +5.000) en **Manrope** (antes serif).
- Reseña y logos como **bloques dentro de la misma sección a pantalla completa** (`x-trust`), no como secciones separadas: márgenes moderados (`clamp(2rem, 4vh, 3rem)`) para que se lean como una sola composición con la cifras + mapa.
- **Mapa más grande**: columna izquierda de 30rem→26rem y `width: min(92%, 90svh)` (antes 88%/80svh).
- Sección verificada a pantalla completa en 1440×900, 1366×768 y 1920×1080 (contenido dentro del alto del viewport); móvil con altura natural y sin desborde horizontal.

### Franja de confianza · reestructurada en 3 secciones (16 dic 2026)
- **Trayectoria internacional** (`.x-trust`) ahora contiene SOLO mapa + cifras y ocupa toda la pantalla (min-height 100vh/svh/lvh en escritorio). Mapa agrandado (columna izquierda 22rem, mapa a `width:100%` de su columna con sangrado). Cifras en Manrope.
- **Reseñas** en sección propia (`.x-reviews`, fondo negro, centrada).
- **“Han confiado en nosotros” / logos** en sección propia (`.x-clients`, fondo negro, centrada).
- Pendiente de ajustar el diseño de las secciones de reseñas y logos más adelante.

### Sección de reseñas · marquee de tarjetas (16 dic 2026)
- Rediseñada `.x-reviews`: título en serif **“Lo que opinan nuestros clientes”** a la izquierda y una frase breve a la derecha; debajo **dos filas de tarjetas** que se desplazan en sentidos opuestos (marquee CSS), con bordes **cortados y difuminados** (máscara).
- Cada tarjeta: foto circular pequeña, nombre, cargo · hotel, opinión (2–3 líneas) y etiqueta **“Ejemplo”**. Fondo gris muy oscuro (`#161616`), borde fino, esquinas redondeadas. Sin estrellas ni fechas.
- El movimiento se **pausa al hacer hover/focus**; respeta `prefers-reduced-motion` (se convierte en scroll). En **móvil**, una sola fila deslizable con el dedo (`overflow-x:auto`, sin animación).
- **Data-driven**: tarjetas en `<script type="application/json" id="x-reviews-data">` (array de `{name, role, hotel, quote, photo, alt}`); añadir tarjetas = añadir objetos sin tocar diseño/JS.
- Textos nuevos (ejemplo, sin nombres ni hoteles reales): 6 tarjetas de ejemplo (Nombre Ejemplo, Cliente Ejemplo, Ejemplo Uno…Cuatro) y el título/lead de la sección.

### Sección de reseñas · ajustes (16 dic 2026)
- Citas de las tarjetas en **Manrope**; el título de la sección («Lo que opinan nuestros clientes») en **serif** (tipografía de titulares).
- El marquee **se mueve siempre** (sin pausa al hover); solo deja de animar con `prefers-reduced-motion` (pasa a scroll) y en móvil (deslizable).

### Showroom (16 dic 2026)
- Título cambiado a “Ven a vivir el showroom”.
- Teléfono (+34 93 683 43 81) y email (info@artwellness.com) en **Manrope** (antes serif).

### Proyectos · hero con vídeo (16 dic 2026)
- En `proyectos.html`, el hero “Proyectos que nos definen” ahora usa de fondo el vídeo `assets/video/indoor-pool-spa.mp4` (copiado de `Arxiu/0_Indoor_Pool_Spa_1280x720.mp4`) en vez de la imagen `hero.jpg` (que queda como `poster`). `autoplay muted loop playsinline`.

### Proyectos · introducción estilo “Qué hacemos” (16 dic 2026)
- En `proyectos.html`, la sección `.p-intro` («Cada proyecto es único…») ahora es **pantalla completa con fondo negro**, la frase en **serif grande** y **alineada abajo** (`align-items: flex-end`), imitando el hero de “Qué hacemos”. `data-nav` → `dark`.

### Páginas internas · intros a pantalla completa estilo Proyectos (17 dic 2026)
- Aplicado el patrón de `.p-intro` (pantalla completa, fondo negro, frase grande en serif centrada) a las intros de `que-hacemos.html` (`.qh-intro`), `piscinas.html` (`.w-intro`) y `espacios-wellness.html` (`.ew-intro`), manteniendo sus textos actuales; `data-nav` → `dark` en piscinas y espacios wellness. Verificado full-screen en escritorio (alto = viewport) y móvil sin overflow.

### Piscinas · sección de materiales con Porexpur destacado (17 dic 2026)
- Probado primero un slide horizontal anclado (`sticky` + recorrido JS); el cliente lo descartó por cómo se veía. **Eliminado** (sin restos de CSS/JS).
- Estado final: rejilla de tarjetas con imagen (gramática de «Los espacios»): **Porexpur destacado** a ancho completo con imagen a la izquierda (16:10) y texto grande en serif a la derecha; debajo, Acero inoxidable y Obra (2 columnas) y luego Piletas de contraste y Cubiertas/tarimas/fondos (2 columnas). En móvil todo apila en 1 columna.
- Cada tarjeta conserva el kicker: «Sistema constructivo» (Porexpur, Acero, Obra) y «Solución» (Piletas de contraste, Cubiertas/tarimas/fondos).
- Imágenes aportadas por el cliente en `assets/img/piscinas/` (`porexpur.jpg`, `acero-inox.jpg`, `obra.jpg`, `contraste.jpg`, `cubiertas.jpg`).
- Enlaces «Descubrir» solo se mantienen en Porexpur (`piscinas-porexpur.html` existe); en los otros 4 se retiran de momento (con TODO) porque las páginas aún no existen y daban 404.
- Verificado en 1366×768, 1440×900, 768×1024 y 390×844: sin overflow horizontal.

### Piscinas · alineación de “Piscinas que ya están en marcha” (17 dic 2026)
- Corregido en `.w-real`: las imágenes no alineaban con el título porque (1) el `<figure>` conservaba el margen por defecto del navegador (40px laterales) → añadido `margin: 0`, y (2) la segunda imagen tenía `margin-top` que la bajaba respecto a la primera → eliminado. Ahora título y ambas imágenes superiores comparten borde izquierdo y línea superior.

### Nosotros · “Historia” a pantalla completa en tema claro (17 dic 2026)
- La sección bajo el hero (`.a-history`, etiqueta «Historia» + texto) ocupa ahora toda la pantalla (`min-height: 100vh/100svh`, flex centrado), manteniendo el tema claro (fondo mint, texto oscuro). Etiqueta Manrope centrada, frase principal en serif grande (`clamp(1.9rem, 4vw, 4rem)`) y párrafos en Manrope más pequeños separados por línea fina. Mismo patrón que las intros de Proyectos/Qué hacemos/Piscinas/Espacios wellness pero en claro. Verificado full-screen en escritorio y móvil sin overflow.

### Nosotros · bloque de cifras convertido en “Trayectoria internacional” con mapa (17 dic 2026)
- La sección `a-stats` («Cifras de la empresa») se sustituye por el mismo bloque de la home (`.x-trust`: pantalla completa oscura, kicker «Trayectoria internacional», título «Bienestar sin fronteras», lead, cifras +20 / +5.000 y mapa mundial con países en mint y animación `is-in`). Se elimina la tercera cifra propia de Nosotros («2 · Sedes · Barcelona y Andorra») a petición del cliente; quedan +20 y +5.000 como en la home.
- Copiados a `nosotros.html` el SVG del mapa y los estilos/JS necesarios; fondo negro explícito en la sección. Verificado en 1366×768, 1440×900, 1024×768 y 390×844 sin overflow y con la animación del mapa activándose.
- Ajuste posterior: altura ampliada con la franja de la navbar fija (`min-height: calc(100dvh + var(--aw-nav-h))` en escritorio; `100svh` en móvil) para que la sección llene siempre la ventana completa sin asomar las secciones claras vecinas.

### Nosotros · “Cuatro ideas que no negociamos” en 4 bloques cuadrados (17 dic 2026)
- Probado primero un formato de 4 columnas de fotos a pantalla completa con hover expansivo; el cliente lo descartó.
- Estado final: sección normal sobre fondo mint, título grande arriba y títulos de cada idea en **Newsreader** (serif de titulares); subtítulos/frases descriptivas en **Manrope**. Rejilla de 4 bloques: imagen cuadrada redondeada (1:1) + título + texto debajo, sin hover complejo (solo zoom suave de imagen). 4 columnas en escritorio, 2 en ≤1024px, 1 en ≤600px.
- Fotos usadas: `showroom.jpg` (se diseña), `hero-5.jpg` (sentidos), `textures/stone-grey-cartago.jpg` (materiales), `que-hacemos-poster.jpg` (servicio/equipo en obra, con uniforme ArtWellness).
- Verificado 1366×768, 768×1024 y 390×844 sin overflow.

### Nosotros · “Sostenibilidad” como foto inmersiva a pantalla completa (17 dic 2026)
- Sustituida la lista de líneas/texto gris por una sección inmersiva (`100svh`) con **vídeo de fondo en bucle ping-pong** (`assets/video/spout-ripples-pingpong.mp4`, generado con ffmpeg desde `Arxiu/0_Spout_Ripples_1280x720.mp4` concatenando el clip y su reverso, 10 s; poster `assets/img/proyectos/llop-gris/cover.jpg`), `autoplay muted loop playsinline`, degradado oscuro y `data-nav="dark"`. Pausa con `prefers-reduced-motion` o pestaña oculta.
- Titular arriba a la izquierda «Bienestar que respeta el entorno.» en Newsreader.
- Abajo, 3 columnas (Agua / Energía / Materiales) con etiqueta en Manrope, mensaje grande en Newsreader («Menos químicos», «Menos consumo», «Hechos para durar»), una frase corta en Manrope y un `details/summary` «Saber más» que despliega el detalle técnico existente (nativo, sin JS).
- Frases cortas nuevas para revisar: «Filtración AFM e hidrólisis salina, sin exceso de químicos.», «Vasos Porexpur que aíslan y equipos que consumen solo lo necesario.», «Maderas certificadas, acero reciclable y acabados que envejecen bien.».
- En ≤760px las 3 columnas se apilan; verificado 1366×768 y 390×844 sin overflow.

### Nosotros · sección “Las personas detrás de cada proyecto” (17 dic 2026)
- Se ocultó con `hidden` y después se volvió a mostrar a petición del cliente (sin `hidden`). Se mantiene la regla `[hidden] { display: none !important; }` en Nosotros.

### Nosotros · hero con vídeo provisional (17 dic 2026)
- Sustituida `assets/img/nosotros/band.jpg` por `assets/img/nosotros/sobrenosotros.jpg` y después por un **vídeo provisional** en el hero: `assets/video/sobrenosotros-video.mp4` (copia de `sobrenosotrosvideo.mp4` de la raíz), `autoplay muted loop playsinline`, con `sobrenosotros.jpg` como poster. El CSS del hero aplica a `img` y `video`; el script de pausa con reduced-motion/pestaña oculta cubre también el vídeo del hero.

### Contacto · botón “Enviar mensaje” y teléfonos/emails en Manrope (17 dic 2026)
- Corregido el botón de envío: el `<button class="btn btn--outline">` tenía fondo blanco por defecto del navegador con texto blanco (invisible). Ahora fondo transparente con borde y texto blancos; al hover/focus/active pasa a fondo blanco y texto negro; estado disabled legible. Añadido `background: transparent` a `.btn--outline` y reset de fuente para `button.btn` en `assets/aw.css`.
- Teléfonos y emails de Barcelona y Andorra en `contacto.html` (`.ct-info__link`) pasan de serif a **Manrope 600**.

### Fichas de proyecto · navegación anterior/siguiente (17 dic 2026)
- Añadido bloque `.pr-pager` antes del cierre en las 3 fichas existentes (`llop-gris.html`, `casa-serras.html`, `arbre-del-tarter.html`): dos tarjetas oscuras con «← Proyecto anterior» y «Proyecto siguiente →», nombre en Newsreader y ubicación/tipo en Manrope. Orden circular: Llop Gris → Casa Serras → Arbres del Tarter → Llop Gris. En ≤760px se apilan en una columna.

### Logo animado de la marca integrado (17 dic 2026)
- Integrado el pack del diseñador (`ArtWellness_web_logo_animat`): `assets/aw-logo.js` + bloque CSS 3b en `assets/aw.css` + `<script src="assets/aw-logo.js?v=1" defer>` en todas las páginas (y `aw.css?v=5`).
- En la intro de la home, el logo estático se sustituye por el SVG animado (`span.intro__logo[data-aw-logo="intro"]`): empieza como isotipo AW y **se despliega solo a los 0,6 s** sobre la cortina blanca (si el usuario hace scroll/clic antes, se despliega al momento). La **cortina blanca no se retira hasta que el usuario hace scroll, clic, toque o pulsa una tecla**; entonces sube (retardo 0,15 s + 1 s) y muestra la web. En la navbar de todas las páginas sí se recoge/despliega periódicamente (quieto al hover/focus; con `prefers-reduced-motion` se mantienen los PNG originales).
- Añadida regla propia `.nav--on-light .aw-logo--nav { color: var(--aw-black); }` para que el logo animado cambie a negro en páginas con navbar sobre fondo claro (p. ej. Nosotros).
- Verificado en navegador: intro se despliega tras 2,2 s, navbar animada sin errores de consola.

### Revisión responsive general (17 dic 2026)
- Proyectos (≤760px): el título de la tarjeta destacada (Llop Gris) tenía un tamaño mayor que el resto aunque en móvil todas ocupan lo mismo; ahora todas las `.p-card__name` comparten tamaño (`clamp(1.35rem, 6vw, 1.75rem)`).
- Piscinas (≤760px): mismo ajuste en `.w-material--featured .w-material__name` para que Porexpur tenga el mismo tamaño que los demás materiales en móvil.
- Profesionales: los botones «Solicitar documentación técnica» desbordaban a 390px por `white-space: nowrap`; en `assets/aw.css` los `.btn` permiten salto de línea y reducen padding en ≤480px.
- Auditadas las 20 páginas a 360, 390, 768 px: sin overflow horizontal (los filtros de Proyectos son scroll horizontal intencional).

### Proyectos · alineación de la rejilla y “Otros proyectos” con filtros (17 dic 2026)
- `.p-grid` y `.p-others` tenían `max-width: 78rem` incluyendo el padding lateral `--aw-pad-x`, por lo que su contenido quedaba 56px más estrecho y sangrado respecto a `.p-filters__inner` / `.p-sectors__inner` (que sí tienen 78rem de contenido). Cambiado a `max-width: calc(78rem + 2 * var(--aw-pad-x))` manteniendo el padding: ahora los bordes de tarjetas, filtros, sectores y “Otros proyectos” coinciden en escritorio.

### Ajustes de home pendientes / a futuro (según documento Word)
- Animación elegante del texto del hero (pendiente, se hará más adelante).
- “También somos piscinas”: no tocar vídeo por ahora; el documento pide texto actualizado:
  - “Lúdicas, terapéuticas, utilitarias, desbordantes o infinitas. En Porexpur, en acero inoxidable o de obra. Diseñamos y construimos piscinas a la altura de la arquitectura que las rodea, y nos ocupamos también de lo que no se ve.”
- **Ya añadidos**: bloques **Tecnología e IA** (“Tu spa te espera listo”, enlace a `tecnologia.html`), **SteamPool** (banda destacada con imagen y CTA a `espacios-wellness.html`) y **Sostenibilidad** (“Bienestar que respeta el entorno”, CTA a `nosotros.html#sostenibilidad`). También actualizados hero/subtítulo/sello, manifiesto, puertas, piscinas, países y cierre.
- **Pendiente de material externo**: **Opiniones de clientes** (“Lo que dicen quienes ya lo viven”, 2-3 reseñas reales), **logos nuevos** de clientes en alta calidad y **vídeos de proyectos** para el hero.

---

## 4. Contenidos por página (resumen del documento Word)

### 4.1 Proyectos (listado + filtros + fichas)
- Meta title: `Proyectos de spa, wellness y piscinas | ArtWellness`
- Meta description: `Hoteles, thalassos, clubs deportivos y residencias exclusivas. Descubre los proyectos wellness que hemos diseñado y desarrollado llave en mano.`
- Hero: “Proyectos que nos definen” + texto “Cada proyecto es único porque cada cliente lo es. Aquí no encontrarás soluciones estándar, sino espacios pensados desde cero para un lugar, una forma de vivir y una experiencia concreta.”
- Filtros: Todos · Hoteles y resorts · Residencial · Thalassos y balnearios · Clubs deportivos.
- Cada filtro tendrá landing propia con texto SEO.
- Ficha tipo de proyecto:
  - Foto principal full screen.
  - Nombre, ubicación y tipología.
  - El reto (2-3 frases).
  - Nuestra propuesta (3-4 frases).
  - Qué incluye (lista corta de espacios).
  - Galería de fotos de detalle.
  - Plano general (si se puede publicar).
  - Colaboradores (arquitectura, interiorismo, constructora con enlaces/logos).
  - Enlace a web del cliente.
- 8 fichas propuestas: Llop Gris (Spa Moixaina), Hotel Casa Serras, Residencial Arbres del Tarter, Caldea, Hotel Grau Roig, Hovima Cool Costa Adeje, Finca la Cuesta, Spa White Angel.
- Contenidos detallados de Llop Gris, Casa Serras y Arbres del Tarter están en el Word (copiar de allí al maquetar).
- Muchos datos marcados `[PENDENT]` / `[VALIDAR]` (años, fotos, permisos, logos…).

### 4.2 Qué hacemos
- Hero: “Del primer boceto a la última gota” + texto de un solo interlocutor.
- El nuestro método (5 pasos): Escuchar · Diseñar · Proyectar · Construir · Acompañar (textos en el Word).
- Bloque: “Lo que no se ve también cuenta”.
- Bloque: “Nunca decimos que no”.
- Bloque precio/calidad (en el Word hay dos enfoques; validar con cliente).
- Bloque servicios (secundario): Diseño y asesoramiento · Ingeniería · Construcción e instalación · Equipamiento · Servicio técnico y postventa · Mantenimiento.

### 4.3 Piscinas + subpáginas
- Landing principal: “Piscinas que se diseñan, no se eligen”.
- Tipologías: Lúdicas, Terapéuticas, Utilitarias, Spas y piletas.
- El agua más cuidada (hidrólisis salina, filtración, gestión autónoma).
- Materiales (5 tarjetas con enlace a subpágina): Porexpur, acero inoxidable, obra, piletas de contraste, cubiertas/tarimas/fondos.
- Subpáginas:
  1. **Piscinas en Porexpur** — qué es, por qué lo elegimos, acabados y luz, proyectos, CTA.
  2. **Acero inoxidable** — diseño, ventajas (4 tarjetas), gestión autónoma, proyectos, CTA.
  3. **Obra** — solidez y garantía, cualquier forma/acabado, estanqueidad, reforma, proyectos.
  4. **Piletas de contraste** — experiencia, agua fría 8-10 °C / caliente 36-38 °C, hechas a medida.
  5. **Cubiertas, tarimas móviles y fondos hidráulicos** — tres soluciones (cubiertas, tarimas, fondos), CTA.
- Todos los textos y metas están en el Word.

### 4.4 Espacios wellness + subpáginas
- Landing principal: “Espacios que despiertan los sentidos”.
- Bloques con CTA a subpágina: Saunas a medida, Baños de vapor, SteamPool, Cabinas de sal, Templos de duchas, Fuentes de hielo, Tumbonas y bancos térmicos, Cabinas de tratamiento e hidroterapia.
- Bloque final “Otras soluciones” (sin subpágina): cabinas de infrarrojos, caminos de sensaciones y pediluvios, cabinas de hielo y nieve.
- Cada subpágina tiene estructura Hero · La experiencia · Qué la hace única · En nuestros proyectos · CTA (textos completos en el Word).

### 4.5 Tecnología e IA
- Hero: “Tecnología que no se ve, bienestar que se siente”.
- 3 escenas storytelling: después de esquiar, de vuelta de un viaje, mientras no estás.
- Bloque gestión autónoma con IA (faltan datos `[PENDENT]`: qué hace la IA, app/web, sistema propio, proyectos, capturas).
- CTA contacto.

### 4.6 Nosotros
- Hero: “Más de 20 años creando emociones” + historia (origen 1999 / desde 2005 validar).
- Filosofía: 4 ideas.
- **Sostenibilidad** (ancla `#sostenibilidad`): “Bienestar que respeta el entorno” — Agua, Energía, Materiales.
- Equipo: “Las personas detrás de cada proyecto” + fichas por departamento (foto + nombre + cargo + 2 líneas).
- Showroom: “Ven a vivirlo” + texto Vallirana.
- Agradecimiento a Josep Gispert Boix (validar si mantener).

### 4.7 Profesionales
- Hero: “Tu partner wellness”.
- Texto acompañamiento a arquitectos, interioristas, promotores y constructoras.
- CTA “Solicitar documentación técnica”.

### 4.8 Contacto
- “Hablemos de tu proyecto”.
- Texto: “Cuéntanos qué tienes en mente. Te responderemos personalmente.”
- Formulario corto: nombre · email · teléfono · tipo de proyecto (Hotel/Resort, Residencial, Thalasso/Balneario, Club deportivo, Profesional) · ubicación · mensaje · aceptación privacidad.
- Datos:
  - Barcelona (showroom y oficinas): C/ Major, 361 · 08759 Vallirana · +34 93 683 43 81 · info@artwellness.com
  - Andorra: Passatge d’Europa, 1 · Edifici Bolet, 4ª planta · Andorra la Vella · +376 695 038 · oficina@artwellness.ad
  - Instagram @artwellness_sensations · LinkedIn
- Validar horario, mapa, sede Andorra.

### 4.9 Newsletter
- Texto: “Inspiración wellness en tu correo. Proyectos, ideas y novedades, sin saturar tu bandeja.”
- Herramienta/frecuencia pendiente.

### 4.10 Páginas legales / FAQ
- Crear `faq.html` y `privacidad.html` (contenidos legales pendientes de facilitar).

---

## 5. Pendientes y validaciones con cliente (del Word)
- Logos de clientes: permisos y alta calidad.
- Datos/fotos/permisos de proyectos destacados (años, promotores, planos, colaboradores…).
- Confirmar 8 fichas destacadas y qué otros proyectos solo van a galería.
- Confirmar textos de Tecnología/IA y ejemplos reales (sauna desde pistas, piscina al llegar, cubierta automática).
- Validar afirmaciones de sostenibilidad y certificaciones.
- Validar “Porexpur marca registrada”, pioneros SteamPool, hidrólisis salina en todas las piscinas.
- Validar showroom (visitas con cita, fotos), sede Andorra, Instagram Andorra.
- Definir herramienta de newsletter y formulario de contacto.
- Traducciones CA/EN/FR se harán más adelante (castellano es idioma maestro).
- Botón flotante WhatsApp: validar si se quiere y número.
- Páginas de la web actual que NO se mantienen como página propia: Parques acuáticos, Cabinas de infrarrojos, Caminos de sensaciones/Pediluvios, catálogo PDF 2020.

---

## 6. Archivos y recursos útiles

- `assets/aw.css` — sistema compartido (navbar, botones, footer, tipografías, variables).
- `assets/video/`:
  - `hero-indoor-pool-loop.mp4` → hero home.
  - `curtain-sauna-loop.mp4` → escena “Ningún proyecto se parece a otro”.
  - `hero-spout-ripples-loop.mp4` → sección piscinas home.
- `assets/img/showroom.jpg` — copia de `showroom.jpeg` (raíz).
- `assets/img/textures/stone-grey-cartago.jpg` y `wood-teak.jpg` — texturas CC0 Poly Haven de las dos puertas.
- `Arxiu/` — vídeos originales sin editar (no referenciar directamente en la web).
- `cabra_artwellness/Brochure/AW_Digital_ESP_26.pdf` y `cabra_artwellness/Brand/Manual_Artwellness.pdf` — materiales de marca y brochure.
- `OnlineWebFonts_COM_...`, `Sabon LT Std/` — descargas de fuentes de prueba; no usar en producción sin licencia.

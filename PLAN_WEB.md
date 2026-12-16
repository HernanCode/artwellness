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

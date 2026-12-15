# ArtWellness · Notas de proyecto y plan de trabajo

> Documento de referencia rápida para futuras sesiones.
> Fuente de contenidos: `cabra_artwellness/ArtWellness_Continguts_Web_sense_Gowwing.docx`

---

## 1. Estado actual

### Páginas existentes
- `index.html` — **Home terminada** (pendiente un retoque pequeño que indicará el usuario).
- `proyectos.html` — existe versión antigua; falta adaptarla al nuevo planteamiento (listado + filtros + fichas).
- `piscinas.html` — existe versión antigua; falta adaptarla al nuevo contenido.
- `nosotros.html` — existe versión antigua; falta adaptarla al nuevo contenido.
- `llop-gris.html` — ficha antigua del proyecto Llop Gris.

### Páginas enlazadas pero que aún NO existen (hay que crearlas)
- `que-hacemos.html`
- `espacios-wellness.html` + subpáginas:
  - `espacios-wellness/saunas-a-medida.html`
  - `espacios-wellness/banos-de-vapor.html`
  - `espacios-wellness/steampool.html`
  - `espacios-wellness/cabinas-de-sal.html`
  - `espacios-wellness/duchas-sensoriales.html`
  - `espacios-wellness/fuentes-de-hielo.html`
  - `espacios-wellness/tumbonas-termicas.html`
  - `espacios-wellness/cabinas-tratamiento.html`
- `tecnologia.html`
- `profesionales.html`
- `contacto.html`
- Páginas SEO de filtros de proyectos:
  - Hoteles y resorts
  - Thalassos y balnearios
  - Clubs deportivos
  - Residencial
- Páginas legales / pie: `faq.html`, `privacidad.html`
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
- Añadir bloques que faltan en la home:
  - **Tecnología e IA**: “Tu spa te espera listo” + storytelling + CTA “Tecnología e IA” → `/tecnologia`.
  - **Sostenibilidad**: “Bienestar que respeta el entorno” + CTA → `/nosotros#sostenibilidad`.
  - **Opiniones de clientes**: “Lo que dicen quienes ya lo viven”.
  - **Cifras**: +20 años, +5.000 proyectos, (pendiente países).
  - Revisar textos de bloques existentes con la versión del documento (hero subtítulo, manifiesto con “…aunque nadie lo haya hecho antes”, puertas, etc.).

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

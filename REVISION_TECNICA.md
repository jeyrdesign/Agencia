# JEYR DESIGN — Auditoría técnica y optimización de carga

## Base revisada
- Archivo de origen: `JEYR_DESIGN_PORTAFOLIO_CARDS_UNIFORMES.zip`.
- Se conservaron los archivos, estructura, estilos, configuración Firebase/Cloudinary y funciones existentes.
- No se cambiaron textos, componentes visuales, enlaces, reglas de acceso ni datos de configuración.

## Cambio aplicado
- En `assets/js/site.js`, las consultas de portafolio, videos, paquetes, marcas y configuración pública siguen iniciándose en paralelo.
- La página principal ahora renderiza las categorías del portafolio en cuanto llegan los proyectos y videos publicados, sin esperar a que termine la consulta de paquetes.
- Cuando llega la consulta de paquetes, se vuelve a renderizar la sección para aplicar la miniatura personalizada de Comunicación digital, si está configurada.
- El registro de visita continúa ejecutándose sin bloquear la carga de contenido.
- El cambio reduce la espera percibida del primer render cuando la consulta de paquetes tarda más que las consultas del portafolio y videos. No se atribuye un porcentaje de mejora sin medición real.

## Riesgos y observaciones detectados
- La carga inicial del sitio depende de Firestore; si las consultas públicas fallan, las funciones actuales muestran estados vacíos o avisos según cada módulo.
- `admin/js/admin.js` consulta hasta 5.000 eventos analíticos en determinadas vistas. Si el volumen crece, esa pantalla puede tardar y consumir lecturas; no se modificó porque afecta al alcance de los informes y requiere definir una estrategia de paginación/retención.
- `assets/js/gallery.js` carga hasta 100 documentos publicados de portafolio y 100 videos en el listado completo. Si el contenido crece, convendrá implementar paginación o carga incremental sin cambiar los filtros ni la navegación.
- Las estadísticas de gestión digital y las galerías requieren consultas a Firestore; su velocidad final depende de red, índices, reglas y volumen real.
- Los recursos de Cloudinary ya reciben transformaciones de formato/calidad/ancho en el frontend. No se alteraron las transformaciones para evitar cambios de nitidez o encuadre.
- `motion.js` usa IntersectionObserver y respeta `prefers-reduced-motion`; se mantuvo intacto para no alterar las animaciones aprobadas.

## Comprobaciones realizadas en esta entrega
- Integridad del ZIP original antes de editar.
- Sintaxis JavaScript de todos los archivos con `node --check`.
- Parseo de todos los HTML con `HTMLParser`.
- Revisión estática de consultas Firestore, observadores, eventos y referencias a recursos.
- Después del cambio se volverán a ejecutar las validaciones de sintaxis, HTML y referencias locales, y se comprobará la integridad del ZIP final.

## Límites
- No se ejecutó una sesión real en el dominio publicado ni una prueba visual de navegador.
- No se realizaron escrituras/lecturas reales contra Firebase ni subidas reales a Cloudinary.
- No se midieron métricas Lighthouse, Web Vitals ni tiempos desde distintas redes/dispositivos.
- Por tanto, esta entrega incluye una optimización de código comprobada estáticamente, pero no afirma una mejora porcentual ni certifica el comportamiento de producción.


## Actualización: enlaces en marcas colaboradoras
- Se reutilizó el campo existente `url` del formulario Admin → Marcas.
- Se valida que los enlaces no vacíos sean URLs HTTPS antes de guardar.
- En la página principal, las marcas con URL válida se renderizan como enlaces externos en pestaña nueva con `rel="noopener noreferrer"`; las marcas sin URL siguen como tarjetas normales.
- Se aplica una validación adicional al renderizar datos recuperados de Firestore.
- No se modificaron el orden manual, la consulta de marcas, las reglas de Firestore ni el diseño de las tarjetas.


## Corrección funcional: navegación y separación de categorías (2026-11-30)
- Las cuatro tarjetas de «02 / LO QUE HACEMOS» ahora abren directamente su página de paquetes correspondiente; el clic en «Explorar paquetes» conserva el mismo destino.
- Las cuatro tarjetas de «03 / TRABAJO SELECCIONADO» se mantienen como acceso al portafolio por categoría.
- La cuarta tarjeta del portafolio se identifica como «Gestión de marca» y usa el filtro independiente `gestion-marca`.
- El formulario de administración permite asignar la categoría exacta «Gestión de marca» a proyectos y videos.
- Los filtros de las tarjetas de categorías se basan en el campo Categoría guardado, no en coincidencias del título o descripción. «Gestión de marca» no se incorpora a «Diseño gráfico & branding».
- Se conserva sin cambios `assets/img/favicon.svg` y las referencias existentes al favicon.


## Actualización: tarjetas 4:5, carruseles y marcas de gestión de redes (2026-11-30)
**Archivos modificados:** `galeria.html`, `assets/js/gallery.js`, `admin/js/admin.js`, `admin/css/admin.css`, `README.md` y este documento. Favicon, logotipo, holograma, `index.html`, `style.css`, `site.js` y `motion.js` no se tocaron.

**Tarjetas 4:5.** El CSS de `galeria.html` acumulaba cinco bloques de reglas contradictorias (4:3, 5:4, `auto`, `cover`/`contain`, `!important`). Se reemplazaron por un único bloque con marco 4:5, `object-fit: contain` y `object-position: center` para `.gallery-photo` y `.full-project`, con ajustes para tablet y móvil. La parte de la tarjeta con título/descripción mantiene una altura fija para que todas las tarjetas sean idénticas.

**Carrusel.** Campos nuevos `publicationType` y `carouselImages` (compatibles con registros antiguos). Visor accesible con foco atrapado, teclado, deslizamiento táctil y precarga de las fotos contiguas.

**Gestión de redes.** Causa: `gestion-digital.html` (marcas en `socialBrands`) quedó sin ningún enlace ni panel desde el portafolio; la tarjeta/filtro del portafolio solo leía la colección `portfolio`, por lo que mostraba una ventana vacía aunque las marcas existieran. Se añadió la lectura de `socialBrands` en `galeria.html` para los filtros «Gestión de marca» y «Comunicación digital».

**Defectos previos corregidos porque afectaban directamente a estas funciones:**
1. `body.page-enter` usaba `animation-fill-mode: both`, que dejaba un `transform` permanente en `<body>` y hacía que los visores `position:fixed` (incluido el visor de fotos que ya existía) se anclaran al documento y no a la pantalla. En `galeria.html` ahora usa `backwards`.
2. En el administrador de Gestión digital, el separador de «Nombres que se mostrarán en la página» estaba mal escapado (`/\\r?\\n/`), por lo que solo la primera imagen recibía el título escrito y el resto quedaba como «Fotografía N». Ahora separa por líneas reales.

**Validaciones ejecutadas (Chromium headless, Firebase y Cloudinary simulados, 102 comprobaciones):** proporción 4:5 y `contain` en escritorio (1280), tablet (768) y móvil (390) en portafolio general, galería individual y galería filtrada; carruseles como una sola tarjeta; visor (abrir, avanzar, retroceder, vuelta, teclado, deslizamiento, cerrar, sin mezcla entre carruseles, móvil); marcas por categoría sin mezclas; admin (selector, previsualizar, quitar, reordenar, guardar como una sola publicación, rechazo de 1 foto, editar, proyecto antiguo intacto); inicio y tarjetas «Lo que hacemos» sin cambios; `node --check` de todos los JS; parseo de HTML y referencias locales.

**Límites:** no se probó contra el Firebase/Cloudinary reales ni en el dominio publicado, ni en navegadores distintos de Chromium (Safari/iOS y Firefox sin probar); el deslizamiento táctil se probó con eventos sintéticos, no en un dispositivo físico.


## Ajuste de visualización de Reels en Gestión digital (2026-12-01)
- Los Reels de Instagram se muestran en un marco vertical 9:16.
- Se añadió `hidecaption=true` y un recorte controlado del iframe para intentar ocultar el encabezado de perfil y la zona inferior de la publicación, conservando el área del vídeo y el botón de reproducción.
- El recorte se ajusta en móvil y escritorio.
- Instagram controla el HTML interno del iframe; por ello, la posición exacta del perfil, el reproductor y los elementos inferiores puede variar según cambios de Instagram. No se puede garantizar la eliminación absoluta de esos elementos en todas las publicaciones.
- El holograma (`assets/img/hero-hologram.svg`) se conserva intacto en esta entrega. La sustitución por la fotografía real queda pendiente de recibir la imagen que se utilizará.
- No se modificaron datos, reglas Firebase, configuración Cloudinary ni otras funciones del sitio.

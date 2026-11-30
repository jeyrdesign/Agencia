# JEYR DESIGN

Paquete completo actualizado para publicar en la raíz del repositorio.

## Publicación
1. Descomprime el ZIP.
2. Sube todos los archivos y carpetas a la raíz del repositorio, reemplazando los archivos anteriores.
3. Conserva `CNAME` y `firebase/firestore.rules`.
4. No elimines ni recrees el proyecto Firebase, usuarios administradores, documentos o colecciones de Firestore.
5. Espera a que GitHub Pages termine el despliegue y revisa el sitio en escritorio y móvil.

## Portafolio
- `index.html`: página principal con selección de proyectos y acceso al portafolio completo.
- `galeria.html`: portafolio completo con filtros; `galeria.html?id=ID` abre una galería individual.

## Rendimiento y movimiento
Los logotipos de marcas usan versiones optimizadas de Cloudinary y carga priorizada/diferida. Las animaciones de entrada se repiten al entrar y salir del área visible al desplazarse en ambas direcciones; los usuarios con movimiento reducido no reciben animaciones de desplazamiento.

Consulta `REVISION_TECNICA.md` para conocer las comprobaciones y sus límites.

## Gestión digital de marcas
- `gestion-digital.html` muestra marcas con gestión de redes y creación de contenidos.
- El panel `Administración > Gestión digital` permite registrar estadísticas manuales, evolución mensual, enlaces a Reels/YouTube y fotos/diseños en Cloudinary.
- Debe publicarse la regla `socialBrands` de `firebase/firestore.rules` en Firebase Console para permitir lectura pública de marcas publicadas y escritura exclusiva del administrador.
- Los precios públicos se leen de la colección `packages`; administra nombre, categoría, precio y estado de publicación desde `Administración > Servicios y paquetes`.
- Para mantener uniformes las tarjetas de categorías del inicio, puedes subir una miniatura personalizada desde la edición de un video de YouTube (Producción audiovisual) o desde un paquete de «Gestión de redes + creación de contenidos»; activa la casilla para usarla en la categoría inicial. Las imágenes se guardan en Cloudinary y no reemplazan ni modifican el contenido del portafolio.


## Paso obligatorio de Firebase para Gestión digital
Después de subir el código, abre Firebase Console → Firestore Database → Rules, incorpora la regla `match /socialBrands/{id}` que aparece en `firebase/firestore.rules` y pulsa **Publish**. No recrees el proyecto, no borres las colecciones actuales ni cambies el usuario administrador. Sin publicar esa regla, la nueva página de gestión digital no podrá leer las marcas y el administrador no podrá guardarlas.


### Presentación uniforme del portafolio
- Todas las tarjetas de fotografía (portafolio general, galerías filtradas y galería de cada proyecto) usan un marco vertical **4:5** (ancho:alto) definido en un único bloque de `galeria.html`.
- Las fotografías se muestran completas, centradas y con `object-fit: contain`: no se recortan ni se estiran. Verticales, cuadradas y horizontales quedan centradas dentro del mismo marco; el espacio sobrante usa el fondo oscuro del sitio.


## Orden manual de marcas colaboradoras
En el panel `Admin → Marcas`, utiliza las flechas ↑ y ↓ de cada marca para cambiar su posición. El orden se guarda en Firestore mediante el campo `orderIndex` y se refleja en la sección de marcas de la página principal. Las marcas existentes que todavía no tengan este campo conservan su orden previo hasta que se realice el primer movimiento.


## Enlaces en marcas colaboradoras
- En Admin → Marcas, el campo «Enlace» acepta una URL HTTPS opcional.
- Si la marca tiene enlace, su tarjeta/logotipo en la página principal abre ese destino en una pestaña nueva.
- Las marcas sin enlace continúan mostrándose como tarjetas no clicables.
- El enlace se valida al guardar y se vuelve a validar al renderizar para evitar protocolos inseguros.


## Publicaciones tipo carrusel
- En `Administración > Portafolio`, al crear o editar un proyecto se elige **Fotografía individual** (comportamiento de siempre: portada + galería) o **Carrusel de fotografías**.
- En modo carrusel se pueden agregar fotos en varias tandas (máx. 20, mínimo 2), previsualizarlas, retirarlas y reordenarlas con ↑ ↓ antes de guardar. La primera foto es la portada de la tarjeta.
- Se guarda **un solo documento** en `portfolio` con los campos nuevos `publicationType: "carousel"` y `carouselImages: [{url,name,hash,...}]`. Los registros antiguos no tienen `publicationType` y siguen funcionando como proyectos normales. Cambiar un proyecto de tipo no borra los datos del otro tipo.
- En la web, el carrusel es una sola tarjeta 4:5 con un indicador discreto de varias fotos; al abrirla se muestra un visor con flechas, deslizamiento táctil, teclado (← → Esc), contador `1/N` y botón de cierre.
- No hace falta modificar `firebase/firestore.rules`.

## Marcas de Gestión de redes en el portafolio
- Las marcas de gestión de redes se guardan en la colección `socialBrands` (no en `portfolio`). Al abrir en el portafolio la categoría **Gestión de marca** o **Comunicación digital**, `galeria.html` muestra ahora esas marcas publicadas; cada una abre `gestion-digital.html?id=ID` con sus publicaciones y estadísticas.
- Las demás categorías (p. ej. Diseño gráfico/Branding) no muestran este panel ni se mezclan con estos registros.

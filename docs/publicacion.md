# Publicación de la web de Veltora Studio

La dirección principal es https://veltorastudio.pages.dev/. La versión de GitHub Pages se configura en https://veltorastudio.github.io/veltorastudio/.

## Enlaces de la empresa

Usa https://veltorastudio.pages.dev/ en los perfiles públicos y en Google Play. El enlace directo de la ficha es https://veltorastudio.pages.dev/juegos/evopuzzle/.

El archivo público de EvoPuzzle se mantiene en la raíz de la rama `main` y conserva su contenido y su número de revisión durante el traslado. Su URL es https://raw.githubusercontent.com/veltorastudio/veltorastudio/main/evopuzzle-commerce.json. Antes de publicar una actualización, verifica la respuesta y la compatibilidad con el juego instalado. No vuelvas a utilizar la ruta del repositorio anterior para otro proyecto.

## Publicación en Cloudflare Pages

Se utiliza exclusivamente este repositorio, `veltorastudio/veltorastudio`.

| Ajuste | Valor |
| --- | --- |
| Project name | `veltorastudio` |
| Production branch | `main` |
| Framework preset | `None` |
| Build command | `python scripts/build_cloudflare.py` |
| Build output directory | `dist` |
| Root directory | Raíz del repositorio (campo vacío) |

Conservar el proyecto existente de Cloudflare Pages y su dominio. Si el repositorio de origen cambia, revisar la conexión de Git en ese mismo proyecto y validar el despliegue. Comprobar la portada, los enlaces sociales, los enlaces de privacidad y el archivo de anuncios antes de retirar una versión anterior.

El constructor genera una carpeta `dist` independiente, con las rutas de recursos, enlaces, sitemap y privacidad adecuados para Cloudflare. Solo se incluyen documentos públicos y recursos del catálogo. Se conserva la configuración y el contenido de GitHub Pages en el repositorio. No se necesitan dependencias de terceros, otro repositorio ni comprar un dominio.

## Publicación en GitHub Pages

En Settings → Pages elegir **Deploy from a branch**, rama **main**, carpeta **/ (root)** y Save. El contenido está directamente en la raíz del repositorio. No hay que crear otra carpeta veltorastudio dentro. Las siguientes actualizaciones de main se publican con esa configuración. La existencia de los archivos en GitHub no acredita por sí sola que Pages esté activado.

`scripts/Configurar-Web-VeltoraStudio.ps1` es un bloque completo para Windows PowerShell 5.1 que descarga una copia local, verifica la identidad del repositorio, abre los ajustes si la web aún no está publicada y comprueba el marcador de la versión. No necesita Git, tokens ni contraseñas dentro del código. La elección inicial de la rama se realiza en el navegador del propietario.

## Estructura y mantenimiento

- `data/studio.json`: identidad, dirección, contacto y producto destacado.
- `data/catalog.json`: catálogo, estado real, capturas, soporte y enlaces legales de cada producto.
- `scripts/build_site.py`: generador sin dependencias, Python 3.9 o posterior.
- `assets/site.css`, `assets/site.js`: diseño responsive y búsqueda local.
- `assets/fonts/`: Oxanium, alojada localmente, con su licencia OFL.
- `juegos/`, `aplicaciones/`: catálogos y fichas.
- `contacto/`, `privacidad/`: directorio de soporte y políticas por producto, y privacidad de la web del estudio.

Para añadir un juego o una aplicación, añadir su registro al catálogo con slug único, categoría, imágenes, estado y políticas propias; después ejecutar `python scripts/build_site.py` y guardar también los HTML generados. Ninguna descarga, estado de publicación o política se inventa a partir de proyectos privados.

### Soporte y políticas por producto

El mismo registro genera los enlaces de su ficha y de **Soporte y políticas**. Indica `support_subject` y una política de privacidad. Añade eliminación de cuenta o datos, cancelación y reembolsos, y términos del servicio según las funciones que ofrezca el producto.

| Documento | URL externa HTTPS | Clave en `documents` | Ruta bajo la ficha |
| --- | --- | --- | --- |
| Privacidad | `privacy_url` | `privacy` | `privacidad/` |
| Cancelación y reembolsos | `cancellation_url` | `cancellation` | `cancelacion/` |
| Eliminar cuenta o datos | `deletion_url` | `deletion` | `eliminar-datos/` |
| Términos del Servicio | `terms_url` | `terms` | `terminos/` |

Elige una fuente por documento. Para alojarlo en el portal, añade en `documents` una lista de secciones con `title`, `paragraphs` y, si corresponde, `links` con `label` y `url` (HTTPS o un `mailto:` al correo del estudio). La página y su entrada en el sitemap se generan con el resto del sitio. La guía de cancelación de EvoPuzzle sirve como ejemplo.

EvoPuzzle está disponible en Google Play. El campo `store_url` del catálogo enlaza con la ficha de descarga. Aplicaciones muestra un estado vacío honesto hasta disponer de un lanzamiento. La web usa recursos locales, sin analítica, anuncios, formularios de recogida de datos ni librerías de terceros en ejecución. La búsqueda funciona en el navegador y el catálogo sigue siendo accesible sin JavaScript. Los efectos respetan la preferencia de movimiento reducido.

## AdMob y raíz del dominio

La dirección de comprobación es https://veltorastudio.pages.dev/app-ads.txt. El constructor de Cloudflare la incluye en la raíz de la publicación. La carpeta de referencia `infrastructure/domain-root/` no se publica en Cloudflare.

La política de EvoPuzzle se publica en `juegos/evopuzzle/privacidad/`, dentro del mismo dominio que su ficha. Su texto se mantiene en `documents.privacy` de `data/catalog.json` y se genera con el resto del portal y del sitemap. La página de eliminación se publica en `juegos/evopuzzle/eliminar-datos/` y su texto se mantiene en `documents.deletion`. Cada nuevo producto necesita sus propios textos legales.

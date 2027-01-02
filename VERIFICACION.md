# Verificación — Veltora Studio

La web oficial es https://veltorastudio.pages.dev/. El repositorio de la empresa es [veltorastudio/veltorastudio](https://github.com/veltorastudio/veltorastudio). Consulta la [guía de publicación](docs/publicacion.md) para obtener las direcciones actuales.

## Estado a 02/01/2027

Revisión hecha sobre `main` en el commit `476a216` y sobre las páginas públicas, sin entrar en ninguna cuenta.

### Productos

El catálogo tiene 18 productos. Los estados son los de `data/catalog.json`; solo el de EvoPuzzle se ha confirmado en Google Play.

| Estado | Juegos | Aplicaciones |
| --- | --- | --- |
| Publicado en Google Play | EvoPuzzle | Ninguna |
| En prueba cerrada, con grupo de testers | Ordena el Armario, Moonlit Bakery Tycoon, Tick Tock Workshop, Plug Alley | DevTestBridge, Fuel Notebook |
| En desarrollo | Tramelody, Barometown, Tide Lock, Fernlight, Rillfall, Knot Harbor | HoraXtra, Tickbraid, PotCanopy, Stockroom Count, Knock Tally |

La web dice «la prueba ya está abierta» en los productos en prueba. Se refiere a que ya se puede entrar: hay que unirse antes al grupo de testers. El tipo de prueba de cada uno solo se ve en Play Console.

### Comprobado desde fuera

| Qué | Resultado |
| --- | --- |
| Despliegue en Cloudflare Pages | Correcto para `476a216` (02/01/2027), según la comprobación de Cloudflare en GitHub. La web pública muestra los 18 productos. |
| GitHub Pages | Desplegado para el mismo commit y accesible. |
| `https://veltorastudio.pages.dev/app-ads.txt` | Accesible en la raíz, con la línea del editor `pub-1246957925783081`. `robots.txt` permite el rastreo. |
| `https://veltorastudio.github.io/app-ads.txt` | No accesible. No hace falta mientras Google Play enlace a `pages.dev`. |
| Ficha de EvoPuzzle en Google Play | Pública. La web del desarrollador es `https://veltorastudio.pages.dev/`. |
| Política de privacidad en la ficha de EvoPuzzle | **Desactualizada.** Enlaza a la copia de `chatgpt.site`, versión 2.0. La vigente es la 2.2, del 19/12/2026, en `https://veltorastudio.pages.dev/juegos/evopuzzle/privacidad/`. |
| Eliminación de datos de EvoPuzzle | Accesible, todavía en `chatgpt.site`. |
| Ficha de Ordena el Armario en Google Play | No accesible sin ser tester, como corresponde a una prueba cerrada. |
| Archivo de verificación de Google (`googled48a1d37f510747a.html`) | Accesible en GitHub Pages. No está en `pages.dev`: `build_cloudflare.py` no lo copia. |

### Pendientes

**Cloudflare**

- [x] Primer despliegue y dirección pública confirmados.
- [ ] Decidir si `build_cloudflare.py` debe copiar el archivo de verificación de Google. Hace falta si la propiedad de `pages.dev` se va a acreditar en Search Console con ese archivo.

**Google Play**

- [x] Web del desarrollador actualizada a `pages.dev`.
- [ ] Cambiar en Play Console la URL de privacidad de EvoPuzzle por la de `pages.dev`.
- [ ] Revisar en Play Console la URL de eliminación de datos de EvoPuzzle. Si se traslada la página al portal, cambiarla también allí.

**app-ads.txt en AdMob**

- [x] Archivo publicado en la raíz y web del desarrollador enlazada en la ficha.
- [ ] Confirmar el estado en AdMob, en Aplicaciones → app-ads.txt. Si no aparece verificado, pedir la comprobación; el rastreo puede tardar hasta 24 horas. Este estado no se ve desde fuera.

**OAuth de Google**

Nada de esto se puede comprobar desde fuera; sigue como pendiente desde la anotación del 07/11/2026.

- [ ] Acreditar en Search Console la propiedad del dominio que figure como página principal, con una cuenta propietaria o editora del proyecto de Google Cloud.
- [ ] Poner en la configuración de marca una página principal y una política de privacidad del mismo dominio; Google lo exige.
- [ ] Enviar la marca a verificación y publicarla. Cambiar esas URL obliga a repetir la verificación.

## Registro histórico

Lo que sigue son las anotaciones originales de octubre y noviembre de 2026. Describen el estado de aquel momento; el vigente es el de arriba.

26/10/2026. Repositorio de destino: el repositorio original con ID 1434680925. Fuente inicial: README en main, commit 2d19652a658d9cdbfd75eda1ef3835639026ab2d.

### Implementación

Portal estático en la raíz del repositorio, preparado para la ruta /veltorastudio/. Portada tecnológica/gamer, Juegos con búsqueda local, Aplicaciones, ficha de EvoPuzzle, Contacto y privacidad de la web. Datos en JSON y generador Python sin dependencias; fuentes e imágenes locales. Oxanium conserva su licencia OFL. Se respetan las preferencias de movimiento reducido.

EvoPuzzle figura en prueba cerrada y la sección de aplicaciones informa de que todavía no hay lanzamientos en el catálogo. No se inventan descargas, clientes, estadísticas ni productos publicados. Los botones de contacto abren el correo y no envían mensajes automáticamente.

### Comprobaciones

- Siete documentos HTML, con enlaces, imágenes, anclas, un H1 e identificadores únicos validados.
- JavaScript comprobado con node --check; sitemap XML válido; archivo app-ads.txt con el editor correcto.
- Script PowerShell completo: sintaxis comprobada con PowerShell 7.5.4/Linux; no ejecutado en Windows ni se han abierto ventanas del PC del usuario.
- Navegador de escritorio: portada, catálogo, búsqueda sin resultados y con mayúsculas/acentos, ficha, preguntas frecuentes y enlaces de soporte.
- Navegador en iframe de 390 px (contenido útil 375 px): portada, Aplicaciones y Contacto, sin desbordamiento horizontal.
- Iframe de 320 px (contenido útil 305 px): portada y Aplicaciones. Se reproduce y corrige un título demasiado ancho y se ajusta la navegación; scrollWidth igual a clientWidth tras la corrección.

### Publicación y límites

Al iniciar el trabajo, el nuevo repositorio contenía solo README y GitHub Pages devolvía 404. Tras subir el portal a main, la comprobación final del 26/10/2026 devuelve HTTP 200 en la URL original de GitHub Pages y confirma el marcador gamer-20261026-1. La página pública se abre y se verifica visualmente en el navegador. No ha sido necesario completar el inicio de sesión del navegador para esta comprobación pública.

El script scripts/Configurar-Web-VeltoraStudio.ps1 guarda una copia en el PC, comprueba la identidad del repositorio, abre Settings/Pages si hace falta y verifica el marcador del sitio. La elección inicial de main y / (root) se hace en la interfaz de GitHub. El script no modifica el juego ni requiere claves incrustadas.

El archivo de AdMob en la raíz del dominio devuelve 404 tras eliminar el repositorio anterior. El nuevo proyecto contiene app-ads.txt en su propia ruta y los dos archivos mínimos de infrastructure/domain-root/ para restaurar la raíz. No se presenta el archivo de proyecto como sustituto de la ruta original de `/app-ads.txt` en la raíz de GitHub Pages ni se afirma que AdMob esté verificado.

No se modifica EvoPuzzle, no se exporta un AAB y no se prueba Android en esta tarea de web.

### Preparación de Cloudflare Pages — 26/10/2026

Se mantiene exclusivamente el repositorio original con ID 1434680925. El usuario ha conectado ese repositorio en Cloudflare y ha llegado a la configuración de publicación; todavía no se ha observado un despliegue terminado.

Nuevo constructor: `python scripts/build_cloudflare.py`, salida `dist`, web prevista `https://veltorastudio.pages.dev/`. Genera el catálogo en la raíz, copia solo recursos públicos y selecciona la información de privacidad del proveedor. La configuración JSON y los HTML de GitHub Pages permanecen iguales al ejecutar su constructor habitual.

Comprobaciones locales: ejecución de ambos constructores, siete HTML con un H1 e identificadores únicos, 151 enlaces/recursos/anclas resueltos, fuente de CSS, sitemap XML, robots, privacidad de Cloudflare y contenido de app-ads.txt. La salida excluye scripts, datos de configuración e historial Git. PowerShell actualizado para comprobar Cloudflare sin crear repositorios; no ejecutado en Windows.

Pendiente: Save and Deploy en la cuenta de Cloudflare del usuario, confirmar la dirección pública, actualizar la web del desarrollador en Google Play y solicitar la comprobación en AdMob. No se afirma que Google haya verificado el archivo.

### Política de EvoPuzzle y marca OAuth — 07/11/2026

La política de privacidad específica de EvoPuzzle se incorpora al catálogo y se publica bajo `juegos/evopuzzle/privacidad/`, en el mismo dominio que la página principal del juego. Se preservan los trece apartados del texto que estaba publicado; la referencia al alojamiento de esta copia cambia a GitHub Pages y se añade el enlace de privacidad del proveedor. La página de eliminación existente conserva su dirección.

Se actualizan los enlaces de la ficha, contacto y directorio de privacidad, además de los sitemaps XML y de texto. Se comprueban la conservación de todos los párrafos, los enlaces locales, la URL canónica y la regeneración del portal. El archivo de verificación de Google y el resto de los recursos del repositorio se conservan.

El estado de producción de OAuth, la propiedad acreditada en Search Console y la verificación de marca son comprobaciones distintas. Quedan pendientes la acreditación de la propiedad de la web con una cuenta propietaria o editora del proyecto Google Cloud, el cambio de la URL de privacidad en su configuración y la nueva revisión por Google. Esta modificación web no abre las cuentas del piloto de la Raspberry.

# JARVIS Weather Station

Proyecto de estación meteorológica basada en ESP32.

## Publicación web

La publicación se realiza automáticamente con GitHub Actions y GitHub Pages. El origen de Pages debe estar configurado como GitHub Actions en Settings → Pages. El flujo intenta habilitar GitHub Pages y publica el contenido del archivo:

`jarvis-weather-station-vista-previa.zip`

El ZIP debe estar en la raíz del repositorio. El flujo lo extrae, verifica que encuentre `index.html` y publica los archivos del sitio como contenido estático.

Dirección prevista: https://lolo-gltm.github.io/jarvis-weather-station/

## Actualizar la web

Reemplazá el ZIP de la raíz por una nueva versión con el mismo nombre y guardá el cambio. GitHub Actions volverá a publicar la página.

## Estado del hardware

La web puede abrirse antes de conectar el ESP32. Las mediciones físicas solo estarán disponibles después de configurar y conectar la placa y sus sensores. Los valores de servicios meteorológicos externos deben distinguirse de las lecturas de los sensores locales.

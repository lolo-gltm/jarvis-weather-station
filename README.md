# JARVIS Weather Station

Proyecto de estación meteorológica basada en ESP32.

## Publicación web

La web se publica mediante GitHub Actions y GitHub Pages. El flujo de publicación espera un archivo llamado:

`jarvis-weather-station-vista-previa.zip`

Debe subirse a la raíz del repositorio. El flujo extrae el ZIP, comprueba que exista `index.html` y publica los archivos estáticos. No necesita instalar Node.js ni Vite para servir la web.

Una vez desplegado, el sitio estará disponible en:

https://lolo-gltm.github.io/jarvis-weather-station/

## Actualizar la web

Para publicar una nueva versión, reemplazá el ZIP de la raíz por el nuevo paquete con el mismo nombre. El siguiente commit ejecutará nuevamente la publicación.

## Importante sobre el hardware

La página puede abrirse aunque el ESP32 todavía no esté conectado. Las mediciones físicas solo estarán disponibles cuando se configure y conecte la placa y sus sensores. No se deben interpretar datos de demostración o de servicios externos como lecturas reales de la estación.

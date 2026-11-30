# ❄️ Estudio Copo de Nieve

Aplicación web **100 % estática** (un solo archivo `index.html`, sin backend, sin Node.js en producción, sin API keys, sin login) para escribir novelas siguiendo los **10 pasos del Método Copo de Nieve** (Snowflake Method, Randy Ingermanson), con ayuda de IA integrada que funciona sola al pulsar los botones.

## ✨ Qué incluye

- **Los 10 pasos completos**: premisa (1 frase) → párrafo (5 oraciones) → fichas de personajes → sinopsis de 5 párrafos → arco por personaje → sinopsis larga (3 actos) → biblia de personajes → tabla de escenas reordenable → borradores de escenas → manuscrito final en prosa.
- **IA automática**: botones `✨` en cada paso. Llaman directamente a `https://text.pollinations.ai/` desde el navegador (CORS compatible), con reintento automático con `mistral` si `openai` falla o tarda más de 30 s, y aviso amigable con botón **🔄 Reintentar**.
- **Guardado automático** en `localStorage` (clave `snowflake_novel_studio_v1`): cierras y sigues donde dejaste.
- **Temas**: oscuro elegante por defecto + botón ☀️/🌙 para el claro.
- **Gestión 100 % local**: Exportar proyecto (.json), Importar proyecto (.json) para pasar la novela entre PC y móvil sin nube, y Descargar Novela (.md / .txt).
- **Responsive**: funciona en móvil, tablet y escritorio.

## 🚀 Publicación en este repositorio

- **Código fuente (rama `main`):** `ESTUDIO-COPO-DE-NIEVE/index.html` — este archivo.
- **Versión publicada:** https://sebasm2kuy.github.io/novela/copo-de-nieve/ (rama `gh-pages`, carpeta `copo-de-nieve/`, publicada de forma aditiva sin tocar el sitio existente).
- Para publicar una actualización: copia el nuevo `index.html` a `copo-de-nieve/` en la rama `gh-pages` y el Pages se reconstruye solo. Si algún día quieres que la app sea la página principal del sitio, mueve el archivo como `index.html` en la raíz de `gh-pages`.

## 🛠️ Desarrollo

No hay build: edita `index.html` y recarga. El único JS/CSS está embebido en el propio archivo.

## 🔒 Privacidad

Sin cuentas ni servidores: todo vive en tu navegador. Las peticiones de IA van directas al servicio público `text.pollinations.ai` (sin claves). Tus novelas nunca salen de tu dispositivo salvo el texto que la propia IA necesita para generarse.

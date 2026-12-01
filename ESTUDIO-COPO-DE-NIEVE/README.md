# ❄️ Estudio Copo de Nieve

Aplicación web **100 % estática** (un solo archivo `index.html`, sin backend, sin Node.js en producción, sin API keys por defecto, sin login) para escribir novelas siguiendo los **10 pasos del Método Copo de Nieve** (Snowflake Method, Randy Ingermanson), con ayuda de IA integrada que funciona sola al pulsar los botones.

## ✨ Qué incluye

- **Los 10 pasos completos**: premisa (1 frase) → párrafo (5 oraciones) → fichas de personajes → sinopsis de 5 párrafos → arco por personaje → sinopsis larga (3 actos) → biblia de personajes → tabla de escenas reordenable → borradores de escenas → manuscrito final en prosa.
- **IA automática con reintentos**: botones `✨` en cada paso. Llaman al endpoint gratuito `text.pollinations.ai/openai` (compatible OpenAI, funciona sin clave) desde el navegador, con cadena de reintentos automática (POST /openai → pausa 8 s → POST /openai → GET simple de respaldo) y aviso claro si el servicio falla.
- **🟢 Estado del servicio**: un indicador junto al botón ⚙️ IA muestra si el servicio gratuito está disponible (🟢), saturado (🟡) o sin conexión (🔴).
- **⚙️ IA configurable (opcional)**: si el servicio gratuito no responde, pega en ⚙️ IA una clave gratuita de Groq (recomendado, sin tarjeta: console.groq.com/keys), OpenRouter (openrouter.ai/keys) o Pollinations (enter.pollinations.ai). La clave se guarda solo en tu navegador y la app funciona igual sin ella.
- **Guardado automático** en `localStorage` (clave `snowflake_novel_studio_v1`): cierras y sigues donde dejaste.
- **Temas**: oscuro elegante por defecto + botón ☀️/🌙 para el claro.
- **Gestión 100 % local**: Exportar proyecto (.json), Importar proyecto (.json) para pasar la novela entre PC y móvil sin nube, y Descargar Novela (.md / .txt).
- **Responsive**: funciona en móvil, tablet y escritorio.

## 🌐 Publicación en este repositorio

- **App (portada):** https://sebasm2kuy.github.io/novela/ — raíz de la rama `gh-pages`.
- **Copia:** https://sebasm2kuy.github.io/novela/copo-de-nieve/
- **App anterior «Estudio de Novela»:** https://sebasm2kuy.github.io/novela/estudio-anterior/ (conservada sin cambios; sus assets siguen en la raíz de `gh-pages`).
- **Código fuente:** rama `main`, carpeta `ESTUDIO-COPO-DE-NIEVE/`.
- Para publicar una actualización: copia el nuevo `index.html` a la **raíz de `gh-pages`** (y a `copo-de-nieve/` si quieres mantener la copia) y el Pages se reconstruye solo.

## 🛠️ Desarrollo

No hay build: edita `index.html` y recarga. El único JS/CSS está embebido en el propio archivo.

## 🔒 Privacidad

Sin cuentas ni servidores propios: todo vive en tu navegador. Por defecto las peticiones de IA van directas al servicio público `text.pollinations.ai` (sin claves). Si añades tu propia clave en ⚙️ IA, se guarda solo en tu navegador y se usa únicamente para llamar al proveedor que elijas (Groq, OpenRouter o Pollinations).

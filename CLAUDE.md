# Instrucciones para Claude: Catálogo IA

## Antes de terminar (obligatorio, para cualquier IA)

No des la tarea por acabada ni te despidas hasta haber hecho esto, aunque la herramienta que uses no guarde nada sola:

1. **Actualiza `docs/CONTINUAR.md`**: qué se ha hecho, cómo queda, siguiente paso y preguntas abiertas (sustituye el contenido, no lo alargues) y pon la fecha de hoy en «Última actualización».
2. **Guarda todo en el repositorio**: `git add -A`, `git commit` con un mensaje claro en español y `git push` a la rama `main`. Lo que solo está en tu conversación o en tu carpeta se pierde.
3. **Comprueba que ha subido**: `git status` debe decir que no queda nada pendiente y que está al día con `origin/main`. Si el `push` falla, no lo ignores: díselo a la persona responsable con palabras sencillas.
4. **Díselo a la persona responsable** en una o dos frases: qué has guardado y dónde.

Si no puedes ejecutar comandos (por ejemplo, en un chat sin acceso al repositorio), escribe al final el texto completo y actualizado de `docs/CONTINUAR.md` y pide que lo guarde en el repositorio y lo suba a GitHub.

## Sincronización con GitHub (obligatorio)

Este repositorio (`catalogo-ia`) se usa desde dos sitios: Claude Code y Claude (claude.ai). GitHub es la versión original y cada sitio trabaja sobre su propia copia.

- **Al empezar**, antes de tocar ningún archivo, descarga la última versión: `git pull --rebase --autostash`.
- **Al terminar cada tarea**, guarda los cambios y súbelos: `git add -A`, `git commit` con un mensaje claro en español y `git push`.
- **Lleva siempre los cambios a `main`**, que es la versión oficial. Si la sesión trabaja en una rama propia (por ejemplo `ccr-…` o `claude/…`), al terminar fusiona esa rama en `main` y súbela. Si no tienes permiso para hacerlo, avisa a la persona responsable con una frase sencilla: «los cambios están en la rama X; pulsa Fusionar en GitHub para pasarlos a la versión oficial».
- Si al descargar o subir aparece un conflicto, no lo resuelvas a ciegas: explícale a la persona responsable qué ha pasado en palabras sencillas y pregúntale qué versión quiere conservar.

En Claude Code esto ya lo hacen los hooks de `.claude/settings.json`, que se ejecutan automáticamente. Esta instrucción sirve de respaldo y para cuando se trabaja desde claude.ai.

## Documento de continuación (obligatorio)

El estado del proyecto y lo que falta por hacer están en **`docs/CONTINUAR.md`**. Sirve para que cualquier persona o IA (Claude, Gemini, ChatGPT u otra) pueda seguir sin preguntar nada.

- **Al empezar**, léelo y mira con `git log` si ha cambiado algo desde su fecha de «Última actualización».
- **Al terminar la sesión**, actualízalo: sustitúyelo por el estado real (qué se hizo, cómo queda, siguiente paso y preguntas abiertas) en vez de añadir debajo. En Claude Code, la skill `traspaso` lo hace.
- Los hooks de `.claude/settings.json` solo guardan y suben los cambios a GitHub; **no escriben este documento**. Actualizarlo forma parte de terminar la tarea.
- No escribas en él claves, contraseñas ni datos personales.

## Sobre el proyecto

Catálogo público de herramientas de IA (`catalogo_ia.json`), que consultan los programas de escritorio para ofrecer herramientas nuevas. Cada herramienta lleva `id` (empieza por `web-`), `nombre`, `url`, `categoria`, `descripcion`, `gratis` y `alias`. Al cambiar la lista, actualiza el campo `version` con la fecha del día.

- **Este repositorio es público.** No escribas aquí datos personales, nombres de clientes, correos, claves ni nada que no deba verse.
- Solo herramientas con cuenta gratuita.
- El guardado automático hace `git add -A`: no dejes archivos sueltos en la carpeta.

## Forma de trabajar

- Responde y escribe los mensajes de commit en español.
- la persona responsable no es programadora: explica los términos técnicos (commit, push, rama, conflicto…) con palabras sencillas cuando aparezcan.

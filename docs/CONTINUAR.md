# Cómo continuar este proyecto

**Última actualización:** 21/12/2026 (documento creado en la revisión general de continuidad de todos los repositorios; el estado se ha reconstruido a partir del repositorio y de las sesiones anteriores).

Este documento sirve para seguir el trabajo desde cualquier IA o persona. Al terminar cada sesión hay que **sustituirlo** por el estado real (no añadir debajo). Lo que no se ha podido comprobar está marcado como «sin comprobar».

## Qué es

Catálogo público de herramientas de IA en formato JSON. Lo consultan los programas de escritorio (opción «Buscar herramientas nuevas») para ofrecer herramientas.

## Estado actual

- `catalogo_ia.json` tiene el campo `version` (fecha) y la lista `herramientas`, cada una con `id`, `nombre`, `url`, `categoria`, `descripcion`, `gratis` y `alias`.
- Los identificadores empiezan por `web-`.
- Según sesiones anteriores hay una tarea programada semanal que lo actualiza; dónde está configurada no se ha comprobado.

## Dónde está cada cosa

- `catalogo_ia.json`: el catálogo.
- `README.md`: explicación breve.

## Cómo probarlo

Comprobar que el JSON es válido (por ejemplo `python3 -m json.tool catalogo_ia.json`) y que cada herramienta tiene los campos de arriba.

## Siguiente paso

Mantener la lista al día: añadir herramientas nuevas y cambiar `version` a la fecha del día.

## Pendientes y preguntas abiertas

Comprobar dónde está la tarea semanal y si sigue funcionando (sin comprobar). Falta añadirlo a la lista de repositorios del sincronizador del ordenador de su responsable.

## Cuidado con

- **Repositorio público:** no escribir aquí datos personales, nombres de clientes, correos ni claves.
- Solo herramientas con cuenta gratuita.
- El guardado automático hace `git add -A`: no dejar archivos sueltos en esta carpeta.

## Para empezar la próxima sesión

1. `git pull --rebase --autostash` para tener la última versión.
2. Lee este documento y `CLAUDE.md`.
3. Mira `git log --oneline -10`: si hay cambios posteriores a la fecha de arriba, el estado puede haber avanzado.
4. Al terminar, actualiza este documento y sube todo a `main`.

# Instrucciones para cualquier IA

Este repositorio es público. Este archivo es para ChatGPT (Codex), Copilot, Cursor, Antigravity y cualquier otra IA o herramienta de programación. Claude lee `CLAUDE.md` y Gemini lee `GEMINI.md`, pero el contenido es el mismo.

## Antes de empezar

1. Lee `CLAUDE.md` de esta misma carpeta, si existe: tiene qué es el proyecto, cómo se prueba y sus reglas propias. Aplícalas aunque no seas Claude.
2. Lee `docs/CONTINUAR.md`: el estado actual y el siguiente paso.
3. Descarga la última versión: `git pull --rebase --autostash`.

## Reglas comunes a todos los repositorios

- **Responde y escribe los mensajes de commit en español**, sin mezclar inglés.
- **La persona responsable no es programadora.** Explica los términos técnicos (commit, push, rama, conflicto…) con palabras sencillas cuando aparezcan.
- **Sincronización con GitHub.** GitHub es la versión original. Al empezar, descarga la última versión con `git pull --rebase --autostash`. Al terminar, guarda y sube los cambios: `git add -A`, `git commit` con un mensaje claro en español y `git push`.
- **Lleva siempre los cambios a `main`**, que es la versión oficial. Si trabajas en una rama propia, fusiónala en `main` y súbela. Si no puedes, avisa a la persona responsable con una frase sencilla: «los cambios están en la rama X; pulsa Fusionar en GitHub para pasarlos a la versión oficial».
- **Si aparece un conflicto**, no lo resuelvas a ciegas. Explícale a la persona responsable qué ha pasado y pregúntale qué versión quiere conservar.
- **No subas secretos.** Nunca escribas claves, contraseñas ni tokens en el código ni en los archivos. Viven en las variables del proyecto (Cloudflare, Supabase u otros) o en un archivo `.env` que no se sube.
- **Pantallas y textos para clientes o definitivos:** enseña primero la propuesta y espera a que la persona responsable decida qué se aplica.

## Continuación del trabajo

- **Al empezar**, lee `docs/CONTINUAR.md`: tiene el estado actual, el siguiente paso y las preguntas abiertas.
- **Al terminar**, actualiza ese documento con lo que has hecho y lo que queda (sustitúyelo, no lo alargues), y súbelo junto con el resto de cambios.
- **Este repositorio es público:** no escribas aquí datos personales, claves ni nada que no deba verse.

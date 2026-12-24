---
title: "Lección 2 - Añadir puntuaciones con estrellas: una mejora rápida"
description: "Usa Copilot CLI para hacer un pequeño cambio en las tarjetas de juegos, revísalo en el navegador reenviado y combínalo como tu primera pull request."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Ya has instalado Copilot CLI y probado una conversación. Ahora harás tu primer cambio en el proyecto. Será pequeño: los juegos ya tienen una puntuación con estrellas en sus datos, pero las tarjetas de la página de inicio todavía no la muestran. Pide al agente que la añada, revisa el cambio y combínalo como tu primera pull request.

En esta lección vas a:

- iniciar una conversación de Copilot centrada en una rama de funcionalidad;
- pedir al agente que haga un pequeño cambio;
- revisar el cambio con `/diff`;
- ejecutar la aplicación y comprobar el cambio en un navegador reenviado;
- abrir y combinar tu primera pull request.

## Escenario

Cada juego de Tailspin Toys puede tener una puntuación con estrellas, que ya aparece en la página de detalles. Sin embargo, las tarjetas de la página de inicio solo muestran el título, la categoría, la editorial y la descripción. Como ejercicio inicial, pedirás al agente que muestre en cada tarjeta la puntuación existente. Es un cambio pequeño y acotado, ideal para tu primera sesión.

## Estructura de una conversación

Una **conversación** es el espacio donde trabajas con Copilot CLI en una tarea. A diferencia de la aplicación Copilot, una conversación normal de CLI usa el repositorio y la rama que tienes activos en el terminal, en lugar de crear un árbol de trabajo independiente. Las conversaciones guardadas te permiten volver al mismo intercambio; los archivos y la rama siguen siendo el estado normal de Git en el disco.

En una conversación verás tus prompts y las respuestas del agente, la actividad de las herramientas mientras explora y modifica archivos, y los cambios que puedes inspeccionar con `/diff`.

## Inicia una conversación y pide el cambio

Inicia una conversación nueva para implementar la funcionalidad.

1. Vuelve al codespace.
2. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
3. Si Copilot todavía no está en ejecución, inicia la herramienta con este comando:

   ```bash
   copilot --yolo
   ```

4. Para iniciar una sesión nueva, usa el comando de barra `/new` y pulsa <kbd>Enter</kbd>.
5. Envía este prompt:

   ```plaintext
   Show each game's starRating out of 5 in the game cards on the list page. If the rating is null, show "No rating yet". Keep the card layout as it is, add tests, and run the relevant checks.
   ```

Copilot explorará el proyecto, localizará los archivos que muestran los detalles de los juegos y creará el código necesario.

## Revisa el diff

Revisa todos los cambios generados por IA antes de combinarlos, aunque sean pequeños.

1. Introduce `/diff` e inspecciona cada archivo modificado.
2. Confirma que la tarjeta muestra la puntuación numérica cuando existe y `No rating yet` cuando `starRating` es `null`.
3. Confirma que las pruebas cubren ambos casos.
4. Revisa los resultados de las comprobaciones y pide al agente que corrija cualquier error.
5. Cuando termines la revisión, pulsa <kbd>Esc</kbd> para salir de la vista diff.

> [!NOTE]
> Copilot, como cualquier herramienta de IA generativa, es probabilístico. El código exacto puede variar; revisa el comportamiento en lugar de esperar una implementación idéntica al ejemplo.

## Comprueba los cambios

No basta con leer el código y suponer que funciona. Pide a Copilot que inicie el sitio para que puedas revisar la interfaz en el navegador reenviado por Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can inspect the star-rating change in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Confirma que las tarjetas muestran las puntuaciones sobre cinco.
4. Vuelve a Copilot y pídele que detenga el servidor que inició:

   ```plaintext
   Stop the development server you started.
   ```

## Abre y combina tu primera pull request

Ya has creado la funcionalidad. Ahora abrirás una pull request (PR) para integrar el código en el proyecto.

1. Pide al agente predeterminado que cree un commit con el cambio:

   ```plaintext
   Commit the reviewed star-rating changes with an appropriate commit message.
   ```

2. Introduce `/pr create`. Copilot CLI enviará el commit existente al crear la PR y mostrará su URL.
3. Abre la PR manteniendo pulsada <kbd>Command</kbd> (Mac) o <kbd>Ctrl</kbd> (Windows/Linux) mientras seleccionas la URL que muestra Copilot CLI.
4. Revisa los archivos modificados y las comprobaciones.
5. Cuando estés conforme, selecciona **Merge pull request** y confirma la combinación.
6. Vuelve al codespace y sal de Copilot CLI con `/exit`.
7. Actualiza tu `main` local:

   ```bash
   git checkout main
   git pull
   ```

## Resumen y siguientes pasos

¡Enhorabuena! Has publicado tu primer cambio con GitHub Copilot CLI. En concreto:

- has iniciado una conversación centrada en una rama de funcionalidad;
- has pedido al agente que hiciera un cambio pequeño en las tarjetas;
- has revisado los cambios con `/diff`;
- has iniciado la aplicación y comprobado las puntuaciones en un navegador reenviado;
- has abierto y combinado tu primera pull request.

A continuación, [partirás de la incidencia de filtrado y usarás los modos Plan y Autopilot][next-lesson] para crear una funcionalidad mayor.

## Recursos

- [Acerca de GitHub Copilot CLI][about-copilot-cli]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../1-install-copilot-cli/
[next-lesson]: ../3-agent-modes/
[about-copilot-cli]: https://docs.github.com/copilot/concepts/agents/about-copilot-cli
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference

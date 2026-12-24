---
title: "Lección 3 - Modos de agente: Plan y Autopilot"
description: "Usa Plan para acordar un enfoque, Autopilot para crear el filtrado a partir de una incidencia e Interactive para revisar el resultado."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

Empezamos con una pequeña funcionalidad. Los cambios más grandes requieren un proceso más sólido. GitHub Copilot CLI puede integrarse en el flujo de trabajo de un equipo para ayudar a crear lo que hace falta y de la manera adecuada. En esta lección iniciarás un proceso habitual de desarrollo con agentes: partirás de una incidencia para crear una funcionalidad, comprobarás el código y el comportamiento y, por último, prepararás el cambio para integrarlo en el proyecto.

> [!NOTE]
> Usarás la misma conversación y rama a medida que avances por el flujo de trabajo de la funcionalidad. En un proyecto normal podrías crear ramas o PR distintas, pero en este taller se agrupa el trabajo para centrarse en los conceptos principales.

En esta lección vas a:

- iniciar una conversación de Copilot desde una incidencia de GitHub;
- definir los requisitos en el modo Plan;
- implementar la funcionalidad en modo Autopilot;
- revisar el código;
- validar manualmente la funcionalidad en un navegador reenviado.

Después actualizarás las instrucciones del repositorio, personalizarás la habilidad `quality-checks`, añadirás validación con MCP, crearás un agente QA y abrirás la PR.

## Escenario

El catálogo de Tailspin Toys crece y los visitantes necesitan filtrar los juegos por categoría y editorial. La incidencia del backlog describe la funcionalidad, pero hace falta acordar detalles, como combinar categorías, antes de programarla. Usarás Plan para decidir el enfoque y después autorizarás una implementación acotada con Autopilot.

## Contexto

Añadir agentes de programación con IA al flujo de desarrollo no cambia sus fundamentos; de hecho, los hace aún más importantes. Un proceso habitual consiste en:

1. partir de una incidencia que describa el trabajo;
2. planificar lo que hay que crear;
3. implementar y revisar el código;
4. ejecutar pruebas para validar el código;
5. validar manualmente la funcionalidad;
6. crear una pull request (PR);
7. combinar el código cuando se haya revisado y superado la integración continua.

> [!NOTE]
> Los detalles varían según el equipo y la organización, pero la mayoría de los procesos se parecen a este.

Seguir este enfoque ayuda a comprobar que el código generado por IA cumple los requisitos y pasa por el mismo proceso de revisión que el código escrito a mano.

## Modos de conversación

El **modo de conversación** controla el grado de autonomía del agente. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para alternar entre modos:

- **Interactive**: tú y el agente trabajáis en colaboración. El agente propone cambios y espera tus indicaciones antes de continuar.
- **Plan**: el agente prepara un plan y no puede modificar los archivos del proyecto.
- **Autopilot**: el agente trabaja de forma autónoma, escribe código, ejecuta pruebas e itera hasta completar la tarea.

Empieza en Plan, revisa el plan y, después, usa Autopilot para implementarlo.

## Empieza por la incidencia

Antes de empezar a trabajar en el filtrado, vuelve al codespace y comprueba que el repositorio y el terminal estén listos.

1. Vuelve al codespace. Si está detenido, reinícialo.
2. Confirma que se ha combinado la PR de puntuaciones con estrellas.
3. Si el terminal no está abierto, pulsa <kbd>Control</kbd>+<kbd>`</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux).
4. Actualiza `main` y crea una rama para el filtrado:

   ```bash
   git checkout main
   git pull --ff-only
   git checkout -b game-filters-cli
   ```

5. Inicia Copilot CLI:

   ```bash
   copilot --yolo
   ```

6. Pulsa <kbd>Tab</kbd> dos veces para abrir la pestaña **Issues**.
7. Pulsa <kbd>A</kbd> para mostrar todas las incidencias.
8. Usa las flechas para seleccionar la incidencia **Allow users to filter games by category and publisher**.
9. Pulsa <kbd>C</kbd> para añadirla al prompt y volver a la pestaña **Session**.

Verás una referencia como `#7` al principio del prompt. El carácter `#` añade al contexto una incidencia o pull request de GitHub.

## Planifica el filtrado

La planificación permite acordar cómo implementar una funcionalidad antes de empezar. Es especialmente útil para tareas complejas: Copilot explora el proyecto y puede hacer preguntas para aclarar los requisitos.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para seleccionar el modo Plan. Comprueba que el indicador bajo el prompt muestre **Plan**.
2. Después de la referencia a la incidencia, escribe:

   ```plaintext
   Create a plan for implementing this feature.
   ```

Copilot explorará el proyecto y propondrá un enfoque.

3. Responde a las preguntas sobre el comportamiento del filtrado según tus preferencias.
4. Cuando termine el plan, pulsa <kbd>Control</kbd>+<kbd>E</kbd> (Mac) o <kbd>Ctrl</kbd>+<kbd>E</kbd> (Windows/Linux) para ampliarlo.
5. Revisa el plan.
6. Pide a Copilot que cambie las partes que no reflejen tus decisiones.

## Autoriza Autopilot

Cuando hayas revisado el plan, autoriza la implementación con Autopilot. El modo permite que Copilot itere hasta considerar que ha completado la tarea.

1. Selecciona **Accept plan and build on autopilot (recommended)** o la opción equivalente de tu versión.
2. Confirma que el indicador del modo muestre **Autopilot**.
3. Observa cómo Copilot sigue el plan, genera el código y ejecuta pruebas.

> [!NOTE]
> Al aceptar el plan, la implementación puede empezar de inmediato, así que revísalo antes. Si Copilot informa de dependencias ausentes o de un conflicto de puertos, resuelve el problema antes de dar por terminadas las comprobaciones.

## Revisa y verifica la implementación

Revisa el código generado antes de integrarlo, como harías con cualquier cambio.

1. Pulsa <kbd>Shift</kbd>+<kbd>Tab</kbd> para volver al modo Interactive. Confirma que el indicador ya no muestre **Plan** ni **Autopilot**.
2. Introduce `/diff` e inspecciona la implementación y las pruebas.
3. Compara el resultado con la incidencia y las decisiones de planificación.
4. Cuando termines, pulsa <kbd>Esc</kbd> para salir de la vista diff.
5. Revisa las comprobaciones del proyecto y pide a Copilot que resuelva los errores.

## Explora la nueva funcionalidad

El código parece correcto, pero ¿se ejecuta? Inicia la aplicación como antes y ábrela mediante el puerto reenviado de Codespaces.

1. Pide a Copilot que inicie la aplicación:

   ```plaintext
   Start the app so I can try the filtering feature in my browser. Tell me the URL and leave the server running.
   ```

2. Cuando Codespaces indique que el puerto `4321` está disponible, selecciona **Open in Browser**.
3. Prueba los filtros de categoría y editorial, incluidas las combinaciones que acordaste en el plan.
4. Confirma que el comportamiento de restablecimiento y de resultados vacíos coincide con la incidencia y tus decisiones.
5. Vuelve al codespace y pide a Copilot que detenga el servidor de desarrollo que inició.

## Resumen y siguientes pasos

Has usado distintos modos de conversación para crear y revisar una funcionalidad. En esta lección:

- has iniciado una conversación de Copilot desde una incidencia de GitHub;
- has definido los requisitos en el modo Plan;
- has implementado la funcionalidad con Autopilot;
- has revisado el código;
- has validado la funcionalidad manualmente en un navegador reenviado.

A continuación, [usarás instrucciones personalizadas][next-lesson] para profundizar en cómo se genera el código y garantizar que siga las prácticas documentadas.

## Recursos

- [Autopilot en GitHub Copilot CLI][autopilot]
- [Referencia de comandos de Copilot CLI][cli-reference]

[autopilot]: https://docs.github.com/copilot/concepts/agents/copilot-cli/autopilot
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference
[previous-lesson]: ../2-add-star-rating/
[next-lesson]: ../4-custom-instructions/

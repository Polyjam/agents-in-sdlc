---
title: "Ejercicio 4 - Supervisar y gestionar agentes"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

En los ejercicios anteriores has asignado al agente en la nube tres tareas para mejorar la experiencia de usuario y añadir funcionalidad. Aunque el agente está diseñado para trabajar de forma autónoma y asíncrona, es importante poder supervisar esas tareas.

Hay varias herramientas para gestionar el trabajo que asignas al agente, incluida la [página de agentes][agents-page] de GitHub.com. Desde este centro de control puedes consultar las tareas que tienen pull requests abiertas, explorar las operaciones realizadas y orientar una sesión activa.

En esta lección vas a:

- explorar la página de agentes y supervisar las tareas del agente en la nube;
- orientar una sesión activa para solicitar otra funcionalidad.

## Escenario

Después de asignar al agente la implementación del modo de alto contraste, el equipo decidió añadir también un modo claro. Como ya se está actualizando el estilo del sitio y añadiendo controles, quieres orientar el trabajo del agente para que incorpore ambos modos.

## Revisa las tareas del agente en la nube

Consulta el estado de las tareas que has asignado al agente.

1. Abre la [página de agentes de Copilot](https://github.com/copilot/agents).
2. Observa las tareas que aparecen en el panel principal y en el panel izquierdo. Deberías ver tareas como:
   - actualizar la documentación del código;
   - generar API para modificar juegos;
   - añadir un modo de alto contraste al sitio.
3. Selecciona una tarea activa y revisa las operaciones que Copilot ha realizado. Por ejemplo:
   - obtener el código del repositorio;
   - preparar el entorno de trabajo;
   - configurar servidores MCP;
   - realizar los pasos necesarios para completar la tarea.

> [!NOTE]
> Los pasos que aparecen dependen del estado del trabajo y del enfoque que haya seguido Copilot.

4. Observa también el panel de pull request a la derecha, donde puedes consultar la PR y los archivos modificados.

## Orienta el agente en la nube

Ahora que has visto las tareas activas, pide al agente que añada el modo claro mientras trabaja en el modo de alto contraste.

1. Selecciona la sesión relacionada con el modo de alto contraste. El título exacto depende del nombre que haya elegido Copilot y del estado actual del trabajo.

   ![Sesión de accesibilidad en el centro de control](../../../_images/ex6-accessibility-session.png)

2. Espera unos minutos a que la sesión termine de configurarse y empiece a trabajar. Lo notarás cuando aparezcan mensajes sobre las tareas que está realizando.
3. En el cuadro **Steer active session while Copilot is working**, introduce este prompt:

   ```plaintext
   While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
   ```

   ![Cuadro para orientar una tarea activa del agente en la nube](../../../_images/ex6-steer-cloud-agent-task.png)

4. Pulsa <kbd>Enter</kbd> para enviar el prompt.
5. Observa cómo Copilot lo reconoce y lo incorpora al flujo de trabajo.

## Deja que Copilot trabaje

Copilot continuará con la tarea actualizada e incorporará la solicitud nueva después de terminar el paso en curso. El proceso puede tardar varios minutos; puedes aprovechar ese tiempo para repasar lo aprendido hasta ahora.

## Resumen y siguientes pasos

Has explorado la página de agentes de Copilot, el centro de control para supervisar y orientar las tareas del agente en la nube. Desde aquí puedes seguir las tareas activas y terminadas, revisar el trabajo y redirigir sesiones en curso.

Has aprendido a:

- usar la página de agentes para supervisar las tareas del agente en la nube;
- redirigir una sesión activa para solicitar otra funcionalidad.

Mientras Copilot completa las funciones de accesibilidad, pasarás a [iterar sobre las pull requests que ha creado][next-lesson].

## Recursos

- [Página de agentes de Copilot][agents-page]
- [Acerca de los agentes personalizados][custom-agents]

---

| [← Lección anterior: Agentes personalizados][previous-lesson] | [Siguiente lección: Iterar sobre el trabajo de Copilot →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents

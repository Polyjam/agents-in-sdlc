---
title: "Ejercicio 5: Iterar sobre el trabajo del agente de GitHub Copilot en la nube"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

## Revisa el trabajo

Durante este laboratorio has trabajado con GitHub Copilot en varias tareas para mejorar la experiencia y añadir funcionalidad. Has pedido a Copilot que documente el código, cree una función de juegos relacionados para que el equipo de diseño la evalúe e implemente mejoras de accesibilidad, como los modos de alto contraste y el modo claro. Ahora revisarás los cambios y, si hace falta, pedirás a Copilot que los mejore.

### Escenario

Los fundamentos del diseño de software y DevOps no cambian por usar IA generativa. Siempre hay que revisar el código generado y seguir el proceso de DevOps habitual. Revisarás las propuestas de GitHub Copilot para la documentación, los juegos relacionados y las funciones de accesibilidad antes de habilitar las revisiones para el resto del equipo.

## Seguridad y agente de GitHub Copilot en la nube

El agente trabaja de forma asíncrona y sin supervisión directa. Para mantener el trabajo controlado, se aplican ciertas restricciones de seguridad:

- Copilot tiene acceso de lectura al repositorio y acceso de escritura **solo** a la rama que usa para sus cambios.
- El agente trabaja en GitHub Actions, dentro de un entorno efímero independiente.
- Una persona debe aprobar los flujos de GitHub Actions antes de que se ejecuten.
- [El acceso a recursos externos está limitado de forma predeterminada](https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall), incluidos los servidores MCP.

## Revisa la documentación generada

Empieza por revisar la primera pull request (PR) que ha creado el agente: la documentación del código. Usarás la interfaz de PR de GitHub.com.

> [!NOTE]
> Puede que veas una advertencia que indica que el firewall ha bloqueado a GitHub Copilot. Es normal: Copilot tiene acceso limitado a los recursos externos de forma predeterminada, incluidos los servidores MCP. Si quieres, puedes [personalizar o desactivar el firewall del agente en la nube][agent-firewall].

1. Vuelve al repositorio en github.com.
2. Selecciona **Pull Requests** para abrir la lista de PR.
3. Abre la pull request cuyo título se parezca a **Add missing documentation** o a otro más descriptivo.

> [!NOTE]
> Si Copilot todavía está trabajando, la PR tendrá la etiqueta **[WIP]**. Espera a que termine; puede tardar unos minutos.

4. Cuando la PR esté lista, selecciona **Files changed** y revisa los cambios.

   ![Pestaña Files changed](../../../_images/shared-pr-files-changed.png)

5. Explora el código actualizado, que incluye los comentarios de documentación TSDoc recién creados y otra documentación. Los cambios concretos pueden variar.

   Mientras revisas los cambios, busca comentarios TSDoc, convenciones de TypeScript y encabezados de comentario. Estos siguen los archivos de instrucciones personalizadas que revisaste al principio del Ejercicio 2.

6. Cuando estés conforme, vuelve a la pestaña **Conversation** y desplázate hacia abajo.
7. Comprueba si hay un aviso de flujos de trabajo pendientes de aprobación.
8. Si hay flujos pendientes de aprobación, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Comprueba que los flujos se pongan en cola en la sección de verificaciones de la pull request. Si todo va bien, las comprobaciones del proyecto deberían superarse para la aplicación Astro. El proceso puede tardar unos minutos.

## Pide cambios a GitHub Copilot

El trabajo con Copilot no tiene por qué ser unidireccional. Puedes mencionarlo en un comentario de la pull request o en un comentario sobre una línea de código. Copilot leerá el comentario e iniciará otra sesión para atenderlo. Como los resultados no son deterministas, no hay un prompt único que debas usar. Por ejemplo, puedes pedirle que:

- añada encabezados de comentario con una breve descripción al principio de cada archivo de código;
- añada comentarios TSDoc a los archivos TypeScript y Astro;
- cree un README que describa la estructura de la aplicación Astro.

1. Añade un comentario en la PR y menciona a **@copilot** como harías con otro miembro del equipo. Usa una de las sugerencias anteriores o pide otro cambio de documentación.
2. Selecciona **View Session** para observar el trabajo de Copilot. Iniciará una sesión nueva para aplicar los cambios.
3. Si quieres volver a la pull request, selecciona **Back to pull request**.

   ![Volver a la pull request](../../../_images/ex7-back-to-pr.png)

4. Cuando Copilot termine, debería aparecer un commit nuevo en la PR.
5. Selecciona **Files changed** y revisa los cambios.

Puedes seguir iterando hasta que estés conforme. Después, puedes marcar la PR como lista para revisión y combinarla en la rama principal.

![Marcar la PR como lista para revisión](../../../_images/ex7-ready-for-review.png)

## Revisa la funcionalidad de juegos relacionados

Vuelve a la PR que Copilot creó para mostrar juegos relacionados en la página de detalles.

1. Abre el repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Abre la PR cuyo título se parezca a **Show related games on the game details page** o a otro más descriptivo.
4. Selecciona **Files changed** para revisar el código.
5. Cuando estés conforme, vuelve a **Conversation** y desplázate hacia abajo.
6. Comprueba si hay un aviso de flujos de trabajo pendientes de aprobación.
7. Si hay flujos pendientes de aprobación, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

8. Comprueba que los flujos se pongan en cola en la sección de verificaciones de la pull request. Si todo va bien, las comprobaciones del proyecto deberían superarse para la aplicación Astro. El proceso puede tardar unos minutos.
9. **Opcional:** cambia a la rama en tu codespace para probar manualmente la funcionalidad. Abre el terminal y ejecuta estos comandos; sustituye `<branch-name>` por la rama creada por Copilot, por ejemplo `copilot/fix-8`:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

Copilot ha creado la función de juegos relacionados. Puedes pedirle que itere, por ejemplo, para cambiar el número de juegos mostrados o añadir los encabezados de comentario y los comentarios TSDoc que quizá no estaban en las instrucciones cuando se le asignó la incidencia. Añade otro comentario en **Conversation** y Copilot iniciará otra sesión.

## Revisa las funciones de accesibilidad

Por último, revisa las funciones de accesibilidad implementadas por el agente personalizado. La PR debería incluir el modo de alto contraste que solicitaste en el Ejercicio 3 y el modo claro que pediste desde el centro de control en el Ejercicio 4.

1. Abre el repositorio en GitHub.com.
2. Selecciona la pestaña **Pull Requests**.
3. Abre la PR cuyo título se parezca a **Add high contrast mode to website** o a otro más descriptivo.

> [!NOTE]
> Si Copilot todavía trabaja en la tarea, la PR mostrará **[WIP]**. Espera a que termine; puede tardar unos minutos.

4. Selecciona **Files changed** y revisa el código generado.
5. Revisa la implementación, especialmente:
   - los controles para cambiar de modo;
   - el uso del almacenamiento local para guardar las preferencias;
   - los cambios de estilo para los modos de alto contraste y claro;
   - los atributos de accesibilidad, como etiquetas ARIA y navegación por teclado;
   - el código JavaScript/TypeScript que gestiona el cambio de modo.
6. Cuando estés conforme, vuelve a **Conversation** y desplázate hacia abajo.
7. Comprueba si hay un aviso de flujos de trabajo pendientes de aprobación.
8. Si hay flujos pendientes de aprobación, selecciona **Approve and run workflows**.

   ![Aprobar y ejecutar flujos de trabajo](../../../_images/shared-approve-workflows.png)

9. Comprueba que los flujos se pongan en cola en la sección de verificaciones de la pull request. Si todo va bien, las comprobaciones del proyecto deberían superarse para la aplicación Astro. El proceso puede tardar unos minutos.
10. **Opcional:** cambia a la rama en tu codespace para probar manualmente las funciones de accesibilidad. Abre el terminal y ejecuta:

   ```bash
   git fetch origin
   git checkout <branch-name>
   ```

   Después, inicia la aplicación y prueba los controles de alto contraste y modo claro en el navegador. Comprueba que funcionan y que las preferencias se conservan al volver a cargar la página.

El agente personalizado de accesibilidad ha orientado a Copilot para que implemente estas funciones siguiendo las buenas prácticas. Si detectas un problema o una mejora posible, puedes mencionarlo en un comentario con **@copilot**, como hiciste con las otras pull requests.

## Ejercicio opcional: sigue delegando

El agente en la nube resulta útil para asignar elementos reales del backlog y continuar con otras tareas. Para practicar, crea más incidencias y asígnalas a Copilot. Por ejemplo:

- crear un formulario de interés para mecenas en la página de detalles del juego;
- implementar paginación en la página de la lista de juegos;
- añadir validación de entradas y gestión de errores a los helpers de acceso a datos.

## Resumen

Has completado el recorrido del agente en la nube. En estas lecciones:

- **Has inspeccionado los archivos de instrucciones personalizados** del repositorio y has observado su efecto en el agente.
- **Has asignado incidencias al agente en la nube** y lo has visto preparar el entorno, planificar y trabajar de forma asíncrona.
- **Has creado y usado un agente personalizado** de accesibilidad para añadir el modo de alto contraste y el modo claro.
- **Has usado la página de agentes de Copilot como centro de control** para supervisar y orientar la sesión de accesibilidad.
- **Has revisado e iterado sobre las pull requests** del agente en la nube, has solicitado cambios con `@copilot` y has aprobado flujos de trabajo.

## Revisión y siguientes pasos

Has completado el recorrido del agente en la nube. Los otros talleres complementan lo que has practicado:

- 🖥️ **[Taller de VS Code](../../vscode/)**: explora el modo agente de Copilot Chat y la integración de MCP desde el IDE.
- 💻 **[Taller de CLI](../../cli/)**: entrega dos cambios revisados desde el terminal con los modos Plan y Autopilot, habilidades, un agente QA, Playwright MCP, Agent Merge y delegación opcional al agente en la nube.

En tu propio repositorio, puedes probar estas ideas:

- asignar al agente en la nube una incidencia de refactorización o cobertura de pruebas;
- crear un agente personalizado para otro ámbito;
- configurar `copilot-setup-steps.yml` para otra pila tecnológica.

## Recursos

- [GitHub Copilot][github-copilot]
- [Acerca de los agentes de Copilot][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas para el flujo de configuración del agente en la nube][cloud-agent-best-practices]
- [Configurar el firewall del agente en la nube][agent-firewall]

---

| [← Lección anterior: Gestión de agentes][previous-lesson] |
|:--|

[github-copilot]: https://github.com/features/copilot
[cloud-agent-overview]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[agent-firewall]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-firewall
[previous-lesson]: ../4-managing-agents/

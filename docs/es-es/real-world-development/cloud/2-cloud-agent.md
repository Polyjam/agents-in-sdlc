---
title: "Ejercicio 2 - Agente de GitHub Copilot en la nube"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

| [← Lección anterior: Instrucciones personalizadas][previous-lesson] |
|:--|

Muchas organizaciones tienen deuda técnica: problemas de seguridad pendientes, código heredado que hay que actualizar o funcionalidades que llevan tiempo en el backlog. El agente de GitHub Copilot en la nube puede actualizar código y añadir funciones de forma autónoma. Cuando termina, abre un borrador de pull request para que un desarrollador revise el trabajo. Así se pueden delegar tareas tediosas y dedicar más tiempo a problemas de mayor alcance.

En este ejercicio explorarás cómo:

- personalizar el entorno de generación de código;
- garantizar que las operaciones se realicen de forma segura;
- definir incidencias con un alcance claro;
- asignar incidencias a Copilot.

## Escenarios

Tailspin Toys quiere reducir la deuda técnica. La documentación del sitio está incompleta y el equipo quiere añadir comentarios TSDoc a las funciones exportadas.

Además, el equipo de diseño quiere mejorar la forma de descubrir juegos: cada página de detalles debería mostrar otros juegos de la misma categoría. La implementación no tiene que estar lista para producción; servirá para que el equipo pruebe y evalúe la experiencia. Es una tarea bloqueante, aunque hay otras incidencias de mayor prioridad.

Son ejemplos de tareas que suelen quedarse en el backlog. Se pueden asignar al agente en la nube para que trabaje de forma asíncrona mientras tú avanzas en otras tareas y vuelves después a revisar sus resultados.

## Presentación del agente de GitHub Copilot en la nube

El [agente de GitHub Copilot en la nube](https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent#overview-of-copilot-cloud-agent) puede trabajar en segundo plano de forma parecida a un desarrollador. Puedes, por ejemplo, [asignar una incidencia de GitHub a Copilot](https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions). Al recibirla, Copilot configura un entorno, crea una pull request en borrador para registrar el progreso y empieza a trabajar. Puedes consultar la sesión mientras está activa o cuando termina. Cuando la solución esté lista para revisarse, Copilot te mencionará en la pull request.

## La importancia de delimitar bien las instrucciones

GitHub Copilot no hace que desaparezca el trabajo de análisis. Incluso las tareas aparentemente sencillas pueden ser complejas cuando se examinan en detalle. Ten cuidado al definir el alcance del trabajo para el agente en la nube y [sigue las buenas prácticas][cloud-agent-best-practices]. Trátalo como un compañero de programación con IA: trabaja por etapas, aprende, experimenta y adapta el enfoque. Los fundamentos del desarrollo de software no cambian por usar IA generativa.

## Instrucciones personalizadas de este repositorio

En ejercicios anteriores has visto cómo las instrucciones personalizadas orientan a Copilot. Si ya has completado el ejercicio de instrucciones personalizadas, has visto `.github/copilot-instructions.md` en acción. Antes de asignar trabajo al agente en la nube, revisa los archivos de instrucciones del repositorio para poder observar su efecto más adelante.

Abre estos archivos en la interfaz web de GitHub o en un codespace:

- `.github/copilot-instructions.md`: revisa la sección **Code standards**, especialmente las convenciones de TypeScript y los comentarios TSDoc.
- `.github/instructions/unit-tests.instructions.md`: observa el frontmatter `applyTo`, que limita estas indicaciones a archivos `**/*.test.ts`.

Cuando asignes al agente la incidencia `Code lacks documentation`, observa si la pull request resultante incluye comentarios TSDoc, sigue las convenciones de TypeScript y añade encabezados de comentario a los archivos. Estas indicaciones proceden de los archivos que has revisado; volverás a verlas al revisar las pull requests en otro ejercicio.

## Configura el entorno del agente en la nube

Crear código suele requerir un entorno concreto y scripts de configuración. Lo mismo ocurre al asignar tareas a Copilot, que trabaja de manera similar a un ingeniero de software.

El agente en la nube usa [GitHub Actions][github-actions] para configurar su entorno. Puedes personalizarlo con un flujo de trabajo de configuración especial en `.github/workflows/copilot-setup-steps.yml`, que se ejecuta antes de que empiece el trabajo y permite instalar herramientas y dependencias. La plantilla del laboratorio ya lo configura con Node.js, las dependencias del proyecto, los navegadores para las pruebas de extremo a extremo y la base de datos SQLite migrada y sembrada:

```yaml
name: "Copilot Setup Steps"

# Permite probar los pasos de configuración desde la pestaña "Actions" del repositorio.
on: workflow_dispatch

env:
  ASTRO_TELEMETRY_DISABLED: "1"

jobs:
  copilot-setup-steps:
    runs-on: ubuntu-latest
    # Asigna a tus pasos los permisos mínimos necesarios. Copilot recibirá su propio token para las operaciones.
    permissions:
      # Si quieres clonar el repositorio durante la configuración, por ejemplo para instalar dependencias, necesitarás el permiso `contents: read`. Si no lo clonas aquí, Copilot lo hará automáticamente cuando terminen estos pasos.
      contents: read
    steps:
      - name: Checkout code
        uses: actions/checkout@v5

      # Configuración del frontend y la aplicación: Node.js (toda la aplicación usa Astro y Drizzle/libSQL).
      - name: Set up Node.js
        uses: actions/setup-node@v6
        with:
          node-version: "lts/*"
          cache: "npm"
          cache-dependency-path: "./package-lock.json"

      - name: Install JavaScript dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps chromium

      # Migra y carga datos iniciales en SQLite local para que las compilaciones y pruebas dispongan de datos.
      - name: Set up the database
        run: npm run db:setup
```

El archivo se parece a otros flujos de GitHub Actions, pero tiene algunos aspectos importantes:

- contiene un único trabajo, `copilot-setup-steps`, que GitHub Actions ejecuta antes de que Copilot empiece a trabajar en la pull request;
- el desencadenador `workflow_dispatch` permite ejecutarlo manualmente desde la pestaña **Actions** para comprobar que funciona sin esperar a que Copilot lo inicie.

## Añade documentación

Muchos proyectos tienen información desactualizada o carecen de documentación. Esta deuda técnica ralentiza el trabajo y dificulta mantener el código o incorporar a nuevos desarrolladores. Copilot puede ayudar a crear documentación, por lo que esta tarea es adecuada para el agente en la nube. Más adelante revisarás su trabajo.

1. En una pestaña nueva, abre el repositorio en github.com.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** para abrir el cuadro de creación de incidencias.
4. Selecciona **Blank issue**.
5. Define el **Title** como `Code lacks documentation`.
6. En **Description**, escribe:

    ```plaintext
    Our organization has a requirement that functions and methods include TSDoc doc comments where helpful. Unfortunately, recent updates haven't followed this standard. We need to update the existing code to ensure doc comments are included where they clarify behavior.
    ```

7. Selecciona **Create**.
8. En el panel derecho, selecciona **Assign to Copilot** para abrir el cuadro de asignación.

   ![Asignar Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.

   ![Detalles de la asignación de Copilot](../../../_images/ex4-assign-copilot-details.png)

10. Selecciona la pestaña **Pull Requests**.
11. Abre la nueva pull request, cuyo título será parecido a `[WIP]: Code lacks documentation`. Si todavía no aparece, espera un momento y actualiza la página.
12. Al cabo de unos minutos, Copilot debería crear una lista de tareas.

> [!NOTE]
> Puede que la lista tarde varios minutos en aparecer. Copilot está creando su entorno con el flujo de trabajo descrito antes, analizando el proyecto y definiendo un enfoque.

13. Revisa las tareas y el trabajo que va a realizar.
14. Desplázate por la cronología de la pull request y localiza el aviso de que Copilot ha empezado a trabajar.
15. Selecciona el botón **View session**.

   ![Vista de una sesión de Copilot](../../../_images/ex4-view-session.png)

> [!CAUTION]
> Quizá tengas que actualizar la página para ver el indicador actualizado.

16. Observa la sesión en directo y cómo Copilot explora el código, analiza el estado, decide un plan y crea código.

El proceso puede tardar varios minutos. Una ventaja del agente en la nube es que puede trabajar de forma asíncrona mientras te ocupas de otras tareas. Aprovecha esa posibilidad asignándole otra tarea y continúa con el ejercicio.

## Añade una sección de juegos relacionados a la página de detalles

Una ventaja del agente en la nube es que permite dividir el trabajo: tú puedes encargarte de una tarea mientras el agente trabaja en otra. Asignemos al agente la sección de juegos relacionados.

1. Vuelve al repositorio en github.com.
2. Selecciona la pestaña **Issues**.
3. Selecciona **New issue** para abrir el cuadro de creación de incidencias.
4. Selecciona **Blank issue** para usar la plantilla en blanco.
5. Define el **Title** como `Show related games on the game details page`.
6. En **Description**, introduce:

    ```markdown
    We want to help people discover more games by showing related games on each game's details page. The design team wants to explore the UX and do some acceptance testing. Our requirements are:

   - Add a data-access helper in `src/lib/` that returns other games in the same category as a given game, excluding that game
   - Show a "Related games" section on the game details page that uses the helper
   - Handle the case where a game has no related games
   - There should be unit tests created for the new helper
   - Before creating the PR, ensure all tests pass
    ```

7. Selecciona **Create**.
8. En el panel derecho, selecciona **Assign to Copilot** para abrir el cuadro de asignación.

   ![Asignar Copilot a una incidencia](../../../_images/shared-assign-copilot.png)

9. Selecciona **Assign**.

Poco después, verás unos ojos 👀 en el primer comentario de la incidencia para indicar que Copilot ya está trabajando.

![Copilot usa el emoji de ojos para indicar que está trabajando en la incidencia](../../../_images/ex4-issue-eyes-emoji.png)

Copilot ya está trabajando en tu segunda solicitud. Como lo hace de forma parecida a un ingeniero de software, no necesitas supervisar cada paso; puedes volver cuando termine para revisar el resultado. A continuación, crearás y usarás agentes personalizados.

## Resumen y siguientes pasos

En esta lección has explorado el [agente de GitHub Copilot en la nube][copilot-agents]. Puedes asignarle incidencias para que trabaje de forma asíncrona y ocuparse de deuda técnica, crear funcionalidades o ayudar a migrar código entre frameworks.

Has aprendido a:

- personalizar el entorno de generación de código;
- garantizar que las operaciones se realicen de forma segura;
- delimitar claramente las incidencias;
- asignar incidencias a Copilot.

Mientras el agente trabaja en segundo plano, pasarás a [crear y usar agentes personalizados][next-lesson]. El agente en la nube también puede usar [servidores MCP][cloud-agent-mcp] y las instrucciones personalizadas que ya has explorado.

## Recursos

- [Acerca del agente de Copilot en la nube][copilot-agents]
- [Asignar incidencias de GitHub a Copilot][assign-issue]
- [Buenas prácticas para el flujo de configuración del agente en la nube][cloud-agent-best-practices]

| [Siguiente lección: Agentes personalizados →][next-lesson] |
|--:|

[previous-lesson]: ../1-custom-instructions/
[next-lesson]: ../3-custom-agents/
[cloud-agent-mcp]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/extend-cloud-agent-with-mcp
[assign-issue]: https://docs.github.com/copilot/how-tos/use-copilot-agents/cloud-agent/start-copilot-sessions
[setup-workflow]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[copilot-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-cloud-agent
[cloud-agent-best-practices]: https://docs.github.com/copilot/how-tos/copilot-on-github/customize-copilot/customize-cloud-agent/customize-the-agent-environment
[github-actions]: https://docs.github.com/actions

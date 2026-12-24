---
title: "Lección 8 - Crea y combina la pull request de la funcionalidad"
description: "Revisa el filtrado, las instrucciones, la habilidad, el perfil QA y las pruebas; después crea una pull request y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de instrucciones y de la habilidad, el perfil de control de calidad (QA) y las pruebas están guardados en una misma rama. Ahora los revisarás juntos y abrirás una pull request. La pull request (PR) de puntuaciones con estrellas la combinaste manualmente; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> En un proyecto normal, separaríamos la funcionalidad, las instrucciones, la habilidad y el agente QA en varias PR. Para simplificar el taller, todo el flujo de trabajo de filtrado y calidad está en una sola conversación y rama, y se incluirá en esta PR.

En esta lección vas a:

- aprender qué es Agent Merge y cómo automatiza el ciclo de vida de una PR;
- revisar el cambio completo y las pruebas de verificación;
- crear la PR del filtrado;
- activar Agent Merge solo después de revisar los cambios y confirmar que la PR se ha combinado.

## Escenario

Durante el flujo de trabajo del filtrado, has usado Copilot para planificar, implementar y verificar una funcionalidad. Tailspin Toys quiere automatizar el trabajo restante de la PR sin renunciar al control de la autorización para combinarla.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo necesario para completar una pull request. Al activarlo, Copilot resuelve los bloqueos de la PR —por ejemplo, corrige comprobaciones de integración continua (CI) fallidas, responde a comentarios de revisión y vuelve a basar la rama cuando es necesario— y, después, activa la combinación automática de GitHub si el repositorio lo permite.

Hasta ahora has seleccionado **Merge pull request** manualmente. Agent Merge puede encargarse del proceso, pero antes de activarlo debes revisar el trabajo y confirmar que está listo.

## Usa Agent Merge para gestionar la PR

Revisa el código, crea la pull request y deja que Agent Merge gestione el resto.

1. Vuelve al codespace.
2. Abre el cuadro de diálogo de agentes con `/agent`.
3. Selecciona **Default** en la lista y pulsa <kbd>Enter</kbd>.
4. Crea una PR con `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará la integración continua de la PR. Cuando las comprobaciones terminen correctamente, la combinará.
7. Confirma que Copilot muestre un mensaje parecido a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no evita las aprobaciones obligatorias, las reglas de protección de ramas, las colas de combinación, la configuración del repositorio ni los permisos que falten. Si queda bloqueado, revisa el motivo y, si el repositorio lo permite, completa manualmente la combinación revisada.

## Resumen y siguientes pasos

Has automatizado varias partes del desarrollo: la generación del código, las pruebas y validaciones y el proceso de pull request. En esta lección:

- has aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de una PR;
- has revisado el cambio completo y las pruebas de verificación;
- has creado la PR de filtrado;
- has activado Agent Merge solo después de revisar los cambios y has confirmado la combinación.

A continuación, [explorarás otros comandos de barra útiles de Copilot CLI][next-lesson] para gestionar el contexto, los modelos, el uso compartido y la delegación opcional a un agente en la nube.

## Recursos

- [Gestionar pull requests con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference

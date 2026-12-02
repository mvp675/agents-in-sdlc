---
title: "Lección 8 - Crea y combina la solicitud de cambios de la funcionalidad"
description: "Revisa en conjunto el filtrado, las instrucciones, la aptitud, el perfil de control de calidad y las pruebas; después crea una solicitud de cambios y usa Agent Merge."
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

La implementación del filtrado, las actualizaciones de instrucciones y de la aptitud, el perfil de control de calidad (QA) y las pruebas están guardados en una rama. Es el momento de revisarlos en conjunto y abrir una solicitud de cambios. Combinaste por tu cuenta la solicitud de cambios (PR) de la valoración con estrellas; esta vez dejarás que **Agent Merge** gestione el proceso.

> [!NOTE]
> Normalmente separaríamos la funcionalidad, las actualizaciones de instrucciones, la actualización de la aptitud y el agente de QA en varias solicitudes de cambios. Para agilizar el taller, has mantenido todo el flujo de trabajo de filtrado y calidad en una conversación y una rama, y lo incluirás en esta solicitud.

En esta lección:

- aprenderás qué es Agent Merge y cómo automatiza el ciclo de vida de la combinación.
- revisarás el cambio completo de la funcionalidad y las pruebas de verificación.
- crearás la solicitud de cambios del filtrado.
- activarás Agent Merge solo después de la revisión y confirmarás que la solicitud se ha combinado.

## Situación

Durante el flujo de trabajo de filtrado, has usado Copilot para planificar, implementar y verificar una funcionalidad. Tailspin Toys quiere ahora automatizar el trabajo restante de la solicitud de cambios, sin dejar de mantener la autorización de combinación bajo el control del desarrollador.

## Presentación de Agent Merge

**Agent Merge** automatiza el trabajo restante para integrar una solicitud de cambios. Al activarlo, Copilot resuelve los bloqueos de la solicitud: corrige las comprobaciones de integración continua (CI) que fallan, responde a comentarios de revisión y actualiza la rama base cuando es necesario. Después, habilita la combinación automática de GitHub si el repositorio lo permite.

Hasta ahora, has seleccionado **Merge pull request**. Agent Merge puede encargarse de esa responsabilidad. Revisa el trabajo y confirma que está listo antes de activarlo.

## Usa Agent Merge para gestionar la solicitud de cambios

Ya tienes todo el código. Vamos a revisarlo, crear la solicitud de cambios y dejar que Agent Merge gestione el resto del proceso.

1. Vuelve a tu Codespace.
2. Abre el cuadro de diálogo del agente con `/agent`.
3. Selecciona **Default** en la lista de opciones y pulsa <kbd>Enter</kbd>.
4. Crea una solicitud con el comando `/pr create`.
5. Activa Agent Merge con `/pr agentmerge`.
6. Copilot supervisará el proceso de integración continua de la solicitud. Cuando todo se complete correctamente, la combinará.
7. Comprueba que Copilot muestra un mensaje parecido a «PR #14 was squash-merged successfully».

> [!IMPORTANT]
> Agent Merge no omite las aprobaciones obligatorias, la protección de ramas, las colas de combinación, la configuración del repositorio ni los permisos que falten. Si se bloquea, consulta el motivo indicado y completa manualmente la combinación revisada cuando el repositorio lo permita.

## Resumen y siguientes pasos

Has automatizado varias partes del proceso de desarrollo: generación de código, pruebas y validación, y ahora el proceso de solicitud de cambios. Has:

- aprendido qué es Agent Merge y cómo automatiza el ciclo de vida de la combinación.
- revisado el cambio completo de la funcionalidad y las pruebas de verificación.
- creado la solicitud de cambios del filtrado.
- activado Agent Merge solo después de revisar los cambios y confirmado la combinación.

A continuación, [explorarás más comandos de barra útiles de Copilot CLI][next-lesson] para gestionar el contexto y los modelos, compartir sesiones y delegar tareas en la nube de forma opcional.

## Recursos

- [Gestiona las solicitudes de cambios con Copilot CLI][manage-prs]
- [Referencia de comandos de Copilot CLI][cli-reference]

[previous-lesson]: ../7-qa-agent/
[next-lesson]: ../9-cli-power-tools/
[manage-prs]: https://docs.github.com/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests
[cli-reference]: https://docs.github.com/copilot/reference/copilot-cli-reference/cli-command-reference

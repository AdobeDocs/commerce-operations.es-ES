---
title: Información general de Commerce Upgrade Toolkit
description: Descubra cómo el kit de herramientas de actualización de Commerce ayuda a los desarrolladores a planificar, evaluar y ejecutar actualizaciones de Adobe Commerce aprobadas con GitHub Copilot o Claude Code.
feature: Upgrade
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: ee6180bc29be3220f876ce72a1007833e2fa816f
workflow-type: tm+mt
source-wordcount: '951'
ht-degree: 0%
---
# Commerce Upgrade Toolkit

>[!NOTE]
>
>El kit de herramientas de actualización de Commerce está disponible actualmente en versión beta. Las características, los comandos y el comportamiento pueden cambiar antes de la disponibilidad general.

El kit de herramientas de actualización de Commerce proporciona flujos de trabajo guiados por IA y aprobados por el desarrollador para actualizar Adobe Commerce en la infraestructura en la nube (PaaS). Utilice GitHub Copilot o Claude Code para evaluar la compatibilidad, planificar los pasos de actualización, revisar los cambios propuestos y preparar un Runbook de implementación.

El kit de herramientas de actualización de Commerce usa la [herramienta de compatibilidad de actualización](../upgrade-compatibility-tool/overview.md) (UCT) para evaluar el proyecto y, a continuación, le guiará a través de la planificación y aplicación de la actualización.

El kit de herramientas funciona con un cierre de compra de Commerce local o de desarrollo existente. Admite actualizaciones de versiones, no desarrollo de extensiones para Adobe Commerce as a Cloud Service (SaaS).

>[!NOTE]
>
>Antes de iniciar una actualización, haga una copia de seguridad de la base de datos local y del archivo `app/etc/env.php`. Utilice el kit de herramientas en un entorno local o de desarrollo sin acceso de producción ni credenciales. Los planes, informes y análisis correctos generados por IA no son prueba de compatibilidad ni de preparación para la producción. Revise y apruebe el entorno, el plan de actualización y los cambios exactos antes de la ejecución.

## ¿Para quién es esta guía?

Esta guía está dirigida a desarrolladores e integradores que mantienen Adobe Commerce en la infraestructura en la nube y están familiarizados con Composer, las herramientas de línea de comandos de Commerce y el entorno de desarrollo de su proyecto.

## Qué proporciona el kit de herramientas

| Capacidad | Descripción |
| --- | --- |
| Evaluación de compatibilidad | La primera fase de `/upgrade-hop`. Produce una evaluación de HTML de solo lectura de la compatibilidad del núcleo, los servicios, PHP, la extensión de terceros y los parches, con clasificaciones de complejidad alta, Medium o pequeña. |
| Planificación de actualizaciones | Convierte la evaluación en una lista de tareas ordenada y según la dependencia, y en una hoja de ruta de actualización. Planning no autoriza nada. |
| Análisis del salto | Recopila los resultados de la herramienta de compatibilidad de actualización (UCT) para el destino, los clasifica y produce un informe previo al salto con riesgos y bloqueadores. |
| Ejecución aprobada | Aplica los cambios aprobados por separado de tarea en tarea con `/upgrade-hop-execute`, valida los cambios y registra los resultados. |
| Preparación de implementación | La fase final de `/upgrade-hop-execute`. Comprueba la preparación y produce un runbook de implementación operado por humanos. El kit de herramientas no se implementa. |
| Estado y ayuda | `/upgrade-help` muestra la posición de la actualización, el siguiente comando exacto y responde a preguntas sobre procedimientos. Es de solo lectura. |
| Actualizaciones de requisitos de servicio | `/upgrade-hop --require mariadb=10.6` encuentra la versión más baja que cumple un requisito de servicio. |
| Puerta de seguridad | Analiza los cambios de código generados por IA antes de aplicarlos y requiere la aprobación humana con tipo para los cambios confidenciales. |

## Relación entre el conjunto de herramientas y la UCT

La [herramienta de compatibilidad de actualización](../upgrade-compatibility-tool/overview.md) (UCT) analiza los módulos instalados y el código principal en relación con una versión de Commerce de destino. Commerce Upgrade Toolkit utiliza pruebas de UCT como parte de un flujo de trabajo de evaluación, análisis y validación más amplio. No sustituye a la UCT.

La instalación del kit de herramientas no instala UCT. Si falta UCT cuando se ejecuta la evaluación, el agente puede instalar una copia independiente en el directorio `var/commerce-upgrade/uct-standalone` del proyecto, pero sólo después de aprobar los comandos exactos.

Una evaluación completa de la compatibilidad requiere un ejecutable UCT en funcionamiento, análisis necesarios correctos y normalización admitida de los resultados capturados. La lista de tareas generada por la fase de Plan no es una evaluación de compatibilidad. Ver [limitaciones conocidas](limitations.md#compatibility-evidence).

## Términos clave {#key-terms}

| Término | Definición |
|---|---|
| Salto | Una actualización de su versión actual de [!DNL Commerce] a la siguiente versión a la que se aplica el kit de herramientas. Un salto incluye evaluación, planificación, análisis, aprobación, ejecución y validación. |
| Versión intermedia | Una versión entre la versión actual y la versión de destino. Si no es posible realizar una actualización directa, puede confirmar una versión intermedia y el kit de herramientas completa un salto primero. |
| Resultados del análisis | Resultado de [Upgrade Compatibility Tool](../upgrade-compatibility-tool/overview.md) (UCT) que lee el kit de herramientas para evaluar el proyecto. |
| Búsqueda en cuarentena | Resultado de un análisis que indica que el kit de herramientas deja de lado porque no puede clasificarlo automáticamente. Debe revisarlo antes de continuar. |
| Fragmento | Grupo de tareas relacionadas que el conjunto de herramientas valida conjuntamente. Use `--chunk=N` para reanudar en un fragmento específico. |
| Elemento aplazado | Una tarea que pospone a un salto posterior o a después de la implementación. Resuelva o apruebe todos los elementos diferidos antes de implementar. |
| Runbook de implementación | Una guía paso a paso que el equipo sigue para implementar el proyecto actualizado. El kit de herramientas crea el runbook pero no implementa el proyecto. |

## Introducción

1. Revise los requisitos previos e [instale el kit de herramientas](installation.md) desde su terminal host (macOS, Linux o WSL) o dentro de su contenedor de desarrollo de Linux.
1. Abra el mismo proceso de cierre de compra de Commerce en el Copiloto de GitHub o en el Código Claude.
1. Ejecutar `/upgrade-hop` en el chat del agente. La primera ejecución comienza con una evaluación de compatibilidad de solo lectura. Vuelva a ejecutarlo para cada fase siguiente: Planificar y, a continuación, Analizar.
1. Revise los resultados antes de ejecutar `/upgrade-hop-execute` para aplicar los cambios aprobados.

Consulte [flujo de trabajo de uso y actualización](usage.md) para ver comandos, ejemplos, indicaciones en lenguaje natural y un diagrama de flujo de trabajo.

Si el descubrimiento en vivo aún no está aprobado o disponible, `/upgrade-hop` puede proporcionar un mapa de ruta provisional en el chat a partir de entradas conocidas y no secretas. No ejecuta comandos de proyecto ni escribe el estado del proyecto sin las aprobaciones requeridas. Una hoja de ruta provisional no es autorización para ejecutar una actualización. Ver [planificación sin detección dinámica](usage.md#planning-without-live-discovery).

## Guías en esta sección

| Guía | Descripción |
| --- | --- |
| [Instalación y configuración](installation.md) | Requisitos del entorno de desarrollo, instalación de CLI, configuración del agente, verificación y actualizaciones. |
| [Flujo de trabajo de uso y actualización](usage.md) | Evaluación, planificación, análisis del salto, ejecución aprobada, indicadores en lenguaje natural, aprobaciones, informes y preparación de la implementación. |
| [Solución de problemas](troubleshooting.md) | Instalación, entorno, pruebas de UCT y recuperación de actualización interrumpida. |
| [Limitaciones y consideraciones conocidas](limitations.md) | Límites de la plataforma, evaluaciones incompletas, aprobaciones, manejo de datos y operaciones controladas por humanos. |

## Recursos y comentarios

- [Repositorio de Commerce Upgrade Toolkit](https://github.com/adobe/commerce-upgrade-toolkit)
- [Información general sobre el proceso de actualización de Commerce](../overview.md)
- [Actualizar runbook](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md)
- [Guía de configuración de Toolkit](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md)
- [Informar de un problema de conjunto de herramientas](https://github.com/adobe/commerce-upgrade-toolkit/issues)

No incluya código de cliente, credenciales, datos personales ni material confidencial en los problemas públicos. Informar de vulnerabilidades sospechosas a través del [canal de informes de seguridad de Adobe](https://helpx.adobe.com/es/security/alertus.html).

---
title: Uso del kit de herramientas de actualización de Commerce
description: Evalúe la compatibilidad, planifique y analice los saltos de actualización, ejecute los cambios aprobados y prepare un Runbook de implementación con Commerce Upgrade Toolkit.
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
source-git-commit: 2acc001f3a65ff45dc083b284e7089ee47344533
workflow-type: tm+mt
source-wordcount: '2134'
ht-degree: 0%
---
# Flujo de trabajo de uso y actualización

Una vez finalizada la instalación, abra la raíz del proyecto de Commerce en el agente de codificación. Este es el directorio que contiene `composer.json` y `bin/magento`. Ejecute los comandos de barra diagonal en el chat del agente, no en un terminal. La sesión actual del agente coordina el flujo de trabajo, por lo que no es necesario seleccionar un agente personalizado.

El kit de herramientas proporciona tres comandos:

- `/upgrade-hop` ejecuta las fases de solo lectura (Evaluación, Planificación y Análisis).
- `/upgrade-hop-execute` aplica los cambios aprobados y prepara la implementación.
- `/upgrade-help` informes donde usted se encuentra.

Un salto es una actualización de una versión de Commerce a la siguiente.

Comience por `/upgrade-hop`. Revise y apruebe cada salto por separado en lugar de tratar los comandos como una secuencia de comandos que se debe ejecutar sin revisión.

## Referencia de comando

Reemplazar `<version>` por la versión de destino que ha revisado. No introduzca literalmente los corchetes angulares ni el marcador de posición. Los argumentos opcionales se marcan con corchetes.

| Comando | Finalidad |
| --- | --- |
| `/upgrade-hop [version] [--require component=minimum]` | Ejecuta una fase de solo lectura por ejecución: **Evaluar**, después **Planear** y después **Analizar**. Una ejecución vacía inicia la siguiente fase y se detiene. Solicita la edición y el destinatario, o recomienda una versión. Use `--require mariadb=10.6` para encontrar la versión más baja que cumpla con un requisito de servicio. |
| `/upgrade-hop-execute [version]` | Aplica cambios aprobados por separado para un salto, con puertas de validación y seguridad. Use `--task=ID` para seleccionar una tarea o `--chunk=N` para reanudarla en un fragmento. Una vez finalizado cada salto, su fase de **Implementación** genera comprobaciones de disponibilidad y un runbook operado por humanos. No se implementa. |
| `/upgrade-help [topic]` | Guía de solo lectura. Muestra la posición de la actualización, el siguiente comando exacto y responde a preguntas sobre procedimientos, como `/upgrade-help approvals` o `/upgrade-help uct`. |

Un `/upgrade-hop` vacío nunca pasa de una fase a la siguiente y `/upgrade-hop-execute` nunca comienza a cambiar código sin su confirmación. Si no está seguro de qué ejecutar, use `/upgrade-help`.

## Flujo de trabajo de actualización

![Diagrama de flujo de trabajo de actualización que muestra las fases Evaluar, Planificar, Analizar, Aprobar, Ejecutar e Implementar.](../../assets/upgrade-guide/commerce-upgrade-toolkit-workflow.svg)

1. **Evaluar.** Ejecutar `/upgrade-hop`. Confirme el proyecto y entorno local o de desarrollo, la edición y la versión de destino.

   El kit de herramientas genera una evaluación de compatibilidad de HTML de solo lectura que evalúa la complejidad de **High**, **Medium** o **Small** en cada área.

1. **Plan.** Vuelva a ejecutar `/upgrade-hop`.

   El kit de herramientas convierte la evaluación en una lista de tareas ordenadas y escribe el estado de actualización. Planning no autoriza los cambios en el código de la aplicación o las dependencias.

1. **Analizar.** Vuelva a ejecutar `/upgrade-hop`.

   El kit de herramientas recopila [conclusiones de la herramienta de compatibilidad de actualización (UCT)](../upgrade-compatibility-tool/overview.md) y genera un informe previo al salto. Reutiliza el análisis de evaluación cuando las pruebas aún coinciden.

1. **Revise y apruebe** el informe previo al salto y resuelva los bloqueadores.

   A continuación, apruebe cada cambio que desee que realice el kit de herramientas. Los bloqueadores incluyen resultados de análisis que faltan y hallazgos en cuarentena que el kit de herramientas ha reservado para su revisión. Para obtener ayuda, consulte [Solucionar problemas del kit de herramientas de actualización de Commerce](troubleshooting.md). Un informe o una lista de tareas no aprueban los cambios.

1. **Ejecutar y validar.** Ejecutar `/upgrade-hop-execute`. Confirme que tiene copias de seguridad actuales y apruebe cada cambio antes de que lo haga el kit de herramientas.

   Vuelva a ejecutar `/upgrade-hop-execute` después de cada tarea hasta que el kit de herramientas indique que el salto ha finalizado. El kit de herramientas ejecuta una tarea ejecutable por invocación en orden de dependencia y valida cada grupo de tareas y el salto completado.

1. **Repetir si es necesario.**

   Si el kit de herramientas no puede actualizar directamente a la versión de destino, recomienda una versión intermedia. Confirme la versión intermedia y, a continuación, complete las fases Evaluar mediante Ejecutar y Validar para ese salto. Cuando finalice el salto, ejecute `/upgrade-hop` de nuevo. El kit de herramientas inicia un nuevo salto en la fase de evaluación y se dirige a la versión de destino original. Repita el proceso hasta que el kit de herramientas indique que el proyecto se encuentra en la versión de destino. A continuación, continúe con la implementación.

1. **Implementar.** Después de completar todos los saltos planificados y resolver o aprobar todos los elementos diferidos, ejecute `/upgrade-hop-execute`.

   El kit de herramientas comprueba la preparación de la implementación y crea un runbook de implementación. No implementa el proyecto. Usted aprueba y realiza la implementación.

>[!NOTE]
>
>Haga una copia de seguridad de la base de datos local y del archivo `app/etc/env.php`, incluida la clave de cifrado, antes de cada salto. Mantenga las copias de seguridad fuera de los informes públicos y del control de código fuente. La implementación de la producción, los cambios de infraestructura y las operaciones de clave de cifrado siguen estando bajo control humano.

## Qué cubre la evaluación

La fase Evaluar es de solo lectura. Se evalúa:

- **Plataforma y núcleo de Adobe Commerce**: la versión instalada se lee del archivo de bloqueo del proyecto. El kit de herramientas recomienda un objetivo, pero nunca lo selecciona sin usted.
- **Servicios y PHP**: versiones de servicio requeridas y la versión de PHP para la versión de destino.
- **Extensiones de terceros**: cada extensión se resuelve con Composer en la plataforma PHP de destino. El informe muestra tres columnas separadas: **Resolución del compositor, compatibilidad con Adobe Commerce (UCT) y compatibilidad con PHP (PHPStan)**
- **Parches y personalizaciones**: los parches se comprueban con un árbol de versión de destino desechable.

La evaluación ejecuta un examen UCT con `--ignore-current-version-compatibility-issues`. Si el UCT instalado no admite esa opción, el kit de herramientas ejecuta un par de exploración de línea de base y destino en su lugar.

Algunos pasos de evaluación escriben solamente en el directorio `var/commerce-upgrade/` y se detienen para que usted apruebe los comandos exactos. Ver [aprobaciones que se le pueden pedir](#approvals-you-may-be-asked-for).

## Ejemplo: evaluar, planificar, analizar y ejecutar

En el chat del agente, comience por:

```text
/upgrade-hop
```

Responda a las indicaciones de la edición y el destinatario y revise el informe de evaluación. Supongamos que elige `2.4.9` como destino. Vuelva a ejecutar `/upgrade-hop` para generar la lista de tareas y, una vez más, para analizar:

```text
/upgrade-hop 2.4.9
```

La versión es ilustrativa, no una recomendación para cada proyecto. Elija la versión compatible con la versión actual, el entorno, las dependencias y la evaluación revisada.

Revise el informe previo al salto, resuelva los bloqueadores y, a continuación, ejecute el siguiente comando. Cuando se le solicite, revise y apruebe cada cambio exacto antes de que el kit de herramientas lo aplique:

```text
/upgrade-hop-execute 2.4.9
```

La versión es opcional en ejecuciones posteriores. Si la validación falla, mantenga el salto incompleto, resuelva el error y reanude el proceso a través de las puertas de ejecución. No salte adelante.

## Utilizar indicadores en lenguaje natural

Puede dirigir toda la actualización describiendo lo que desea en el chat del agente. El copiloto de GitHub selecciona la aptitud coincidente del lenguaje sencillo. En Claude Code, el comando de barra oblicua es el déclencheur más confiable. Utilícelo si una solicitud en un idioma sin formato no inicia el flujo de trabajo.

Cada puerta de aprobación sigue aplicándose. Una solicitud en lenguaje sencillo **no** es una aprobación. Las copias de seguridad, los cambios exactos, la rotación de claves y la implementación de producción siguen siendo pasos confirmados por el ser humano. Nunca incluya credenciales, claves o tokens en una solicitud.

Proporcione al agente una imagen completa en su primer mensaje. Cada respuesta que usted incluye es una pregunta que el agente no tiene que parar y preguntar:

```text
Assess upgrading this project to Adobe Commerce 2.4.9.
It is Adobe Commerce on cloud infrastructure, a local development checkout with no production access.
Read source only through the toolkit's controlled reader and never open auth.json, .env files,
env.php, or keys. If something cannot be read that way, mark it not assessed and keep going.
Run UCT in the project container if it is available. If it is missing, tell me the exact install
step and I will approve it.
```

Si no está seguro del destino, pida una recomendación: &quot;Quiero actualizar, pero no sé qué versión. Recomiende uno&quot;.

### El recorrido en lenguaje sencillo

Siga las fases en orden. Cada mensaje es un ejemplo. Use sus propias palabras y reemplace `2.4.9` por su versión de destino.

| Fase | Mensaje de ejemplo | Qué hace el conjunto de herramientas | Lo que haces |
| --- | --- | --- | --- |
| Evaluar | `Assess upgrading to 2.4.9.` | `/upgrade-hop` crea una evaluación HTML de solo lectura de compatibilidad, servicios, módulos de terceros y parches. | Confirme la versión de edición y la versión de destino si el agente se lo solicita. |
| Plan | `The assessment looks right. Build the task list.` | `/upgrade-hop` crea una lista de tareas ordenadas a partir de la evaluación. No autoriza nada. | Revise la lista. |
| Analizar | `Continue with the upgrade.` | `/upgrade-hop` ejecuta el análisis UCT y luego se detiene. | Revise los resultados. |
| Ejecutar | `The analysis looks good. Start the next task.` | `/upgrade-hop-execute` ejecuta las comprobaciones previas a la ejecución y, a continuación, una tarea a la vez. | Confirme la copia de seguridad y apruebe cada cambio exacto. |
| Reanudar | `Continue with the next task.` | `/upgrade-hop-execute` ejecuta la siguiente tarea ejecutable. | Apruebe cada cambio exacto. |
| Implementar | `Everything is fixed. Prepare the deployment runbook.` | `/upgrade-hop-execute` ejecuta comprobaciones de disponibilidad y escribe un runbook. No implementa nada. | Ejecute el Runbook usted mismo. |

En cualquier momento, puede solicitar el estado o las respuestas sin cambiar nada:

| Mensaje de ejemplo | ¿Qué sucede? |
| --- | --- |
| `Where do things stand, and what should I do next?` | `/upgrade-help` muestra el estado de solo lectura y el paso siguiente exacto. |
| `Which third-party modules and patches will cause problems?` | El agente responde del informe de evaluación. Nada corre. |

### Otras cosas que puede preguntar

| Mensaje de ejemplo | Qué comienza |
| --- | --- |
| `Upgrade straight to 2.4.9. Tell me if that is not possible.` | La ruta directa. El agente pregunta una vez, con pruebas, solo si la ruta está bloqueada o si se cancela la publicación del destinatario. |
| `Our MariaDB is too old. What is the smallest upgrade that gets us to 10.6 or later?` | `/upgrade-hop --require mariadb=10.6` |
| `How do I approve a sensitive change?` | `/upgrade-help approvals` |
| `How do I set up UCT?` | `/upgrade-help uct` |

### Cuando el agente se detiene para preguntar

Responda solo con la decisión. Por ejemplo, si el agente pregunta cómo puede leer los archivos de origen:

```text
Use the controlled reader for reviewed source paths, no secrets. Mark anything unreadable as not
assessed and continue.
```

Si se indica que el proyecto es una instancia local, se indica al agente que no hay acceso de producción, pero no se reemplazan las exclusiones de lectura verificadas, por lo que el kit de herramientas puede seguir preguntando. Un paso que no se puede completar aparece en el informe como **No evaluado**, **Desconocido** o **Bloqueado**. Nunca se informa como aprobado.

## Aprobaciones que se le pueden pedir

El kit de herramientas se detiene para su aprobación antes de realizar pasos importantes. Usted aprueba el comando exacto o cambia cada vez.

| Detener | Por qué | Si rechaza |
| --- | --- | --- |
| Aviso de ejecución de rutina | Identifica la instancia local o de desarrollo, el par de versiones y los comandos de rutina para la ejecución. No se requiere respuesta. | No aplicable. Si el kit de herramientas detecta una señal de producción, se detiene. Las acciones que requieren aprobación por separado permanecen bloqueadas hasta su aprobación. |
| Instalar UCT (solo cuando falte) | Instala una copia independiente en `var/commerce-upgrade/uct-standalone`. El agente comprueba la instalación posteriormente. | Pausar o continuar incompleto con UCT mostrado como **No evaluado**. |
| Parche del árbol de ejecución en seco | Ejecuta dos comandos Composer que crean un árbol de versión de destino desechable. | Las filas de parches permanecen **No evaluadas**. |
| Resolución de terceros | Ejecuta la resolución del Compositor en la plataforma PHP de destino. | Las columnas del Compositor de terceros permanecen **No evaluadas**. |
| Herramienta de compatibilidad con PHP | Instala PHPStan sólo en `var/commerce-upgrade/tools/phpstan/`. Los archivos del Compositor de proyectos no cambian. | La compatibilidad con PHP se mantiene **No evaluada**. |
| Cambios exactos | Cada cambio propuesto se aprueba individualmente. | El cambio no se ha aplicado. |
| Cambios confidenciales | El código con distinción de seguridad requiere una aprobación con tipo. Consulte el siguiente párrafo. | El cambio está bloqueado. |

Instale UCT una vez antes de la primera ejecución y esa parada desaparecerá en ejecuciones posteriores.

Para un cambio importante, ejecute el comando approval en su propio terminal, como se muestra en el mensaje, y escriba la frase completa `APPROVE` seguida del código de 12 caracteres que muestra, por ejemplo `APPROVE 3fa9c0b17d2e`. Se rechaza escribir solamente `APPROVE`. Ejecute `/upgrade-help approvals` para ver los pasos exactos.

El lector controlado bloquea las rutas de credenciales conocidas, incluidos `auth.json`, `.env` archivos y `env.php`. Sus exclusiones no se aplican a las herramientas de agente nativas ni a los comandos del shell. Antes de usar las herramientas de archivo nativas, utilice una instantánea revisada y sin secretos y compruebe las exclusiones de lectura del host. Consulte la [guía de seguridad del kit de herramientas](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md) en Actualizar el repositorio de origen de GitHub del kit de herramientas. Registrar referencias de copia de seguridad como una ruta fuera del repositorio o como un URI, `vault:` ID o `ticket:` ID. Nunca incluya credenciales.

## Planificación sin detección en directo

Si el entorno local o de desarrollo, el acceso al origen o el ámbito de detección aún no están aprobados o disponibles, solicite una **hoja de ruta provisional - ejecución no autorizada** en el chat del agente. Proporcione la versión actual de Commerce, la edición y el destino deseado, si lo conoce. Puede marcar las entradas sin resolver como desconocidas u omitirlas por ahora.

La respuesta provisional separa los hechos conocidos de las propuestas y enumera las incógnitas, las acciones bloqueadas, la falta de pruebas o aprobaciones y los pasos siguientes. Utiliza hechos no secretos suministrados y documentación pública permitida. No inspecciona una desprotección sin revisar, ejecuta comandos de proyecto ni escribe estados e informes de proyecto sin las aprobaciones requeridas. La falta de evidencia de versión produce una lista de comprobación sin versionar, no saltos de actualización inventados.

Para continuar con la detección dinámica, confirme que la instancia local o de desarrollo exacta no tiene credenciales de producción ni acceso. Revise el aviso de ejecución de rutina y responda a cualquier solicitud de aprobación independiente antes de que se realicen las acciones afectadas. Revise la evaluación resultante antes de planificar. Los hechos suministrados anteriormente no reemplazan las aprobaciones requeridas.

## Informes y cómo utilizarlos

Las fases Evaluar, Planificar y Analizar escriben el estado y los informes del conjunto de herramientas en el proyecto sin modificar el código de la aplicación ni las dependencias.

| Fase | Output | Revisar enfoque |
| --- | --- | --- |
| Evaluar | Evaluación de compatibilidad de HTML de solo lectura, guardada como `upgrade-assessment-{date}.html` en `.claude/reports/` o `.github/reports/` | Resultados de compatibilidad, clasificaciones de complejidad, estado de parches y de terceros, servicios, limitaciones y entradas requeridas del cliente. |
| Plan | El estado de actualización se guardó como `upgrade-state.md` en `.claude/context/` o `.github/context/` y una hoja de ruta de actualización se guardó como `output/upgrade-roadmap-{date}.html` | Orden de las tareas, suposiciones de entorno y riesgos. |
| Analizar | Informe de salto previo | Resultados, trabajo propuesto, decisiones, riesgos y bloqueadores para un solo objetivo. |
| Ejecutar | Informe posterior al salto y progreso actualizado | Cambios aplicados, resultados de validación y trabajo restante. La finalización requiere la validación correcta. |
| Implementar | Veredicto de preparación y Runbook de implementación | Bloqueadores de preparación e instrucciones de implementación operadas por humanos. |

Los informes son archivos locales independientes del proyecto de Commerce. Crear o revisar un informe no autoriza los cambios. La sesión actual del agente ejecuta análisis y normalización aprobados, y el agente de documentación compone informes. La evaluación solo está disponible en HTML.

El kit de herramientas también registra un registro de auditoría en `.commerce-upgrade/audit-log.jsonl`. Contiene rutas y hashes, nunca código fuente. Los archivos de trabajo temporales se almacenan en `var/commerce-upgrade/`.

La generación de informes no borra las puertas de análisis, cuarentena, validación o aprobación de implementación. No reutilice informes obsoletos después de una captura o publicación fallidas. No edite `upgrade-state.md` a mano.

## Reanudar una actualización interrumpida

Ejecute `/upgrade-help` para identificar la fase actual y el siguiente comando y, a continuación, ejecute ese comando para reanudarlo. Para evaluar, planificar o analizar, use `/upgrade-hop`. Para Ejecutar, use `/upgrade-hop-execute <version>`. Durante la ejecución, use `--chunk=N` para reanudar en un fragmento específico o `--task=ID` para seleccionar una tarea. El kit de herramientas no permite omitir dependencias no finalizadas.

## Preparar implementación

Una vez completados y validados todos los saltos aprobados, ejecute:

```text
/upgrade-hop-execute
```

La fase de implementación comprueba la preparación de la implementación. Revise los bloqueadores de disponibilidad y resuelva el problema antes de continuar. El runbook resultante admite la implementación operada por humanos; este comando no implementa la aplicación.

## Directrices adicionales

- [Limitaciones y consideraciones conocidas](limitations.md)
- [Resolución de problemas](troubleshooting.md)
- [Actualizar runbook](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md)
- [Flujo de trabajo detallado del kit de herramientas y diagramas de puerta de evidencia](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-workflow.md)

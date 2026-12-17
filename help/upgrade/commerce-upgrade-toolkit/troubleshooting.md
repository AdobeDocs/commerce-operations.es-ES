---
title: Solucionar problemas del kit de herramientas de actualización de Commerce
description: Resuelva los problemas de instalación, entorno de desarrollo, captura, normalización y actualización interrumpida del Kit de herramientas de actualización de Commerce.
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
source-git-commit: 9e9d39d6578dfa0d72f54bbd1d124a283857ddcb
workflow-type: tm+mt
source-wordcount: '1624'
ht-degree: 0%
---
# Resolución de problemas

Resuelva los errores notificados antes de reiniciar un flujo de trabajo. Una configuración, análisis o normalización fallidos no es una evaluación correcta y no se debe reemplazar con informes antiguos.

## Problemas de instalación y entorno

Las herramientas instaladas en el equipo host no están disponibles dentro de un contenedor Docker y las herramientas instaladas para un usuario no están disponibles para otro. Ejecute cada comprobación en el mismo entorno y como el mismo usuario que utilizó para la configuración:

Si ejecutó la instalación en un contenedor, ejecute las comprobaciones en ese contenedor.

Si ejecutó la instalación en el host, ejecute las comprobaciones en el mismo terminal del host, macOS, Linux o [!DNL Windows Subsystem for Linux] (WSL).

| Síntoma | Recuperación |
| --- | --- |
| `aio: command not found` dentro de Docker | Instale Adobe I/O CLI para el usuario de desarrollo del contenedor y agregue `$HOME/.local/bin` a `PATH`. La instalación del host no la instala en el contenedor. |
| CLI o complemento desaparece después de volver a crear el contenedor | Conserve la página principal del usuario de desarrollo o instale las herramientas en la imagen de desarrollo mediante la configuración admitida del entorno. De lo contrario, vuelva a instalarlo. |
| npm reports `EACCES` | Use el prefijo de instalación propiedad del usuario descrito en [instalación](installation.md). Pida al mantenedor del entorno que resuelva la propiedad incorrecta del hogar o de la caché. No ejecute el programa de instalación como raíz. |
| Falta Node.js o es anterior a 22 | Actualice Node.js a la versión 22 o posterior en el entorno donde ejecuta el programa de instalación. Para configurar el host, actualice Node.js en el host o en el shell WSL y, a continuación, ejecute `node --version`. Para la configuración del contenedor, actualice la imagen de desarrollo, vuelva a crear y a entrar en el contenedor, y luego ejecute `node --version`. Si usa [!DNL Warden], vea [Actualizar Node.js en Warden](#update-nodejs-in-warden).<br>Los cambios en tiempo de ejecución del host no actualizan el contenedor. |
| El comando de instalación no se reconoce | Instale o actualice `@adobe/commerce-upgrade-toolkit` para el mismo usuario. A continuación, ejecute `aio commerce upgrade tools-setup --help` para confirmar que el comando está disponible. No necesita un complemento CLI [!DNL Commerce] independiente. |
| La instalación informa de que macOS no es compatible | Las versiones de complementos anteriores a la 1.0.9 no admiten hosts de macOS. Ejecute `aio plugins:update` para actualizar el complemento y, a continuación, ejecute de nuevo el comando setup. |
| `getaddrinfo ENOTFOUND registry.npmjs.org` u otro error de red | El entorno no puede alcanzar el registro npm. Si está realizando la configuración dentro de un contenedor, ejecute el programa de instalación desde el terminal host en su lugar. |
| npm download devuelve `403` o `404` | Compruebe el registro y la disponibilidad del paquete. Si el acceso al paquete configurado requiere autenticación, utilice los permisos npm adecuados. Nunca confirme credenciales. |
| El programa de instalación informa de que la ruta de acceso del proyecto no se puede utilizar para escrituras de archivos protegidos | La ruta o un directorio padre contiene un enlace simbólico, o el sistema de ficheros no soporta escrituras protegidas. Utilice la ruta de acceso real (por ejemplo, `cd -P /path/to/project`), mueva el proyecto a un volumen local o utilice la [reserva temporal del contenedor de Linux del kit de herramientas](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#fallback-temporary-linux-container). No se admite la instalación nativa de Windows. Utilice WSL. |
| Se ha notificado que `node`, `php` o un escáner no están disponibles, como `scanner-unavailable` o `php-tokenizer-unavailable` | La herramienta no está en el `PATH` del shell que ejecuta los ayudantes del kit de herramientas. Las herramientas instaladas con Homebrew se encuentran en `/opt/homebrew/bin` (Apple Silicon) o `/usr/local/bin` para Intel Mac. Agregue el directorio a `PATH` y vuelva a ejecutar. El kit de herramientas informa de la búsqueda de `PATH`, pero nunca ejecuta una copia que encuentre en otra parte. |
| `composer.json` o `bin/magento` faltan | Cambie a la raíz del proyecto de Commerce. Para configurar el host, utilice la ruta del proyecto en el host. Para la configuración del contenedor, utilice la ruta en la que el proyecto está montado dentro del contenedor de desarrollo. |
| Los flujos de trabajo instalados no son visibles para el agente | Compruebe que el montaje de enlace o la sincronización bidireccional expone la misma desprotección. Espere a que se produzca la sincronización y reinicie o vuelva a cargar la sesión del agente. |

## Actualizar Node.js en Warden

Para actualizar Node.js en un entorno [!DNL Warden]:

1. Establezca `NODE_VERSION=22` en el archivo del proyecto `.env`.
1. Ejecutar `warden env up -d`.
1. Ejecute `warden shell` para volver a entrar en el contenedor.
1. Ejecute `node --version` para confirmar la versión.

Para obtener más información, consulte la [guía de configuración del kit de herramientas](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#nodejs-and-user-permissions). Para otras imágenes, siga las instrucciones de personalización de imágenes del entorno de desarrollo.

## Actualización de la herramienta de compatibilidad y pruebas de compatibilidad

Distingue un ejecutable de la herramienta de compatibilidad de actualización (UCT) que falta de un análisis fallido o de un formato de informe no compatible. Estos requieren diferentes acciones de recuperación.

| Síntoma | Recuperación |
| --- | --- |
| Falta la UCT | El kit de herramientas de actualización de Commerce comprueba primero los ejecutables independientes registrados de Magento y Composer. La instalación del kit de herramientas no instala UCT, pero el agente puede instalar una copia independiente en `var/commerce-upgrade/uct-standalone` después de aprobar los comandos exactos. Los cambios del Compositor en el proyecto siguen siendo de ejecución humana. |
| La captura UCT está vacía o la ruta de captura ha cambiado | Es posible que el directorio del proyecto no se comparta entre el host y el contenedor. No reintente la misma captura. Apruebe el corredor aislado. Use `--from-container <php container>` solo si su imagen tiene PHP y Node.js compatibles y comienza bajo las restricciones del ejecutor. De lo contrario, utilice una imagen de ejecutor dedicada. |
| No se encontró la imagen del ejecutor UCT | El corredor nunca extrae imágenes. Use `--image <local image>` para seleccionar una imagen compatible que ya esté disponible, o cree la imagen de ejecutante dedicada siguiendo la aptitud de `uct-install`. |
| El informe UCT se informa como inutilizable, no válido o obsoleto | En el chat del agente, ejecute `/upgrade-hop --phase=assess --rescan` para una evaluación o `/upgrade-hop --phase=analyze --rescan` para un informe previo al salto. Un informe solo cuenta cuando está bien formado y coincide con la evidencia actual. |
| La transferencia directa muestra **No se intentó** | No se ejecutó ninguna sonda UCT. Apruebe el paso de instalación o captura de UCT o elija la opción **continuar incompleto**. |
| La versión del metapaquete de Cloud difiere de la versión del producto instalada | Es informativo (`versionDivergence`), no un bloqueador. El kit de herramientas lee la versión instalada del archivo de bloqueo. |
| Error de sondeo o análisis de UCT | Resuelva el error notificado de PHP, entorno, acceso o configuración. Vuelva a ejecutar los comandos aprobados y compruebe que la captura de la versión deseada se ha realizado correctamente. |
| Una exploración se realiza correctamente, pero la normalización rechaza el esquema o el diagnóstico | Conservar la captura como evidencia solo de auditoría. Se requieren accesorios y adaptadores saneados y revisados por el humano. La reinstalación de UCT no es el remedio. |
| Los resultados se han puesto en cuarentena | Manténgalos visibles como bloqueadores de revisión en humanos. No trate la cuarentena como un análisis limpio ni borre sus recuentos. |
| PHP o UCT se muestra como no evaluado | Revise la razón indicada y el seguimiento a cargo de un ser humano. Los informes explícitamente incompletos no autorizan la corrección. |
| Falta evidencia de línea de base o de destino en la evaluación | Resuelva el problema de captura y luego ejecute `/upgrade-hop --phase=assess --rescan` en el chat del agente. Las capturas requeridas y la normalización admitida son necesarias para completar la información. |
| Las filas de parches o de terceros muestran **No evaluado** | Revise el motivo y el seguimiento de la fila afectada. Ejecute `/upgrade-hop --phase=assess` en el chat del agente y apruebe el paso que falta, o siga la acción de ejecución humana establecida. |

Elija **configuración manual o reparación**, **continuar incompleto** o **detener** cuando no haya evidencia disponible. Después de la reparación de ejecución humana, el agente vuelve a sondear el ejecutable. La confirmación de la instalación de una herramienta no demuestra que el análisis se haya realizado correctamente.

## Puerta de seguridad y aprobaciones

| Síntoma | Recuperación |
| --- | --- |
| La puerta informa `review-missing` | Ejecute primero `review_change_plan.py review` para el plan exacto. Cualquier cambio en el plan o en la directiva de escritura requiere una nueva revisión. |
| Un resultado se marca como preexistente (`baseline`) y no se bloquea | El hallazgo existía en líneas idénticas antes del cambio. Arréglelo en su propio cambio revisado. El código nuevo o editado y los resultados críticos siempre se bloquean. |
| PHPCS o PHPUnit se informa como no instalado | Una herramienta que falta nunca se cuenta como pasada. Apruebe una instalación de dependencia de desarrollo o registre `not-applicable: tool not installed` con un motivo. |
| Un cambio importante está bloqueado y pendiente de aprobación | Ejecute el comando de aprobación que se muestra en la solicitud en su propio terminal y escriba la frase completa, como `APPROVE 3fa9c0b17d2e`. Se rechaza escribir solamente `APPROVE`. Ejecute `/upgrade-help approvals` para los pasos. |
| `state-validate` informa de una referencia de copia de seguridad dentro del proyecto | Registre la copia de seguridad como una ruta de acceso absoluta fuera del repositorio o como un identificador URI, `vault:` o `ticket:`. No incluya las credenciales. |
| Se debe quitar una revisión en `m2-hotfixes/` | Ningún rol de agente puede editar ese directorio. Ejecute los comandos enumerados usted mismo. |
| No está seguro de qué comando ejecutar después | Ejecutar `/upgrade-help`. Es de solo lectura y muestra la fase actual y el comando exacto siguiente. |

## Fallos de investigación de documentación

Si una captura de documentación oficial devuelve HTTP `404`, el conjunto de herramientas registrará `http-not-found`. Difiere de `401` o `403` errores de acceso. Una ruta de acceso incorrecta `404` se trata como tal solo después de comprobar una página de reemplazo vinculada. Un hueco en la recuperación de documentación no bloquea el trabajo de UCT aprobado de forma independiente.

Si una captura de documentación oficial devuelve HTTP `403`, la reserva de curl controlada verifica TLS y redirige. Si también falla, utilice el explorador revisado instalado o la reserva de documento manual. No desactive la verificación TLS ni trate una captura fallida como evidencia verificada.

## La evaluación o la planificación están bloqueadas por la falta de entradas o aprobaciones

Solicite una [hoja de ruta provisional](usage.md#planning-without-live-discovery) y proporcione una versión no secreta y detalles de edición. Deje valores inciertos desconocidos en lugar de adivinar. La respuesta identifica las acciones bloqueadas y sus pruebas o aprobaciones requeridas sin ejecutar comandos de proyecto ni realizar escrituras no autorizadas.

Antes de iniciar la detección o el análisis en tiempo real, confirme el entorno local o de desarrollo exacto, revise el aviso de ejecución de rutina y responda a cualquier solicitud de aprobación independiente. No retire las instrucciones de seguridad ni conceda acceso a la cubierta general para evitar un bloqueador. Si no se dispone de las pruebas de la UCT necesarias, elija explícitamente si desea continuar con una evaluación incompleta. Esta opción no autoriza la ejecución.

## Actualizaciones o publicación interrumpidas

Un error después de la publicación no significa que no se hayan cambiado los archivos. Detener las sesiones de configuración y del agente afectadas. Inspeccione el espacio de trabajo revisado antes de volver a intentarlo. No deshaga automáticamente los cambios del usuario, vuelva a crear los marcadores que faltan ni consuma informes mixtos o antiguos.

Para las instalaciones conservadas y la limpieza heredada interrumpida, siga las [instrucciones de reparación de instalación existente](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md#repair-an-existing-installation-before-resuming-upgrades) del kit de herramientas. La recuperación requiere la revisión del proyecto, el entorno y los efectos exactos. No quite un bloqueo sólo porque sea antiguo o porque contenga un identificador de proceso desconocido.

## Obtener ayuda

Informar sobre problemas reproducibles y no confidenciales del kit de herramientas en el [repositorio del kit de herramientas](https://github.com/adobe/commerce-upgrade-toolkit/issues). Incluya la versión del kit de herramientas, el agente de codificación, el sistema operativo dentro del shell de desarrollo, las versiones de tiempo de ejecución y una descripción saneada del paso con error.

No adjunte orígenes de clientes, capturas sin procesar, secretos ni configuraciones confidenciales. Usar [canal de informes de seguridad de Adobe](https://helpx.adobe.com/es/security/alertus.html) para detectar vulnerabilidades sospechosas.

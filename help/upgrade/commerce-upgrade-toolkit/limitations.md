---
title: Limitaciones y consideraciones del kit de herramientas de actualización de Commerce
description: Comprenda la compatibilidad con la plataforma, los requisitos de pruebas de UCT, la administración de datos y las operaciones controladas por humanos antes de utilizar Commerce Upgrade Toolkit.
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
source-git-commit: bf09fae20ab7661a43514c4d1a5d2fff1d1715bb
workflow-type: tm+mt
source-wordcount: '1122'
ht-degree: 0%
---
# Limitaciones y consideraciones conocidas

Revise estos límites antes de [instalar](installation.md) o de [iniciar una actualización](usage.md). El kit de herramientas ayuda a los desarrolladores. No certifica la compatibilidad, no reemplaza la revisión humana ni automatiza la implementación de producción.

## Ámbito admitido

- El kit de herramientas de actualización de Commerce le ayuda a actualizar un proyecto de Adobe Commerce en la nube (PaaS) existente de una versión de Adobe Commerce a otra. No es una herramienta para el desarrollo de extensiones de Adobe Commerce as a Cloud Service (SaaS).
- El programa de instalación requiere Node.js 22 o posterior y una desprotección de Commerce editable. Se ejecuta en Linux, en macOS o en Windows a través de Windows Subsystem for Linux (WSL). No se admite la instalación nativa de Windows. Puede ejecutar el programa de instalación desde el terminal host o dentro del contenedor de desarrollo de Linux del proyecto.
- En macOS, la instalación depende de rutas de `/.vol` (volfs) basadas en el nodo. Si el proyecto se encuentra en una red o en un volumen externo donde estas rutas no se resuelven, la instalación se detiene con un error en lugar de utilizar una reserva no segura. Use un volumen local o la reserva temporal del contenedor Linux descrita en la [guía de configuración del kit de herramientas](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/setup-guide.md#fallback-temporary-linux-container).
- La ruta del proyecto y sus directorios principales no deben contener vínculos simbólicos. En macOS, las rutas de acceso del sistema como `/var`, `/tmp` y `/etc` son vínculos simbólicos. Use `cd -P` para resolver la ruta de acceso real.
- Las versiones de complementos anteriores a 1.0.9 rechazan los hosts de macOS.
- La publicación de pruebas también requiere capacidades compatibles con el sistema de archivos, incluidas las operaciones relativas a directorios y la sincronización de directorios. Las funciones no admitidas bloquean el flujo de trabajo en lugar de utilizar una reserva no segura.
- El soporte de macOS no ha tenido una revisión de seguridad independiente, y su durabilidad de sincronización de archivos después de una pérdida de energía es más débil que en Linux.
- Utilice únicamente un entorno local o de desarrollo sin acceso de producción ni credenciales. No ejecute el programa de instalación como raíz.

## Prueba de compatibilidad

Una evaluación completa requiere una UCT de trabajo, capturas exitosas requeridas y normalización admitida. La fase Evaluar de `/upgrade-hop` ejecuta un análisis UCT con `--ignore-current-version-compatibility-issues`, o un par de análisis de línea de base y destino si el UCT instalado no admite esa opción. Un sondeo de versión, instalación, lista de tareas o informe generado no es un análisis completado.

Las filas de parches y extensiones de terceros dependen de pasos aprobados por separado. Si rechaza la resolución del Compositor o el árbol de ejecución en seco del parche, las filas afectadas mostrarán **No evaluado**. La compatibilidad con PHP utiliza PHPStan para la versión de PHP de destino; Magento2 PHPCS es una puerta de corrección, no el escáner de compatibilidad con PHP.

Los adaptadores de normalizador actuales cubren la eliminación de métodos `MC-43` documentada y los diagnósticos de obsolescencia de clase `W-083`. Otros esquemas o diagnósticos requieren revisión humana y compatibilidad con adaptadores respaldados por accesorios. Los registros en cuarentena siguen contando bloqueadores, no un certificado de salud limpio. Compruebe las [instrucciones de seguridad actuales](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/security-migration.md) del kit de herramientas al usar una versión diferente.

Si no se ejecutó UCT, el informe muestra **UCT: no intentado** en lugar de un error. Los informes incompletos deben identificar evidencia no disponible como **No evaluada**, conservar recuentos no disponibles como `null` en lugar de como cero y conservar bloqueadores de cuarentena conocidos. La evidencia fallida o no admitida no marca un salto analizado, completo o listo para ejecutarse.

## Aprobaciones y operaciones controladas por personas

- Revise el entorno, la evaluación, el siguiente objetivo y el ámbito de análisis antes del análisis. El kit de herramientas recomienda un destino, pero nunca lo selecciona por usted.
- Aprobar los cambios exactos por separado antes de la ejecución. Ni un informe ni una aprobación de planificación anterior conceden permiso para aplicar correcciones. Una solicitud en un lenguaje sencillo no es una aprobación. Los cambios confidenciales requieren una frase `APPROVE` escrita por usted mismo.
- Haga una copia de seguridad de la base de datos local y del archivo `app/etc/env.php`, incluida la clave de cifrado, antes de cada salto.
- Los cambios del principal y del proveedor se marcan y no se aplican como corrección automática. El análisis de front-end produce una lista de comprobación de revisión en lugar de ediciones automáticas de temas.
- La implementación de la producción, los cambios de infraestructura y las operaciones de clave de cifrado siguen estando bajo control humano.
- Complete y valide un salto aprobado antes de analizar el siguiente. La fase de implementación de `/upgrade-hop-execute` requiere saltos completados y elementos diferidos resueltos o desaprobados.

## Análisis de origen y puerta de seguridad

- La puerta de seguridad analiza los cambios de código propuestos con [!DNL Semgrep] reglas. Estas reglas coinciden con los patrones de código, por lo que no detectan lo siguiente:

  - Datos que fluyen entre archivos.
  - Faltan comprobaciones de control de acceso en las declaraciones solo de GraphQL o SOAP.
  - Falta `ADMIN_RESOURCE`.

  El kit de herramientas no configura el análisis de manchas de [!DNL Psalm], que realiza un seguimiento de las entradas que no son de confianza a través del código. Para usarlo, configúrelo usted mismo [!DNL Psalm]. Ver [Análisis de seguridad en Salmo](https://psalm.dev/docs/security_analysis/).

- La puerta analiza los archivos propuestos, no el proyecto circundante. Un escáner, PHPCS o PHPUnit que falta nunca se cuenta como pasado.
- Los resultados que ya existían en líneas idénticas antes de un cambio se muestran como preexistentes y no bloquean una edición no relacionada. El código nuevo o editado siempre está marcado.
- Los registros de aprobación se almacenan en el proyecto. La puerta rechaza los registros incompletos pero no puede probar que un humano los haya escrito. Mantenga el acceso de escritura del agente lejos de los registros de puerta de seguridad.
- El kit de herramientas no aprovisiona un servidor MCP. Lee y busca archivos de proyecto directamente. Revise su propia configuración de MCP global e IDE, ya que el kit de herramientas nunca lee ni cambia la configuración del directorio particular.

## Credenciales de desarrollador en entornos Docker

Warden, Markshust y DDEV pueden montar el compositor de host `auth.json` y un agente SSH reenviado en el contenedor de PHP. Son credenciales de desarrollo. El código que se ejecuta en el contenedor, como los complementos UCT, PHPCS, PHPUnit y Composer, técnicamente puede llegar a ellos. El kit de herramientas nunca lee, enumera ni imprime estos montajes y utiliza consultas fijas de sólo lectura del Compositor.

Utilice una instancia local o de desarrollo y mantenga las claves aptas para la producción fuera del agente SSH reenviado a él. Si no puede aceptar este riesgo, ejecute los pasos por su cuenta usando el [runbook de actualización](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/docs/upgrade-runbook.md).

## Administración de datos e informes

Los informes son archivos locales del proyecto de Commerce, no un servicio de evaluación alojado. Revise su contenido antes de compartirlo o agregarlo al control de código fuente. Mantenga el código del cliente, las credenciales, los datos personales, las capturas sin procesar y la configuración confidencial fuera de los problemas públicos y la documentación.

El informe de evaluación es únicamente de HTML. La conversión a PDF o DOCX es operada por humanos. El kit de herramientas también registra un registro de auditoría de rutas y hashes, nunca de código fuente, en `.commerce-upgrade/audit-log.jsonl`. Los análisis e informes correctos no establecen la seguridad, compatibilidad o preparación para la producción.

La publicación de archivos no es una transacción entre todos los artefactos. Se puede producir un error después de escribir algunos archivos. Inspeccione el área de trabajo y siga las [instrucciones de recuperación](troubleshooting.md#interrupted-updates-or-publication) en lugar de usar pruebas mixtas o antiguas.

## Licencias y asistencia

El kit de herramientas tiene licencia para [Apache-2.0](https://github.com/adobe/commerce-upgrade-toolkit/blob/main/LICENSE). Su licencia no cubre los servicios de Adobe Commerce o de IA externa y no establece términos de servicio hospedado ni compromisos de soporte.

Consulte el [repositorio del kit de herramientas](https://github.com/adobe/commerce-upgrade-toolkit) para conocer el comportamiento actual y las directrices específicas de la versión.

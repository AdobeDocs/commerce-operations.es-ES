---
title: Directiva de ciclo vital de software
description: Obtenga información acerca de la compatibilidad estándar de Adobe Commerce, la compatibilidad ampliada y el período transitorio de solo seguridad, con fechas de fin de soporte para cada línea de versión.
exl-id: 9ee4ecc8-d893-412a-a605-5a8606a1b9a9
nudge: true
last-update: 2026-12-15
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: d22c483644bb746412e7b05d2589dee4d48f2ce9
workflow-type: tm+mt
source-wordcount: '1589'
ht-degree: 0%
---

# directiva de ciclo vital de Adobe Commerce

Para optimizar la política de ciclo vital de Adobe Commerce y satisfacer las necesidades esenciales de los clientes, Adobe ofrece un período de soporte estándar de tres años a partir de la fecha de disponibilidad general (GA) para cada versión y publica correcciones de calidad durante este período. Para ver las fechas y los detalles sobre el fin de la compatibilidad de software en cada versión, consulte la tabla [Fechas de fin de la compatibilidad](#end-of-support-dates).

Adobe no proporciona correcciones de seguridad y calidad para servicios de terceros y dependencias de software (como PHP y MySQL) que pueden llegar al final de su vida útil mientras los clientes están en el período de soporte de tres años o ampliado para Adobe Commerce. Consulte los [requisitos del sistema](../installation/system-requirements.md) para obtener una lista completa de las tecnologías de terceros probadas y admitidas.

## Soporte estándar

El periodo de soporte estándar de tres años a partir de la fecha de disponibilidad general (GA). El soporte estándar incluye correcciones de calidad, parches de seguridad y soporte total de Adobe Commerce on-call.

- **Correcciones de calidad**: los clientes pueden obtener acceso a las correcciones de calidad poniéndose en contacto con el [Soporte técnico de Adobe Commerce](https://experienceleague.adobe.com/es/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide) o a través del servicio de autoservicio [[!DNL Quality Patches Tool]](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=es).

- **Correcciones de seguridad**: Adobe proporciona correcciones de seguridad mediante [parches de seguridad](versioning-policy.md#security-patch-release) acumulativos durante el período de compatibilidad de tres años. Para las vulnerabilidades críticas con una puntuación alta en el Sistema de puntuación de vulnerabilidades comunes (CVSS), Adobe también publica [correcciones de seguridad críticas aisladas](versioning-policy.md#isolated-critical-security-fix) opcionales.

- **Revisiones**: para problemas de seguridad críticos, como vulnerabilidades de día cero, Adobe proporciona [revisiones](https://support.magento.com/hc/en-us/sections/360003869892-Known-issues-patches-attached-) para todos los clientes en una versión compatible, incluso si no se encuentran en la última versión de revisión o parche de seguridad. Tenga en cuenta que una revisión no es exhaustiva y no aborda todos los problemas de seguridad que se resolverían al actualizar a la última versión.

## Compatibilidad ampliada

- Adobe recomienda a los clientes que se actualicen lo antes posible. Sin embargo, para proporcionar una mayor flexibilidad para alinearse con los planes de actualización y las necesidades comerciales, Adobe ofrece un año de asistencia adicional sin coste adicional para los clientes de Adobe Commerce en las versiones 2.4.6 y 2.4.7. La extensión de soporte incluye parches de calidad y seguridad para la aplicación principal. Adobe no proporciona correcciones de seguridad y calidad para servicios de terceros y dependencias de software durante este período. La compatibilidad ampliada para las versiones de Adobe Commerce 2.4.4 y 2.4.5 finaliza en abril y agosto de 2026, según lo planificado.

>[!NOTE]
>
>Adobe presenta una directiva de actualización de versiones aplicada para Adobe Commerce en la nube para ayudar a cada cliente a permanecer en una plataforma segura y compatible. A partir del **1 de junio de 2027**, Adobe dejará de mantener los entornos de nube que ejecutan versiones de Commerce no compatibles y se verá obligado a tomar las medidas adecuadas para garantizar la seguridad de Adobe Commerce y de sus clientes. Esto incluye la suspensión del tráfico a la infraestructura afectada. Como resultado, tu tienda de comercio electrónico se desconectará. Si se ejecuta en la nube, debe pasar a una versión de Adobe Commerce compatible o migrar a [!DNL Adobe Commerce as a Cloud Service] antes de la fecha de [fin de la compatibilidad extendida](lifecycle-policy.md#end-of-support-dates) publicada para la línea de lanzamiento. Si está en la versión 2.4.4 a 2.4.9, consulte el [Aviso de seguridad y cumplimiento](security-enforcement-policy.md) para ver las acciones específicas y los plazos que se aplican a su entorno.

## Período transitorio solo de seguridad

Un período transitorio único y limitado en el tiempo disponible solo para las versiones 2.4.4, 2.4.5 cuya compatibilidad ampliada finalizó en 2025 o 2026, y 2.4.6 cuya compatibilidad ampliada finaliza el 31 de agosto de 2027. El periodo transitorio solo de seguridad proporciona correcciones de seguridad aisladas limitadas únicamente (sin correcciones de calidad) para 2.4.4 y 2.4.5, y parches -p de solo seguridad para 2.4.6.

Para Adobe Commerce 2.4.6, este periodo se extiende desde el 1 de septiembre de 2027 hasta el 31 de mayo de 2028. Adobe continúa publicando `-p` parches de solo seguridad, como `2.4.6-p24`, `2.4.6-p25` y `2.4.6-p26`, sin nuevas correcciones de calidad. El Soporte de Adobe Commerce no proporciona correcciones para los errores funcionales escalados durante este periodo.
Durante este período:

- Adobe publica parches de seguridad aislados para 2.4.4 y 2.4.5, y `-p` parches de seguridad únicamente para 2.4.6.
- Adobe no proporciona correcciones de calidad, [!DNL Quality Patches Tool] parches o asistencia de ingeniería a través del Soporte técnico de Adobe Commerce.
- Adobe no proporciona correcciones de seguridad para servicios de terceros y dependencias de software durante este período.
- No se garantiza el cumplimiento de PCI. Ver [fin de vida útil de PHP y cumplimiento de PCI](#php-end-of-life-and-pci-compliance).
- Los parches de seguridad aislados solo están disponibles para los clientes de Adobe Commerce, no para Magento Open Source.

>[!IMPORTANT]
>
>El período transitorio de solo seguridad es una excepción única. No se ampliará más allá de las fechas de publicación. Trate el período de solo seguridad como un tiempo de migración, no como un nivel de soporte a largo plazo. Póngase en contacto con el equipo de su cuenta si desea ayuda para crear un plan de migración.

## Fechas de fin de soporte

La siguiente tabla muestra el ciclo de vida completo para cada versión de Adobe Commerce, incluidas las fechas de aplicación de la actualización de la nueva versión para Adobe Commerce en entornos en la nube.

{{$include /help/_includes/templated/release/end-of-support-dates.md}}

## Cronología de soporte

La cronología de soporte mapea los periodos de soporte trimestre a trimestre para cada línea de versión de Adobe Commerce. Utilice las tablas proporcionadas anteriormente en este tema para las fechas de finalización exactas.

Para Adobe Commerce 2.4.6, el tercer trimestre de 2027 incluye una compatibilidad ampliada hasta el 31 de agosto y el inicio del período transitorio solo de seguridad el 1 de septiembre. Los parches de solo seguridad `-p` continúan hasta el 31 de mayo de 2028, sin nuevas correcciones de calidad.

<table style="table-layout:auto">
<thead>
  <tr>
    <th colspan="1"></th>
    <th colspan="4">2022</th>
    <th colspan="4">2023</th>
    <th colspan="4">2024</th>
    <th colspan="4">2025</th>
    <th colspan="4">2026</th>
    <th colspan="4">2027</th>
    <th colspan="4">2028</th>
  </tr>
</thead>
<tbody>
  <tr>
    <td>Commerce</td>
    <td>T1</td>
    <td>T2</td>
    <td>T3</td>
    <td>T4</td>
    <td>T1</td>
    <td>T2</td>
    <td>T3</td>
    <td>T4</td>
    <td>T1</td>
    <td>T2</td>
    <td>T3</td>
    <td>T4</td>
    <td>T1</td>
    <td>T2</td>
    <td>T3</td>
    <td>T4</td>
    <td>T1</td>
    <td>T2</td>
    <td>T3</td>
    <td>T4</td>
    <td>T1</td>
    <td>T2</td>
    <td>T3</td>
    <td>T4</td>
    <td>T1</td>
    <td>T2</td>
    <td>T3</td>
    <td>T4</td>
  </tr>
  <tr>
    <td>2.4.4</td>
    <td></td>
    <td colspan="13" style="background-color:#67ac68;"></td>
    <td colspan="4" style="background-color:#ffd700;"></td>
    <td colspan="5" style="background-color:#FFBF00"></td>
    <td colspan="10"></td>
  </tr>
  <tr>
    <td>2.4.5</td>
    <td colspan="2"></td>
    <td colspan="13" style="background-color:#67ac68;"></td>
    <td colspan="4" style="background-color:#ffd700;"></td>
    <td colspan="4" style="background-color:#FFBF00"></td>
    <td colspan="9"></td>
  </tr>
  <tr>
    <td>2.4.6</td>
    <td colspan="4"></td>
    <td colspan="15" style="background-color:#67ac68;"></td>
    <td colspan="3" style="background-color:#ffd700;"></td>
    <td style="background-color:#ffd700;">Asistencia ampliada hasta el 31 de agosto; solo seguridad a partir del 1 de septiembre</td>
    <td colspan="3" style="background-color:#FFBF00;">Solo seguridad: parches hasta el 31 de mayo de 2028; sin nuevas correcciones de calidad</td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>2.4.7</td>
    <td colspan="9"></td>
    <td colspan="13" style="background-color:#67ac68;"></td>
    <td colspan="4" style="background-color:#ffd700;"></td>
    <td colspan="2"></td>
  </tr>
  <tr>
    <td>2.4.8</td>
    <td colspan="13"></td>
    <td colspan="13" style="background-color:#67ac68;"></td>
    <td colspan="2"></td>
  </tr>
</tbody>
</table>

**Clave**

<table style="table-layout:auto">
 <tbody>
  <tr>
   <td style="background-color:#67ac68;"></td>
   <td>Soporte estándar</td>
  </tr>
  <tr>
   <td style="background-color:#ffd700;"></td>
   <td>Compatibilidad ampliada</td>
  </tr>
    <tr>
   <td style="background-color:#FFBF00;"> </td>
   <td>Correcciones de seguridad extendidas</td>
  </tr>
 </tbody>
</table>

## Dependencias de plataforma

Permanecer en una versión de Commerce compatible también requiere dependencias de plataforma compatibles. Adobe no proporciona correcciones de seguridad y calidad para servicios de terceros y dependencias de software, como MariaDB, OpenSearch, Redis, Valkey, RabbitMQ y otros, que pueden llegar al final de su vida útil mientras esté en el período de soporte de tres años o ampliado de Adobe Commerce. Consulte [Modelo operativo y de seguridad de responsabilidad compartida](../security-and-compliance/shared-responsibility.md) para obtener más información.

Usted es responsable de mantener todas las dependencias de terceros y los servicios de plataforma en versiones compatibles de forma activa. Consulte [Requisitos del sistema](../installation/system-requirements.md) para obtener la lista completa de tecnologías de terceros probadas y admitidas.

>[!IMPORTANT]
>
>La ejecución de versiones de dependencia no admitidas puede provocar una vulnerabilidad de seguridad en la instancia de Cloud que Adobe no puede resolver. En estos casos, Adobe se verá obligado a tomar las medidas adecuadas para mantener la seguridad de la plataforma de Adobe Commerce y de sus clientes. Esto incluye la suspensión del tráfico a la infraestructura afectada. Como resultado, tu tienda de comercio electrónico se desconectará.
>
>Si un entorno sigue sin cumplir los requisitos después de la suspensión del tráfico, Adobe puede finalizar los servicios en la nube e iniciar el proceso de retirada del servicio. Como resultado de la retirada del mercado, todos los datos y activos del entorno de comercio electrónico alojado, incluidas todas las instancias, entornos y ramas, se eliminarán de forma permanente y no se podrán restaurar. Consulte las [acciones y plazos requeridos para proteger los entornos de Commerce](security-enforcement-policy.md) para ver cómo se programan estas actualizaciones y la asistencia disponible durante todo el proceso.

## Fin de vida útil de PHP y cumplimiento de PCI

Usted es responsable de monitorear el estado de soporte de las versiones de PHP usadas en sus entornos.

Las siguientes versiones de PHP usadas por las líneas de versiones de Commerce más antiguas han llegado o llegarán al final de su vida útil, lo que tiene implicaciones directas para el cumplimiento de PCI.

| Versión de PHP | Fecha de finalización de la vida útil | Versiones de Commerce afectadas | Impacto del cumplimiento de PCI |
| ------------- | ------------------ | ---------------------------- | ------------------------ |
| PHP 8.1 | 31 de diciembre de 2025 | 2.4.4, 2.4.5 y 2.4.6 (donde se utiliza PHP 8.1) | El cumplimiento de PCI está en riesgo: ejecutar PHP 8.1 más allá de la fecha de fin de vida útil significa que las vulnerabilidades de seguridad en PHP pueden no recibir correcciones, lo que pone en riesgo el cumplimiento de PCI. Evalúe el estado de cumplimiento y dé prioridad a la actualización. |
| PHP 8.2 | 31 de diciembre de 2026 | 2.4.6 (donde se utiliza PHP 8.2) | Conformidad con PCI en riesgo desde finales de 2026: planee la actualización o migración antes de finales de 2026 para mantener la conformidad con PCI. |

{style="table-layout:auto"}

>[!IMPORTANT]
>
>**Aviso de cumplimiento de PCI:** El cumplimiento de PCI es responsabilidad del comerciante para evaluarlo. Adobe recomienda encarecidamente que los comerciantes de las versiones afectadas consulten con su asesor de seguridad cualificado y den prioridad a la migración a una versión de Commerce compatible y a una versión de PHP compatible lo antes posible. Para ver las cronologías de compatibilidad con PHP, consulte [Versiones compatibles con PHP](https://www.php.net/supported-versions.php) y [Fin de vida útil de PHP](https://www.php.net/eol.php).

## Opciones de actualización y migración

Si su versión se acerca a las fechas de fin de soporte o las supera, actúe ahora. Si permanece en una versión no admitida, su tienda corre el riesgo de sufrir vulnerabilidades de seguridad, problemas de cumplimiento y pérdida de compatibilidad. Adobe proporciona las siguientes rutas para pasar a una versión compatible.

### Ruta recomendada: migrar a Adobe Commerce as a Cloud Service

[!DNL Adobe Commerce as a Cloud Service] es la plataforma de comercio alojada de próxima generación de Adobe y el destino a largo plazo recomendado por Adobe para todos los clientes de Adobe Commerce en la nube.

- Adobe administra automáticamente toda la infraestructura, los parches y las actualizaciones.
- Siempre está en una infraestructura compatible y compatible: la situación de fin de vida útil no se repite.
- Puede acceder a las últimas funciones de Adobe: comercialización con tecnología de IA, arquitectura de tienda componible e integraciones nativas de Adobe Experience Cloud.
- Se eliminan los ciclos de actualización recurrentes.

Póngase en contacto con el equipo de su cuenta de Adobe para comenzar una evaluación de la migración. Consulte [Adobe Commerce as a Cloud Service](https://experienceleague.adobe.com/es/docs/commerce/cloud-service/overview) para obtener información general del producto.

### Ruta alternativa: actualización a una versión compatible de Adobe Commerce en la nube o local

Si no puede migrar a [!DNL Adobe Commerce as a Cloud Service] inmediatamente, puede actualizar a la versión de Adobe Commerce en la nube más reciente y compatible actualmente. Esto le lleva a una pila de infraestructura moderna y totalmente compatible, al tiempo que conserva su modelo de implementación de Commerce en la nube existente.

Tenga en cuenta que esta ruta no elimina las futuras obligaciones de actualización. Los clientes con implementaciones de Adobe Commerce en la nube deben continuar actualizándose a medida que las líneas de versión alcanzan sus fechas de aplicación de actualización de versiones.

<!-- Last updated from includes: 2026-09-17 14:58:18 -->

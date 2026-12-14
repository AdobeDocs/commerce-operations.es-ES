---
title: Programación de lanzamiento del parche
description: Descubra cuándo planea Adobe lanzar parches de seguridad mensuales, correcciones de seguridad críticas aisladas y otros parches para cada línea de versión de Adobe Commerce admitida.
exl-id: ae1e09cd-966f-44a3-9e4d-b90bb838429d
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
source-git-commit: 9fc4df3f46ed65affd2994085f784a795bd3b35d
workflow-type: tm+mt
source-wordcount: '1027'
ht-degree: 3%
---

# Programación de lanzamiento del parche

Adobe se esfuerza continuamente por encontrar el equilibrio adecuado entre hacer que las actualizaciones de los productos sean sencillas y predecibles, y al mismo tiempo ofrecer mejoras más rápidas a los usuarios que las adoptaron por primera vez (consulte [directiva de versiones](versioning-policy.md)).

El propósito de esta programación es proporcionar fechas para cuándo Adobe planea anunciar el lanzamiento de [parches](versioning-policy.md#patch-release) para cada línea de lanzamiento compatible de la aplicación principal de Adobe Commerce PHP. Las versiones de parches son oportunidades para actualizar la base de código principal a fin de mantener la seguridad, la fiabilidad y el rendimiento de su plataforma.

>[!NOTE]
>
>Para obtener más información sobre las nuevas características, la infraestructura en la nube y las versiones de extensibilidad, consulte la [documentación de la versión de Adobe Commerce Services](https://experienceleague.adobe.com/es/docs/commerce/user-guides/release-information/release-notes-all).

Además de los parches de calidad, seguridad y beta programados que se enumeran en esta página, Adobe proporciona acceso a [parches individuales](versioning-policy.md#individual-patch) mediante la [Herramienta de parches de calidad](../tools/quality-patches-tool/usage.md). La herramienta le permite aplicar, revertir y ver información general sobre todos los parches individuales que están disponibles para la versión instalada de Adobe Commerce.

Las versiones de parches de Adobe Commerce se publican en función de las siguientes directrices:

- **Correcciones de seguridad críticas aisladas**: a partir de enero de 2027, Adobe lanzará [correcciones de seguridad críticas aisladas](versioning-policy.md#isolated-critical-security-fix) en una cadencia mensual para las líneas de lanzamiento de soporte estándar o extendido. Adobe emitirá estas correcciones **solo en meses cuando se deban abordar vulnerabilidades críticas con una puntuación alta en el sistema de puntuación de vulnerabilidad común (CVSS)**. En meses no se lanzarán correcciones de seguridad críticas aisladas sin estas vulnerabilidades. Para garantizar que las vulnerabilidades críticas se puedan solucionar lo antes posible, Adobe publica estas correcciones aisladas, además de las versiones de seguridad acumulativa &quot;-p&quot;. Los clientes pueden aplicarlos con prontitud para obtener protección provisional mientras se preparan para instalar la versión completa de seguridad acumulativa.

- **Parche de seguridad aislado**: a partir de enero de 2027, los [parches de seguridad](versioning-policy.md#isolated-security-patch) individuales y no acumulativos solo se lanzarán para Adobe Commerce 2.4.4 y 2.4.5 durante sus respectivos [períodos transitorios de solo seguridad](lifecycle-policy.md#security-only-transitional-period), una vez que finalice el soporte extendido. Estos parches proporcionan correcciones de seguridad limitadas y no incluyen correcciones de calidad. Los clientes deben estar en la última versión de parches de seguridad (la última versión `-p`) para su línea de versiones, ya que los parches de seguridad aislados se prueban exclusivamente en esa versión.

- **Parches de seguridad**: a partir de enero de 2027, [los parches de seguridad](versioning-policy.md#security-patch-release) (`-p` versiones) se lanzarán mensualmente para todas las líneas de la versión de Adobe Commerce en [soporte estándar o extendido](lifecycle-policy.md). Estos parches acumulativos incluyen todas las revisiones de seguridad, cumplimiento y calidad publicadas anteriormente para la línea de versiones aplicable. Para garantizar que las vulnerabilidades críticas se puedan solucionar lo antes posible, Adobe publica correcciones de seguridad críticas aisladas, además de los parches de seguridad acumulativos si corresponde.

- **Parche**: anualmente se lanza un [parche](versioning-policy.md#patch-release) completo para la línea de versión Adobe Commerce 2.4.x LTS (período de compatibilidad de 3 años).


- **Parches de Beta**: se lanza anualmente uno de [parches beta](versioning-policy.md#beta-patch-release) para la línea de versión Adobe Commerce 2.4.x LTS.

Consulte los siguientes calendarios para obtener más información. Las versiones con arreglo a la política existente siguen el calendario de 2026. En noviembre o diciembre de 2026 no se lanzaron parches de seguridad aislados. El calendario de 2027 muestra la cadencia mensual `-pN` que comienza en enero de 2027.

>[!BEGINTABS]

>[!TAB 2026]

<!-- The draw.io source for the following image is located here: /help/assets/release/release-calendar.drawio -->

![Calendario de la versión de Adobe Commerce de 2026 que muestra parches de seguridad y parches de seguridad aislados por mes, sin parches de seguridad aislados publicados en noviembre o diciembre. A continuación aparece una tabla con la misma información.](../assets/release/release-calendar.png)

+++Ver el calendario de 2026 como una tabla

| Fecha de lanzamiento | Versión | Parches de seguridad | Parches de seguridad aislados |
| --- | --- | --- | --- |
| Enero | Ninguno | Ninguno | Ninguno liberado |
| Febrero | Ninguno | Ninguno | Ninguno liberado |
| Marzo de 10 | 2.4.9-beta1 | 2.4.8-p4, 2.4.7-p9, 2.4.6-p14, 2.4.5-p16, 2.4.4-p17 | Ninguno |
| Abril de 14 | Ninguno | Ninguno | Ninguno liberado |
| Mayo de 12 | 2.4.9 | 2.4.8-p5, 2.4.7-p10, 2.4.6-p15, 2.4.5-p17, 2.4.4-p18 | Ninguno |
| 9 de junio | Ninguno | Ninguno | Ninguno programado |
| Julio de 14 | Ninguno | Ninguno | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 11 de agosto | Ninguno | Ninguno | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 8 de septiembre | Ninguno | Ninguno | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| 13 de octubre | 2.4.10-alpha | Ninguno | 2.4.9, 2.4.8, 2.4.7, 2.4.6, 2.4.5, 2.4.4 |
| Noviembre de 10 | Ninguno | Ninguno | No se han lanzado parches de seguridad aislados. |
| 8 de diciembre | Ninguno | Ninguno | No se han lanzado parches de seguridad aislados. |

+++

>[!TAB 2027]

<!-- The draw.io source for the following image is located here: /help/assets/release/release-calendar-2027.drawio -->

![Calendario de la versión de Adobe Commerce de 2027 que muestra parches de seguridad mensuales, correcciones de seguridad críticas aisladas opcionales y parches de seguridad aislados para las versiones 2.4.4 y 2.4.5. A continuación aparece una tabla con la misma información.](../assets/release/release-calendar-2027.png)

>[!NOTE]
>
>Adobe Commerce `2.4.6-p24` en septiembre y `2.4.6-p25` en octubre son versiones de solo seguridad y no proporcionan nuevas correcciones de calidad. El período transitorio solo de seguridad de 2.4.6 abarca desde el 1 de septiembre de 2027 hasta el 31 de mayo de 2028.

+++Ver el calendario de 2027 como una tabla

Las correcciones de seguridad críticas aisladas se pueden publicar cuando corresponda para líneas de versión en soporte estándar o extendido.

| Fecha de lanzamiento | Versión | Parches de seguridad | Parches de seguridad aislados | Correcciones de seguridad críticas aisladas |
| --- | --- | --- | --- | --- |
| Enero de 12 | Ninguno | 2.4.9-p1, 2.4.8-p6, 2.4.7-p11, 2.4.6-p16 | 2.4.5, 2.4.4 | Si procede |
| 8 de febrero | Ninguno | 2.4.9-p2, 2.4.8-p7, 2.4.7-p12, 2.4.6-p17 | 2.4.5, 2.4.4 | Si procede |
| Marzo de 9 | Ninguno | 2.4.9-p3, 2.4.8-p8, 2.4.7-p13, 2.4.6-p18 | 2.4.5, 2.4.4 | Si procede |
| Abril de 13 | 2.4.10-beta1 | 2.4.9-p4, 2.4.8-p9, 2.4.7-p14, 2.4.6-p19 | 2.4.5, 2.4.4 | Si procede |
| Mayo de 11 | Ninguno | 2.4.9-p5, 2.4.8-p10, 2.4.7-p15, 2.4.6-p20 | 2.4.5, 2.4.4 | Si procede |
| 8 de junio | 2.4.10 | 2.4.9-p6, 2.4.8-p11, 2.4.7-p16, 2.4.6-p21 | Ninguno | Si procede |
| Julio de 13 | Ninguno | 2.4.10-p1, 2.4.9-p7, 2.4.8-p12, 2.4.7-p17, 2.4.6-p22 | Ninguno | Si procede |
| 10 de agosto | Ninguno | 2.4.10-p2, 2.4.9-p8, 2.4.8-p13, 2.4.7-p18, 2.4.6-p23 | Ninguno | Si procede |
| 14 de septiembre | Ninguno | 2.4.10-p3, 2.4.9-p9, 2.4.8-p14, 2.4.7-p19, 2.4.6-p24 | Ninguno | Si procede |
| 12 de octubre | Ninguno | 2.4.10-p4, 2.4.9-p10, 2.4.8-p15, 2.4.7-p20, 2.4.6-p25 | Ninguno | Si procede |
| Noviembre de 9 | Ninguno | Ninguno | Ninguno | Si procede |
| 14 de diciembre | Ninguno | Ninguno | Ninguno | Si procede |

+++

>[!ENDTABS]

>[!NOTE]
>
>Los parches de asistencia extendida solo están disponibles para los clientes de Adobe Commerce en las líneas de versión de asistencia extendida. A partir de enero de 2027, los parches de seguridad aislados solo estarán disponibles para los clientes de Adobe Commerce en las líneas de versión en el [período de transición solo de seguridad](lifecycle-policy.md#security-only-transitional-period).

## Canales de notificación de versiones

Adobe notifica a los clientes sobre las nuevas versiones de parches a través de los siguientes canales:

- [Boletines y avisos de seguridad de Adobe](https://www.adobe.com/trust/security/bulletins-and-advisories.html)
- Correo electrónico
- Alertas en el producto

>[!NOTE]
>
> Para ver las fechas de lanzamiento de cada versión secundaria, revisión y de seguridad, y las fechas de fin de la compatibilidad regular, consulte [Versiones publicadas](/help/release/versions.md).

---
title: Política de parches de seguridad
description: Obtenga información sobre los parches de seguridad mensuales de Adobe Commerce, las correcciones de seguridad críticas aisladas y los parches de seguridad aislados, y cómo aplicar cada actualización.
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: b5f00040-57a0-4a6d-a39e-383b1936c2c9
    internal-label: Compliance
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
subfeature_v2:
  - id: f2261633-201d-46c5-8a66-999e70527a83
    internal-label: PCI
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 4ccfba681106c8eae3da2589dd68335293c0771f
workflow-type: tm+mt
source-wordcount: '1173'
ht-degree: 0%
---
# Política de parches de seguridad

A partir de enero de 2027, Adobe Commerce proporcionará correcciones de seguridad según la fase de ciclo de vida de cada línea de versión:

- **Compatibilidad estándar o extendida:** Versiones mensuales acumulativas de parches de seguridad (`-pN`), entregadas a través del Compositor. Cuando existe una vulnerabilidad crítica con una puntuación alta en el Sistema de puntuación de vulnerabilidad común (CVSS), Adobe también publica correcciones de seguridad críticas aisladas opcionales.
- **Período de transición solo de seguridad:** Parches de seguridad aislados limitados y no acumulativos para Adobe Commerce 2.4.4 y 2.4.5, disponibles solamente durante el [período de transición solo de seguridad](lifecycle-policy.md#security-only-transitional-period) de cada línea de versión, después de que finalice el soporte extendido. Adobe Commerce 2.4.6 recibe `-pN` versiones de solo seguridad en su lugar durante su período de transición.

## Versiones mensuales de parches de seguridad

A partir de enero de 2027, Adobe lanzará mensualmente parches de seguridad para las líneas de lanzamiento de compatibilidad estándar o ampliada como paquetes de Compositor con versiones, identificados por el sufijo `-pN`.

Estas versiones acumulativas incluyen todas las revisiones de seguridad, cumplimiento y calidad publicadas anteriormente para la línea de versiones aplicable. Los clientes deben actualizar a la última versión del parche de seguridad para mantener la línea de base de seguridad actual.

Los parches de seguridad de soporte ampliado solo están disponibles para los clientes de Adobe Commerce, no para las instalaciones de Magento Open Source.

Adobe Commerce 2.4.6 sigue recibiendo versiones de `-pN` solo de seguridad desde el 1 de septiembre de 2027 hasta el 31 de mayo de 2028, durante su período transitorio de solo seguridad, en lugar de parches de seguridad aislados. Adobe no proporciona nuevas correcciones de calidad para esta línea de versión durante ese período, incluidas correcciones para errores funcionales escalados a través del Soporte de Adobe Commerce.

## Correcciones de seguridad críticas aisladas

A partir de enero de 2027, Adobe lanzará [correcciones de seguridad críticas aisladas](versioning-policy.md#isolated-critical-security-fix) mensualmente para las líneas de lanzamiento de soporte estándar o extendido cuando una vulnerabilidad tenga una puntuación CVSS de 9,0 o superior. La aplicación es opcional y la versión `-pN` correspondiente incluye cada corrección. No reemplazan la actualización a la última versión de `-pN`. Durante el período de transición solo de seguridad, Adobe Commerce 2.4.4 y 2.4.5 reciben parches de seguridad aislados en su lugar, mientras que 2.4.6 recibe versiones de `-pN` solo de seguridad.

## Parches de seguridad aislados durante el período de transición de solo seguridad

A partir de enero de 2027, los parches de seguridad aislados solo estarán disponibles para Adobe Commerce 2.4.4 y 2.4.5 durante sus respectivos [períodos transitorios de solo seguridad](lifecycle-policy.md#security-only-transitional-period), una vez que finalice el soporte extendido.

Un parche de seguridad aislado contiene únicamente el código necesario para resolver una o más vulnerabilidades de seguridad específicas, que se entrega como un archivo de diferenciación de código específico en lugar de como un paquete completo de Compositor.

Durante este período, los parches de seguridad aislados reemplazan las versiones mensuales de `-pN` para la línea de versión elegible. No son acumulativos: cada archivo contiene solo sus correcciones especificadas y los clientes deben aplicar todos los archivos aplicables en la secuencia requerida.

| Línea de versión de Adobe Commerce | Fin del período transitorio de solo seguridad |
| --- | --- |
| 2.4.4 | 31 de mayo de 2027 |
| 2.4.5 | 31 de mayo de 2027 |

El periodo transitorio de solo seguridad es una excepción única y limitada en el tiempo después de que finalice la compatibilidad ampliada de cada línea de versión apta. Proporciona parches de seguridad aislados para Adobe Commerce 2.4.4 y 2.4.5, y `-pN` versiones de solo seguridad para 2.4.6. Ninguno de los métodos de envío incluye correcciones de calidad durante este periodo.

## Aplicar actualizaciones de seguridad

Los siguientes procedimientos se aplican a partir de enero de 2027, según el estado de asistencia de la línea de versión.

### Líneas de liberación en soporte estándar o extendido

1. Revise la [programación de versiones](schedule.md), el boletín de seguridad y las notas de la versión de su línea de lanzamiento.

1. Actualice a la última versión mensual de `-pN` mediante Composer, siguiendo las [instrucciones de actualización de parches de seguridad](../upgrade/implementation/perform-upgrade.md#example---security-patch).

1. Valide la actualización en el ensayo antes de implementarla en la producción.

>[!NOTE]
>
>A partir de enero de 2027, si no puede implementar inmediatamente la versión acumulativa de `-pN`, puede aplicar opcionalmente la corrección de seguridad crítica aislada correspondiente. La misma corrección se incluye en esa versión de `-pN`.

### Liberar líneas en el período transitorio de solo seguridad

Para Adobe Commerce 2.4.6, actualice a la última versión de solo seguridad `-pN` mediante Composer, siguiendo las [instrucciones de actualización de parches de seguridad](../upgrade/implementation/perform-upgrade.md#example---security-patch). Valide la actualización en el ensayo antes de implementarla en la producción.

Las siguientes instrucciones de parches de seguridad aislados se aplican solo a Adobe Commerce 2.4.4 y 2.4.5:

1. **Confirmar elegibilidad.** Compruebe que la línea de lanzamiento se encuentra dentro de su período transitorio de solo seguridad.
1. **Revise el boletín de seguridad y las instrucciones de instalación.** Identifique las vulnerabilidades, los componentes y los requisitos previos de los parches afectados.
1. **Confirmar la versión de línea de base.** Los parches de seguridad aislados se prueban exclusivamente en la última versión de parches de seguridad (la última versión `-p`) de la línea de versión aplicable. Actualice a esa línea base antes de aplicar parches aislados.
1. **Comprobar correcciones instaladas.** Use la [Herramienta de versión de Commerce](../tools/commerce-version-tool/intro.md) para identificar las revisiones instaladas y las que faltan. Los clientes de la nube también deben revisar los [parches de nube para la versión de Commerce](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/release-notes/cloud-patches#latest) que tienen instalados antes de aplicar manualmente una corrección que puede que ya se haya incluido.
1. **Aplicar todos los parches aplicables que faltan en la secuencia.** Siga las instrucciones de instalación y utilice los archivos que coincidan con las versiones de los componentes instalados. La aplicación únicamente del parche aislado más reciente no incluye correcciones anteriores.
1. **Validar e implementar.** Realice pruebas en el entorno de ensayo, implemente mediante el proceso de cambio normal y compruebe el estado del parche resultante.

## Preguntas más frecuentes

Las siguientes respuestas explican cómo difieren las versiones mensuales de parches de seguridad, las correcciones de seguridad críticas aisladas y los parches de seguridad aislados.

### ¿Las líneas de versión compatibles reciben parches de seguridad aislados en 2027?

No. A partir de enero de 2027, las líneas de versión de compatibilidad estándar o extendida recibirán `-pN` revisiones de seguridad acumulativas mensuales, además de correcciones de seguridad críticas aisladas opcionales. Hasta entonces, la directiva de revisión de seguridad aislada existente permanece en vigor, con versiones posteriores al [calendario de 2026](schedule.md).

### ¿En qué se diferencian las correcciones de seguridad críticas aisladas de las revisiones de seguridad aisladas?

A partir de enero de 2027, las correcciones de seguridad críticas aisladas proporcionarán correcciones opcionales de actualización única para líneas de versión estándar o extendidas, y la versión `-pN` correspondiente las incluirá. Se lanzarán solo para vulnerabilidades con una puntuación CVSS de 9,0 o superior. En virtud de esta directiva, los parches de seguridad aislados solo son válidos para Adobe Commerce 2.4.4 y 2.4.5 durante sus períodos transitorios de solo seguridad. Estas dos líneas de versión no reciben nuevas versiones de `-pN`. Adobe Commerce 2.4.6 recibe `-pN` solo de seguridad durante su período de transición en su lugar.

### ¿Recibe cada línea de versión anterior parches de seguridad aislados?

No. A partir de enero de 2027, los requisitos se limitarán a Adobe Commerce 2.4.4 y 2.4.5 durante sus períodos transitorios de solo seguridad publicados, una vez que finalice la compatibilidad ampliada de cada línea de versión.

### ¿Puedo esperar una versión acumulativa en lugar de aplicar parches de seguridad aislados?

Para Adobe Commerce 2.4.4 y 2.4.5, las correcciones se entregan mediante parches de seguridad aislados en lugar de versiones acumulativas `-pN` mensuales durante el período transitorio de solo seguridad. No suponga que una versión acumulativa posterior incluye estas correcciones para cualquiera de las líneas de versión. Aplique todos los parches aislados de seguridad aplicables o actualice a una versión compatible. Adobe Commerce 2.4.6 recibe `-pN` solo de seguridad durante su período de transición en su lugar.

### ¿La aplicación de parches de seguridad aislados amplía el ciclo de vida de mi línea de lanzamiento?

No. La aplicación de parches no cambia la fecha de finalización de la publicación. Las versiones de parches de seguridad aisladas se detienen al final del período transitorio de solo seguridad.

### ¿Elimina este cambio los hotfixes de emergencia?

No. Las revisiones de emergencia son un tipo de parche independiente que se rige por la [directiva de versión de Adobe Commerce](versioning-policy.md#hotfix). Este cambio se refiere al envío de actualizaciones de seguridad programadas.

## Recursos relacionados

- [directiva de ciclo vital de Adobe Commerce](lifecycle-policy.md)
- [directiva de versión de Adobe Commerce](versioning-policy.md)
- [Programación de lanzamiento del parche](schedule.md)
- [Herramienta Versión de Commerce](../tools/commerce-version-tool/intro.md)
- [Boletines y avisos de seguridad de Adobe](https://www.adobe.com/trust/security/bulletins-and-advisories.html)

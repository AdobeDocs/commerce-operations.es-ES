---
source-git-commit: 0fa8a885d45d7b1565461de3a74aa619f22fa988
workflow-type: tm+mt
source-wordcount: '482'
ht-degree: 0%
---
# Acerca de los parches de seguridad de Adobe Commerce

**Corrección de errores de seguridad**: Un cambio en el código de software que resuelve un problema de seguridad identificado y proporciona los resultados esperados en un área de producto afectada. Estas correcciones suelen ser compatibles con versiones anteriores.

**Mejora de seguridad**: Una mejora de software o un cambio de configuración para mejorar la seguridad de forma proactiva dentro de la aplicación. Estas mejoras de seguridad ayudan a abordar los riesgos de seguridad que afectan a la postura de seguridad de la aplicación de Adobe Commerce, pero que pueden ser incompatibles con versiones anteriores.

Con las versiones de parches de seguridad, puede mantener su sitio más seguro sin aplicar correcciones y mejoras de calidad adicionales que se incluyen en una versión de parche completa. Las versiones de parches de seguridad se anexan con &#39;-pN&#39;, donde N es la versión de parche incremental que comienza con 1 (por ejemplo, 2.3.5-p1). Las versiones de parches de seguridad también pueden incluir revisiones necesarias para solucionar problemas críticos que afectan a la aplicación de Adobe Commerce.

Las versiones de parches de seguridad también pueden incluir cambios relacionados con el cumplimiento que son necesarios para garantizar que la aplicación de Adobe Commerce pueda cumplir los requisitos de cumplimiento. Estos cambios pueden introducir cambios incompatibles con versiones anteriores y son necesarios para garantizar que todas las líneas de versión admitidas sigan siendo compatibles.

Cada versión del parche de seguridad se basa en la versión completa anterior del parche. Contiene correcciones de calidad y seguridad de versiones anteriores de parches y correcciones de seguridad creadas entre la versión anterior completa de parches y la versión de parches de seguridad.

{{$include /help/_includes/release-notes/extended-support-policy-note.md}}

## Corrección de seguridad crítica aislada

Una corrección de seguridad crítica aislada es una corrección dirigida y no acumulativa que contiene una única actualización de seguridad para una vulnerabilidad crítica con una puntuación alta en el Sistema de puntuación de vulnerabilidad común (CVSS). A partir de enero de 2027, Adobe lanzará estas correcciones mensualmente para las líneas de lanzamiento de compatibilidad estándar o extendida, pero solo cuando existan estas vulnerabilidades. Puede utilizarlas cuando no pueda implementar inmediatamente la versión completa de `-pN`. Una corrección soluciona únicamente la vulnerabilidad especificada y no reemplaza la actualización a la última versión acumulativa de `-pN`. Solo se aplica a la versión `-p` inmediatamente anterior para la misma línea de versión.

Durante el período transitorio de solo seguridad, Adobe Commerce 2.4.4 y 2.4.5 reciben parches de seguridad aislados en su lugar. Adobe Commerce 2.4.6 recibe versiones de `-pN` solo de seguridad, sin nuevas correcciones de calidad.

## Parche de seguridad aislado

Los parches de seguridad aislados son archivos de parches independientes no acumulativos que incluyen correcciones solo para una o más vulnerabilidades de seguridad, sin ninguna actualización de funciones ni cambio de seguridad adicionales.


A partir de enero de 2027, Adobe solo lanzará parches de seguridad aislados para Adobe Commerce 2.4.4 y 2.4.5, una vez que cada línea de versión entre en su [período transitorio de solo seguridad](/help/release/lifecycle-policy.md#security-only-transitional-period). Las líneas de versión de soporte estándar o extendido recibirán, en su lugar, versiones mensuales acumulativas de parches de seguridad. Los detalles sobre las vulnerabilidades se proporcionan en el boletín de seguridad asociado, que vincula a un artículo de Knowledge Base (KB) con instrucciones para aplicar el parche e información adicional.

Para aplicar una revisión de seguridad aislada, los clientes deben estar en la última versión de revisión de seguridad (la última versión `-p`) de su línea de versión, ya que las revisiones de seguridad aisladas se prueban exclusivamente en esa versión.

Consulte [Avisos y boletines de seguridad de Adobe](https://www.adobe.com/trust/security/bulletins-and-advisories.html) para obtener las últimas actualizaciones de seguridad disponibles para Adobe Commerce.

---
title: Información general de [!DNL Upgrade Compatibility Tool]
description: Obtenga información acerca de [!DNL Upgrade Compatibility Tool] y cómo puede ayudarle con su proyecto de Adobe Commerce.
exl-id: 9493406a-1690-462b-b119-1b685b026c0b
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
source-git-commit: 81004b66138185cccf07fd502a770cd30f33e9ad
workflow-type: tm+mt
source-wordcount: '390'
ht-degree: 0%
---
# Información general de guía

{{commerce-only}}

Esta guía está dirigida a administradores e ingenieros de software de Adobe Commerce. Incluye información detallada acerca de la instalación de [!DNL Upgrade Compatibility Tool], así como su configuración y administración. Supone una comprensión básica de la configuración y la funcionalidad principales de Commerce.

## Información general de [!DNL Upgrade Compatibility Tool]

[!DNL Upgrade Compatibility Tool] es una herramienta que compara una instancia personalizada de Adobe Commerce con una versión específica analizando todos los módulos y el código principal instalados en ella. Devuelve una lista de problemas, errores y advertencias críticos que deben solucionarse antes de actualizar a una versión más reciente de Adobe Commerce.

## Usar [!DNL Upgrade Compatibility Tool]

Puede usar el(la) [!DNL Upgrade Compatibility Tool] mediante:

- Como herramienta independiente [interfaz de línea de comandos](../upgrade-compatibility-tool/run.md). Para obtener la lista completa de comandos disponibles, vea la referencia [`bin/uct` &#x200B;](../../tools/reference/uct.md).
- Integrando [!DNL Upgrade Compatibility Tool] con [[!DNL Site-Wide Analysis Tool]](../upgrade-compatibility-tool/integrate-analysis-tool.md).
- Una configuración de ejecución dentro del [complemento Magento PHPStorm](../upgrade-compatibility-tool/run-configuration-phpstorm-plugin.md).

Para realizar actualizaciones guiadas por IA de Adobe Commerce en la infraestructura en la nube (PaaS), use [Commerce Upgrade Toolkit](../commerce-upgrade-toolkit/overview.md), disponible actualmente en versión beta. El kit de herramientas utiliza los resultados de [!DNL Upgrade Compatibility Tool] (UCT) para admitir la evaluación de la actualización, la planificación y los cambios aprobados por el desarrollador. Complementa a la UCT en lugar de reemplazarla.

## Flujo de trabajo

El diagrama siguiente muestra los posibles flujos de trabajo al ejecutar [!DNL Upgrade Compatibility Tool]:

![[!DNL Upgrade Compatibility Tool] diagrama](../../assets/upgrade-guide/uct-diagram-v5.png)

## Demostración de [!DNL Upgrade Compatibility Tool]

Vea este vídeo para obtener más información acerca de [!DNL Upgrade Compatibility Tool]:

>[!VIDEO](https://video.tv.adobe.com/v/344382?captions=spa&quality=12)

## Ayudar a mejorar [!DNL Upgrade Compatibility Tool]

Si necesita información o tiene preguntas que no se tratan en esta guía, utilice los siguientes recursos:

Para conectarse con el equipo [!DNL Upgrade Compatibility Tool], póngase en contacto con nosotros en el canal de Slack de ingeniería [#upgrade-compatibility-tool](https://magentocommeng.slack.com/archives/C019Y143U9F). Queremos escuchar sus comentarios, problemas y sugerencias para ayudarnos a mejorar la herramienta.

[!DNL Upgrade Compatibility Tool] usa reglas definidas en nuestros [estándares de codificación](https://developer.adobe.com/commerce/php/coding-standards/) para garantizar que su proyecto sigue las prácticas recomendadas de Adobe Commerce y para ayudarle a mejorar y ampliar [!DNL Upgrade Compatibility Tool].

Consulte el tema [Contribute](https://developer.adobe.com/commerce/php/coding-standards/contributing) para obtener más información sobre cómo contribuir con estándares de codificación.

## Recursos

Consulte los siguientes recursos para comprender mejor las actualizaciones de Adobe Commerce:

- La [guía de actualización](../overview.md) proporciona información general sobre el recorrido de actualización típico de Adobe Commerce y las prácticas recomendadas a lo largo de ese recorrido.
- La página [próximas versiones](/help/release/schedule.md) proporciona las fechas para las versiones programadas y próximas.
- La página [recursos de la comunidad](https://developer.adobe.com/commerce/contributor/community/) se encuentra aquí para iniciar discusiones o encontrar más información.
- Consulte la página [herramientas relacionadas](../upgrade-compatibility-tool/related-tools.md) para obtener herramientas útiles en su recorrido de actualización habitual.

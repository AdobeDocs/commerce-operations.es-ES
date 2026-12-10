---
title: '[!DNL Site-Wide Analysis Tool]'
description: Obtenga información acerca de la herramienta [!DNL Site-Wide Analysis], sus usos, el proceso de instalación y cómo obtener acceso
exl-id: 32774040-d322-43d6-9c26-c340a0ab58a9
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
source-git-commit: 10f9c85ddd73e1ddb8e24c709c4587ad41d3712f
workflow-type: tm+mt
source-wordcount: '653'
ht-degree: 2%
---
# [!DNL Site-Wide Analysis Tool]

>[!IMPORTANT]
>
>A partir del 23 de abril de 2024, [!DNL Site-Wide Analysis Tool] se retirará del mercado para todos los clientes locales de Adobe Commerce.

Esta guía proporciona información general integral de [!DNL Site-Wide Analysis Tool]. Describe los usos, las instrucciones paso a paso para la instalación y cómo acceder a la herramienta.

## ¿Qué es [!DNL Site-Wide Analysis Tool]?

[!DNL Site-Wide Analysis Tool] es una herramienta de autoservicio proactiva y un repositorio central que incluye información detallada del sistema y recomendaciones para garantizar la seguridad y la operabilidad de la instalación de Adobe Commerce. Proporciona monitorización del rendimiento, informes y consejos en tiempo real las 24 horas del día, los 7 días de la semana para identificar posibles problemas y una mejor visibilidad de las configuraciones de salud, seguridad y aplicaciones del sitio. Ayuda a reducir el tiempo de resolución y a mejorar la estabilidad y el rendimiento del sitio.

>[!NOTE]
>
>Después de aplicar una recomendación, puede tardar unos días en actualizarse en el panel de herramientas de análisis de todo el sitio o en el informe generado.
>
>El [!DNL Site-Wide Analysis Tool] informa sobre datos de nivel de sistema. Para obtener informes sobre los datos de productos, ventas, marketing y otras aplicaciones de comercio de Adobe Commerce, consulte [Informes de Adobe Commerce](https://experienceleague.adobe.com/es/docs/commerce-admin/start/reporting/reports-menu).

![Panel de herramientas de análisis en todo el sitio](../../assets/tools/swat-dashboard.png){width="700" zoomable="yes"}

Vea este [vídeo de introducción](https://www.youtube.com/watch?v=KW2R8ki_RG4) para obtener más información.

## Información general de herramientas

- **Tablero**
  - Muestra el estado general del sistema con notificaciones de problemas detectados y recomendaciones específicas por prioridad.<br>
    También incluye un gráfico histórico para rastrear cómo cambia el estado del sitio web con el paso del tiempo.
  - Muestra **[!UICONTROL Security Center Widget]** que proporciona vínculos a los siguientes recursos:
    - [Tech [!DNL Stack] Cumplimiento de la versión con [!DNL end of life (EOL)]](/help/installation/system-requirements.md)
    - [Boletín de seguridad de Adobe](https://www.adobe.com/trust/security/bulletins-and-advisories.html)
    - [Recomendaciones de  [!DNL Security Scan Tool]](https://experienceleague.adobe.com/es/docs/commerce-admin/systems/security/security-scan)
    - [[!DNL Site-Wide Analysis Tool] recomendaciones de seguridad de prácticas recomendadas](/help/tools/site-wide-analysis-tool/recommendations.md)

- **Información**: proporciona información de contacto del cliente y un resumen de los tickets actuales, con información detallada sobre cada producto de Adobe Commerce instalado.

- **Recommendations**: proporciona una puntuación de índice de estado de [SWAT](swat-health-index.md) para realizar un seguimiento del estado del sitio y enumera recomendaciones basadas en las prácticas recomendadas para resolver los problemas detectados en el sitio:
  - Para los cambios que requieren una actualización de la infraestructura, envíe una solicitud de asistencia.
  - Para los cambios que requieran una actualización de la aplicación, realice los cambios usted mismo.
  - Para cambios que requieran intervención manual como una [implementación de código](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/architecture/pro-develop-deploy-workflow#deployment-workflow), pídale ayuda al administrador del sistema o a los desarrolladores.

- **Excepciones**: enumera los errores producidos por la aplicación debido a condiciones anómalas sin un controlador de errores.

- **Extensiones**: enumera todas las extensiones de terceros y bibliotecas de terceros.

- **Parches**: integrado con [!DNL Quality Patches Tool], proporciona una lista de todos los parches disponibles específicos para su instancia de Adobe Commerce.

## Integraciones con otras herramientas de soporte de Adobe Commerce

Vea información importante sobre el sitio en un solo lugar. [!DNL Site-Wide Analysis Tool] le permite obtener acceso directo a la información de [!UICONTROL Security Center Widget], [!DNL Upgrade Compatibility Tool] y [!DNL Managed Alerts].

- **[!UICONTROL Security Center Widget]** - Muestra información de seguridad para el sitio.<br>
La información de seguridad incluye [Cumplimiento técnico [!DNL Stack] de la versión con [!DNL end of life (EOL)]](/help/installation/system-requirements.md), [Adobe Security Bulletin](https://www.adobe.com/trust/security/bulletins-and-advisories.html), [Recommendations from the [!DNL Security Scan Tool]](https://experienceleague.adobe.com/es/docs/commerce-admin/systems/security/security-scan), and [[!DNL Site-Wide Analysis Tool] Recomendaciones de seguridad de prácticas recomendadas](/help/tools/site-wide-analysis-tool/recommendations.md).

  [[!DNL Security Scan Tool]](https://experienceleague.adobe.com/es/docs/commerce-admin/systems/security/security-scan) proporciona a los clientes de Adobe Commerce y Magento Open-Source información en tiempo real sobre la postura de seguridad de su tienda mediante la detección proactiva de malware y la alerta si su tienda está en peligro.

- **[[!DNL Upgrade Compatibility Tool]](../../upgrade/upgrade-compatibility-tool/overview.md)**: comprueba la instancia de Adobe Commerce en relación con la versión de actualización e indica los problemas, errores y advertencias críticos que se deben corregir antes de la actualización. Abordar estos problemas optimiza el proceso de actualización&quot;.

- **[[!DNL Managed Alerts]](/help/tools/managed-alerts-for-adobe-commerce/managed-alerts-for-magento-commerce.md)**: supervise las métricas clave (CPU, rendimiento de la aplicación, disco, memoria y estado de la base de datos) y proporcione pasos claros de solución de problemas para ayudar a los comerciantes a adelantarse a los problemas y evitar el tiempo de inactividad.

## ¿Para quién es esta guía?

Comerciantes y socios que deseen tener una mayor visibilidad de sus sitios web de Adobe Commerce. Permite a los comerciantes mejorar la experiencia de sus clientes y estar más alineados con las recomendaciones de las mejores prácticas y los problemas básicos.

## Demostración de [!DNL Site-Wide Analysis Tool]

Vea este vídeo para obtener más información acerca de [!DNL Site-Wide Analysis Tool]:

>[!VIDEO](https://video.tv.adobe.com/v/3410776?captions=spa&quality=12)

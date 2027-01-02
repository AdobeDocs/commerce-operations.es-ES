---
title: 'ACSD-58685: los correos electrónicos de ventas desactivados se envían al volver a habilitar'
description: Aplique el parche ACSD-58685 para solucionar el problema de Adobe Commerce donde los correos electrónicos de ventas iniciados mientras la comunicación por correo electrónico está desactivada se envían una vez que se vuelve a habilitar la comunicación por correo electrónico.
feature: Configuration
role: Admin, Developer
exl-id: 773c0e0e-92c3-42b1-8fbf-fcb05e0e8311
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '279'
ht-degree: 0%
---
# ACSD-58685: los correos electrónicos de ventas desactivados se envían al volver a habilitar

El parche ACSD-58685 corrige el problema en el que los correos electrónicos de ventas iniciados mientras la comunicación por correo electrónico está desactivada se envían una vez que se vuelve a habilitar la comunicación por correo electrónico. Esta revisión está disponible cuando está instalado [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.55. El ID del parche es ACSD-58685. Tenga en cuenta que el problema está programado para solucionarse en Adobe Commerce 2.4.8.

## Productos y versiones afectados

**El parche se ha creado para la versión de Adobe Commerce:**

* Adobe Commerce (todos los métodos de implementación) 2.4.6-p4

**Compatible con versiones de Adobe Commerce:**

* Adobe Commerce (todos los métodos de implementación) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problema

Los correos electrónicos de ventas iniciados mientras la comunicación por correo electrónico está desactivada se envían una vez que se vuelve a habilitar la comunicación por correo electrónico.

<u>Pasos a seguir</u>:

1. Vaya a **[!UICONTROL Sales]** > **[!UICONTROL Configuration]** > **[!UICONTROL Advanced]** > **[!UICONTROL System]** > **[!UICONTROL Mail Sending Settings]** y establezca **[!UICONTROL Disable Email Communications]** en *[!UICONTROL No]*.
1. Vaya a **[!UICONTROL Sales]** > **[!UICONTROL Configuration]** > **[!UICONTROL Sales]** > **[!UICONTROL Sales Emails]** > **[!UICONTROL General Settings]** y establezca **[!UICONTROL Asynchronous Sending]** en *[!UICONTROL Yes]*.
1. Borre la caché de configuración.
1. Haga un pedido.
1. Habilitar comunicación por correo electrónico.
1. Realice otro pedido.
1. Corre el cron.

<u>Resultados esperados</u>:

Solo se envía el correo electrónico del segundo pedido.

<u>Resultados reales</u>:

Se envían correos electrónicos para el primer y el segundo pedido.

## Aplicar el parche

Para aplicar parches individuales, utilice los siguientes vínculos según el método de implementación:

* Adobe Commerce o Magento Open Source local: [[!DNL Quality Patches Tool] > Uso](/help/tools/quality-patches-tool/usage.md) en la guía [!DNL Quality Patches Tool].
* Adobe Commerce en la infraestructura de la nube: [Actualizaciones y parches > Aplicar parches](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) en la guía Commerce en la infraestructura de la nube.

## Lectura relacionada

Para obtener más información sobre [!DNL Quality Patches Tool], consulte:

[[!DNL Quality Patches Tool]: herramienta de autoservicio para parches de calidad](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) en la guía Herramientas.

---
title: 'MDVA-39713: el usuario puede editar la hora de inicio de la actualización programada activa'
description: El parche de MDVA-39713 soluciona el problema en el que un usuario puede editar la hora de inicio de una actualización programada activa. Este parche está disponible cuando está instalada la [Quality Patches Tool (QPT)](https://experienceleague.adobe.com/es/docs/commerce-operations/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches) 1.1.12. El ID del parche es MDVA-39713. Tenga en cuenta que el problema está programado para solucionarse en Adobe Commerce 2.4.5.
feature: CMS
role: Admin
exl-id: 450a968f-a5ed-478f-a857-579fea1eb3b7
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ddbd0f6e-b569-5a04-8a70-55058777c373
    internal-label: CMS
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '448'
ht-degree: 0%
---
# MDVA-39713: el usuario puede editar la hora de inicio de la actualización programada activa

El parche de MDVA-39713 soluciona el problema en el que un usuario puede editar la hora de inicio de una actualización programada activa. Este parche está disponible cuando está instalada la [Herramienta de parches de calidad (QPT)](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.12. El ID del parche es MDVA-39713. Tenga en cuenta que el problema está programado para solucionarse en Adobe Commerce 2.4.5.

## Productos y versiones afectados

**El parche se ha creado para la versión de Adobe Commerce:**

* Adobe Commerce (todos los métodos de implementación) 2.3.3

**Compatible con versiones de Adobe Commerce:**

* Adobe Commerce (todos los métodos de implementación) 2.3.0 - 2.3.6

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problema

El usuario puede editar la hora de inicio de una actualización programada activa.

<u>Pasos a seguir</u>:

1. Cree nuevas páginas de CMS.
1. Select **Programar nueva actualización** y establecer la **fecha de inicio** en el minuto actual +1.
1. Active la Actualización programada ejecutando el comando `bin/magento cron:run --group=staging` en el entorno local. Espere unos minutos y compruebe si la programación está activa.
1. Una vez activada la programación, actualice la página.
1. Haga clic en **Ver/Editar** en la sección Cambios programados.
1. Edite el tiempo añadiendo +2 minutos y guarde el cambio.
1. Guarde la página de CMS.
1. De nuevo, ejecute el siguiente comando: `bin/magento cron:run --group=staging`.
1. Haga clic en **Ver/Editar** de la actualización programada.

<u>Resultados esperados</u>:

El usuario no puede editar la hora de inicio de una actualización programada activa.

<u>Resultados reales</u>:

El usuario recibe un error como *Item (Magento\Cms\Model\Page) con el mismo ID &quot;11&quot; ya existe.*

## Aplicar el parche

Para aplicar parches individuales, utilice los siguientes vínculos según el método de implementación:

* Adobe Commerce o Magento Open Source local: [[!DNL Quality Patches Tool] > Uso](/help/tools/quality-patches-tool/usage.md) en la guía [!DNL Quality Patches Tool].
* Adobe Commerce en la infraestructura de la nube: [Actualizaciones y parches > Aplicar parches](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) en la guía Commerce en la infraestructura de la nube.

## Lectura relacionada

Para obtener más información sobre la herramienta Parches de calidad, consulte:

* [Lanzamiento de la herramienta Parches de calidad: una nueva herramienta para autodistribuir parches de calidad](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) en la base de conocimiento de asistencia.
* [Compruebe si el parche está disponible para su problema de Adobe Commerce mediante la herramienta Parches de calidad](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) en la guía [!DNL Quality Patches Tool].

Para obtener información sobre otros parches disponibles en QPT, consulte [[!DNL Quality Patches Tool]: Buscar parches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=es) en la guía [!DNL Quality Patches Tool].

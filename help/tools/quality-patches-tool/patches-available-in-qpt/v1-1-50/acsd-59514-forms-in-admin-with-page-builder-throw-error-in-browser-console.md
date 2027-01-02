---
title: 'ACSD-59514: Forms en el administrador con error de lanzamiento [!DNL Page Builder] en la consola del explorador'
description: Aplique el parche ACSD-59514 para corregir el problema de Adobe Commerce en el que los formularios del administrador con [!DNL Page Builder] generaban el error "[!DNL Page Builder] se representaba durante 5 segundos sin liberar bloqueos". en la consola del explorador después de enviar el formulario, y los cambios no se pueden guardar.
feature: Page Builder
role: Admin, Developer
exl-id: 3d1167d2-0a75-48ac-bc31-5bbd3c4a409e
type: Troubleshooting
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '383'
ht-degree: 0%
---
# ACSD-59514: Forms en el administrador con error de lanzamiento [!DNL Page Builder] en la consola del explorador

El parche ACSD-59514 corrige el problema en el que los formularios del administrador con [!DNL Page Builder] generaban el error *[!DNL Page Builder]durante 5 segundos sin liberar bloqueos.* en la consola del explorador después de enviar el formulario, y los cambios no se pueden guardar. Esta revisión está disponible cuando está instalado [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.50. El ID del parche es ACSD-59514. Tenga en cuenta que el problema está programado para solucionarse en Adobe Commerce 2.4.8.

## Productos y versiones afectados

**El parche se ha creado para la versión de Adobe Commerce:**

* Adobe Commerce (todos los métodos de implementación) 2.4.4-p8

**Compatible con versiones de Adobe Commerce:**

* Adobe Commerce (todos los métodos de implementación) 2.4.4 - 2.4.6-p7

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problema

Forms en el administrador con [!DNL Page Builder] produjo el error *[!DNL Page Builder]que se estaba representando durante 5 segundos sin liberar bloqueos.* en la consola del explorador después de enviar el formulario, y los cambios no se pueden guardar.

<u>Requisitos previos</u>:

Los módulos de Adobe Commerce [!DNL Page Builder] están instalados y habilitados.

<u>Pasos a seguir</u>:

1. Abra el panel de administración y haga clic en el botón [!UICONTROL Content].
1. Select el bloque y edite el bloque.
1. Cambie el contenido y haga clic en [!UICONTROL Save].
1. Abra la consola y vea el mensaje de error.

<u>Resultados esperados</u>:

El bloque se ha guardado correctamente.

<u>Resultados reales</u>:

El cargador no deja de girar y el bloque no se guarda. El siguiente error se muestra en la consola del explorador:
*[!DNL Page Builder]se representó durante 5 segundos sin liberar bloqueos.*

## Aplicar el parche

Para aplicar parches individuales, utilice los siguientes vínculos según el método de implementación:

* Adobe Commerce o Magento Open Source local: [[!DNL Quality Patches Tool] > Uso](/help/tools/quality-patches-tool/usage.md) en la guía [!DNL Quality Patches Tool].
* Adobe Commerce en la infraestructura de la nube: [Actualizaciones y parches > Aplicar parches](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) en la guía Commerce en la infraestructura de la nube.

## Lectura relacionada

Para obtener más información sobre [!DNL Quality Patches Tool], consulte:

* [[!DNL Quality Patches Tool] publicado: nueva herramienta para autodistribuir parches de calidad](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) en la base de conocimiento de soporte.
* [Compruebe si el parche está disponible para su problema de Adobe Commerce usando [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) en la guía [!UICONTROL Quality Patches Tool].


Para obtener información sobre otros parches disponibles en QPT, consulte [[!DNL Quality Patches Tool]: Buscar parches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=es) en la guía [!DNL Quality Patches Tool].

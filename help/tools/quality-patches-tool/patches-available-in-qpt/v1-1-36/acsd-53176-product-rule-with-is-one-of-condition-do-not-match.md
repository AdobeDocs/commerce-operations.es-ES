---
title: 'ACSD-53176: La regla de producto con la condición "es uno de" no coincide'
description: Aplique el parche ACSD-53176 para solucionar el problema de Adobe Commerce donde la regla de producto relacionada `is one of` no funciona correctamente para "Productos que coinciden".
feature: Marketing Tools
role: Admin
exl-id: 8260c6ac-3ca2-4361-9e36-a8a58468fa95
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 125c1f49-aefd-5f34-a252-288937f95f6b
    internal-label: Marketing Tools
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
last-update: 2026-12-21
source-git-commit: f1c5eb01c4df7a2071437d4418c14404955de53f
workflow-type: tm+mt
source-wordcount: '325'
ht-degree: 0%
---
# ACSD-53176: La regla de producto con la condición `is one of` no coincide

El parche ACSD-53176 corrige el problema en el que la condición de regla de producto `is one of` relacionada no funciona correctamente para **Productos que coinciden**. Esta revisión está disponible cuando está instalado [!DNL Quality Patches Tool (QPT)] 1.1.36. El ID del parche es ACSD-53176. Tenga en cuenta que el problema se solucionó en Adobe Commerce 2.4.7.

## Productos y versiones afectados

**El parche se ha creado para la versión de Adobe Commerce:**

* Adobe Commerce (todos los métodos de implementación) 2.4.4-p1

**Compatible con versiones de Adobe Commerce:**

* Adobe Commerce (todos los métodos de implementación) 2.3.7 - 2.4.5-p4

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problema

La condición de regla de producto `is one of` relacionada no funciona correctamente para que **Productos coincidan**.

<u>Pasos a seguir</u>:

1. Cree de 3 a 4 productos.
1. Cree una nueva regla de producto relacionada.

   Configure la regla para que coincida con dos o más productos:
   * `SKU is one of "S1,S2".`

   Configure la regla para que muestre dos o más elementos:
   * `Product SKU is one of constant value "S2,S3".`

1. Abra el producto S1 en la Tienda.

<u>Resultados esperados</u>:

Los productos relacionados &quot;S2&quot; y &quot;S3&quot; se muestran en las páginas de productos &quot;S1&quot; y &quot;S2&quot;.

<u>Resultados reales</u>:

Los productos relacionados no se muestran en las páginas de productos de.

## Aplicar el parche

Para aplicar parches individuales, utilice los siguientes vínculos según el método de implementación:

* Adobe Commerce o Magento Open Source local: [[!DNL Quality Patches Tool] > Uso](/help/tools/quality-patches-tool/usage.md) en la guía [!DNL Quality Patches Tool].
* Adobe Commerce en la infraestructura de la nube: [Actualizaciones y parches > Aplicar parches](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) en la guía Commerce en la infraestructura de la nube.

## Lectura relacionada

Para obtener más información sobre [!DNL Quality Patches Tool], consulte:

* [[!DNL Quality Patches Tool] publicado: nueva herramienta para autodistribuir parches de calidad](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) en la base de conocimiento de soporte.
* [Compruebe si el parche está disponible para su problema de Adobe Commerce usando [!DNL Quality Patches Tool]](/help/tools/quality-patches-tool/patches-available-in-qpt/check-patch-for-magento-issue-with-magento-quality-patches.md) en la guía [!UICONTROL Quality Patches Tool].


Para obtener información sobre otros parches disponibles en QPT, consulte [[!DNL Quality Patches Tool]: Buscar parches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=es) en la guía [!DNL Quality Patches Tool].

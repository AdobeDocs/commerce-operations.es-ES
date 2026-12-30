---
title: 'ACSD-63182: Error al guardar un producto después de la duplicación de productos del paquete'
description: Aplique el parche ACSD-63182 para corregir el problema de Adobe Commerce en el que se produce un error al guardar un producto después de duplicar un producto del paquete con MSI habilitado.
feature: Inventory, Catalog Management
Role: Admin, Developer
exl-id: 2c664c89-e00e-40a8-9127-8c3f36c5bab9
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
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
source-wordcount: '306'
ht-degree: 0%
---
# ACSD-63182: Error al guardar un producto después de la duplicación de productos del paquete

El parche ACSD-63182 corrige el problema en el que un producto simple utilizado como opción de paquete no se podía guardar después de la duplicación del producto del paquete. Esta revisión está disponible cuando está instalado [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.58. El ID del parche es ACSD-63182. Tenga en cuenta que el problema está programado para solucionarse en Adobe Commerce 2.4.8.

## Productos y versiones afectados

**El parche se ha creado para la versión de Adobe Commerce:**

* Adobe Commerce (todos los métodos de implementación) 2.4.7-p3

**Compatible con versiones de Adobe Commerce:**

* Adobe Commerce (todos los métodos de implementación) 2.4.4 - 2.4.7-p3

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problema

Se produce un error al guardar un producto simple utilizado como opción de paquete después de duplicar el producto del paquete.

<u>Pasos a seguir</u>:

1. Crear un nuevo origen y stock de MSI.
1. Cree dos productos simples: **p1** y **p2**.
1. Crear un producto agrupado **b1** con **p1** y **p2** como opciones agrupadas.
1. Edite el **paquete de productos b1** y haga clic en ***[!UICONTROL Save and Duplicate]***.
1. Edite el **producto simple p1** y haga clic en **[!UICONTROL Save]**.

<u>Resultados esperados</u>:

El producto se guarda sin errores.

<u>Resultados reales</u>:

Se muestra el siguiente error:
*Excepción: ya existe el elemento (Magento\Catalog\Model\Product\Interceptor) con el mismo identificador &#39;XXX&#39;.*

## Aplicar el parche

Para aplicar parches individuales, utilice los siguientes vínculos según el método de implementación:

* Adobe Commerce o Magento Open Source local: [[!DNL Quality Patches Tool] > Uso](/help/tools/quality-patches-tool/usage.md) en la guía [!DNL Quality Patches Tool].
* Adobe Commerce en la infraestructura de la nube: [Actualizaciones y parches > Aplicar parches](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) en la guía Commerce en la infraestructura de la nube.

## Lectura relacionada

Para obtener más información sobre [!DNL Quality Patches Tool], consulte:

* [[!DNL Quality Patches Tool]: herramienta de autoservicio para parches de calidad](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) en la guía Herramientas.

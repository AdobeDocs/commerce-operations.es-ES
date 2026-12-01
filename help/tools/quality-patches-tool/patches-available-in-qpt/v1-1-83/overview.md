---
title: 'Información general: [!DNL Quality Patches Tool] (QPT) v1.1.83'
description: Esta subsección proporciona una descripción detallada de los problemas corregidos por los parches disponibles en [!DNL Quality Patches Tool] (QPT) v1.1.83.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-12-01T16:48:15.315Z'
TQID: 'https://experienceleague.adobe.com/rTNvQABnES3IvNz49L4CsrKnjOllhByskSekJKHgBkE'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 42e094d8-211b-5acf-b52f-d8979151ab30
    internal-label: Taxes
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
subfeature_v2:
  - id: e91a50b1-0b31-436e-9033-00e4776e94cb
    internal-label: Categories
  - id: 199bc8f1-8ab9-53ea-b630-8844fe65e6aa
    internal-label: Requisition lists
  - id: e0ca0e7a-9738-48d1-b98b-615468ab4aaf
    internal-label: REST API
  - id: c133d64f-71ff-5db7-88f2-8e6f12425fac
    internal-label: Shared catalogs
  - id: d67c483c-f169-4aa5-94a8-4f326c254e16
    internal-label: Catalog rules
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 6b09a8b5a2eef10561a73804371faf8bf2aa1c56
workflow-type: tm+mt
source-wordcount: '523'
ht-degree: 0%
---
# Información general: [!DNL Quality Patches Tool] (QPT) v1.1.83

Esta subsección proporciona una descripción detallada de los problemas corregidos por los parches disponibles en [!DNL Quality Patches Tool] (QPT) v1.1.83.

QPT v1.1.83 incluye los siguientes parches:

1. **[ACP2E-4908](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4908.md)**: corrige el problema en el cual los catálogos grandes podrían causar un uso excesivo de memoria en [!DNL Valkey] (o [!DNL Redis]) porque se crearon entradas de caché de diseño independientes para cada producto en cada vista de tienda.
1. **[AC-17975](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-17975.md)**: corrige el problema donde los comandos CLI, la edición de categorías, la configuración de diseño y el inicio de sesión del cliente de AJAX fallan en Adobe Commerce 2.4.9 cuando se usa PHP 8.5.
1. **[ACP2E-4877](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4877.md)**: corrige el problema por el cual los pedidos realizados mediante Pago a cuenta no se pudieron editar en el administrador mientras estaban en estado *Pendiente*.
1. **[AC-18096](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-18096.md)**: corrige el problema en el que los campos de fecha de Sales GraphQL devuelven fechas en un formato diferente al de versiones anteriores al revertir el formato de fecha de separado por barras (/) a separado por guiones (-).
1. **[AC-18128](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-18128.md)**: corrige el problema por el que las fechas de los pedidos y las marcas de tiempo de los comentarios de pedidos devueltas por GraphQL pueden mostrar fechas de calendario incorrectas en configuraciones regionales que no estén en inglés.
1. **[ACP2E-4838](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4838.md)**: corrige el problema en el que un usuario administrador con permisos restringidos no puede eliminar clientes de la cuadrícula Clientes.
1. **[ACP2E-4639](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4639.md)**: corrige el problema por el que el tipo de elementos de la lista de solicitudes está mal escrito en el esquema de GraphQL. El campo `items` más antiguo y el tipo `RequistionListItems` siguen disponibles, pero están en desuso.
1. **[AC-16530](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-16530.md)**: corrige un problema en el cual el carro de compras no reflejaba de manera consistente las actualizaciones programadas en las reglas de precios del catálogo.
1. **[ACP2E-4977](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4977.md)**: corrige el problema en el que los totales generales de facturas y notas de abono de los productos configurables no incluyen el impuesto sobre productos fijos (FPT), lo que da como resultado totales inferiores al total del pedido.
1. **[AC-12854](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-12854.md)**: corrige el problema en el cual al reordenar un pedido en el administrador se crea un nuevo número de pedido con un sufijo `-1` en lugar de asignar el siguiente número de pedido secuencial.
1. **[AC-11389](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-11389.md)**: corrige el problema por el que los descuentos, impuestos y totales de pedidos se calculan incorrectamente en algunos casos de redondeo.
1. **[ACP2E-5015](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-5015.md)**: corrige el problema en el cual al guardar un catálogo compartido en el administrador se pueden eliminar involuntariamente los productos y precios asignados cuando los datos de catálogo requeridos no están disponibles.
1. **[ACP2E-4998](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-4998.md)**: corrige el problema en el que la solicitud de API de REST `POST /V1/products/tier-prices` falló para toda la solicitud cuando no existía un SKU en la carga útil, lo que impedía que se actualizaran los SKU válidos.
1. **[AC-14940](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/ac-14940.md)**: corrige el problema en el cual al hacer clic en [!UICONTROL Reset Password] para una cuenta de cliente en el administrador no se envía el correo electrónico de restablecimiento de contraseña en algunos casos relacionados con el almacén.
1. **[ACP2E-5101](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-5101.md)**: corrige el problema en el que se produjo un error al instalar el módulo B2B cuando los indizadores se establecieron en **[!UICONTROL Update on Schedule]**.
1. **[ACP2E-5205](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-5205.md)**: corrige el problema que se produce cuando la carga de categorías tarda mucho tiempo o agota el tiempo de espera cuando hay un gran número de categorías y productos involucrados. Además, el recuento de productos se muestra correctamente para cada hoja de categoría.
1. **[ACP2E-3211](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-3211.md)**: soluciona el problema que causaba que, al agregar el mismo producto al carro de compras al mismo tiempo en la Tienda, se crearan elementos independientes en el carro de compras para la misma SKU en lugar de combinarlos en un solo elemento.
1. **[ACP2E-5223](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-83/acp2e-5223.md)**: corrige el problema en el que el índice **[!UICONTROL Catalog Permissions]** incluye sitios web que se excluyen de un grupo de clientes.

Utilice el menú de la izquierda para navegar a una página específica del parche.

---
title: 'Información general: [!DNL Quality Patches Tool] (QPT) v1.1.86'
description: Esta subsección proporciona una descripción detallada de los problemas corregidos por los parches disponibles en [!DNL Quality Patches Tool] (QPT) v1.1.86.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-11-30T21:53:49.912Z'
TQID: 'https://experienceleague.adobe.com/J8k5iVIqbropMH9MpVMYY8ebn3Qan3Do43GLyxzA0Qo'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 58c984c2-e237-5c50-9718-500e40d1e82c
    internal-label: Merchandising
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
subfeature_v2:
  - id: e0ca0e7a-9738-48d1-b98b-615468ab4aaf
    internal-label: REST API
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
source-git-commit: 3d633a3d9e4b54bb03796e3732607abdeaa72304
workflow-type: tm+mt
source-wordcount: '658'
ht-degree: 0%
---
# Información general: [!DNL Quality Patches Tool] (QPT) v1.1.86

Esta subsección proporciona una descripción detallada de los problemas corregidos por los parches disponibles en [!DNL Quality Patches Tool] (QPT) v1.1.86.

QPT v1.1.86 incluye los siguientes parches:

1. **[ACP2E-5046](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5046.md)**: corrige el problema por el cual al actualizar la página mientras se crea un pedido en el administrador se agrega el mismo SKU varias veces.
1. **[ACP2E-3094](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-3094.md)**: corrige el problema en el cual ver o editar **[!UICONTROL Category Permissions]** para una categoría con muchos permisos puede hacer que el explorador no responda.
1. **[ACP2E-5050](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5050.md)**: soluciona el problema por el cual al ver o guardar una RMA en el administrador no se muestra el número de RMA en el informe **[!UICONTROL Action Logs]**.
1. **[ACP2E-5057](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5057.md)**: corrige el problema en el que [!DNL GraphQL] consultas de productos de paquetes devuelven precios de opciones de paquetes globales en lugar de precios específicos de sitios web cuando **[!UICONTROL Catalog Price Scope]** está establecido en **[!UICONTROL Website]**.
1. **[ACP2E-5094](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5094.md)**: corrige el problema por el que las cargas de página son considerablemente más lentas cuando se establece una variable de entorno `MAGENTO_DC_*`.
1. **[ACP2E-5071](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5071.md)**: corrige el problema en el que el mensaje de no disponibilidad de existencias no siempre se muestra en la página del producto cuando el carro de compras ya contiene la cantidad disponible completa.
1. **[ACP2E-5061](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5061.md)**: corrige el problema en el que una regla de comercialización de categoría no puede combinar condiciones AND con una condición que coincida con cualquiera de varios valores.
1. **[ACP2E-5134](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5134.md)**: corrige el problema que causa que al eliminar un producto incluido en un paquete del catálogo compartido de una compañía, se deje el producto del paquete en el carro de compras y se produzca un error en el carro y durante el cierre de compra.
1. **[ACP2E-5118](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5118.md)**: corrige el problema en el que la vista previa de [!DNL Page Builder] no se procesa cuando la caché de **[!UICONTROL Translations]** está deshabilitada.
1. **[ACP2E-5146](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5146.md)**: corrige el problema en el cual un usuario administrador restringido a sitios web específicos no puede eliminar clientes cuando un cliente en otro sitio web tiene el mismo ID que el usuario administrador.
1. **[ACP2E-5176](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5176.md)**: corrige el problema en el cual los eventos de comercio electrónico enviados a Google Analytics 4 a través de Google Tag Manager usan el formato de Universal Analytics y omiten varios eventos de cierre de compra.
1. **[ACP2E-5185](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5185.md)**: soluciona el problema por el que al mover una categoría en el árbol de categorías se muestra el error &quot;Hubo un error de movimiento de categoría&quot; o se tarda varios minutos en completarse cuando el almacén tiene muchas reescrituras de URL.
1. **[ACP2E-4191](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-4191.md)**: corrige el problema en el cual ciertas solicitudes de API de REST entran en un bucle infinito cuando la caché de atributos y tipos de EAV está deshabilitada.
1. **[ACP2E-4973](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-4973.md)**: corrige el problema en el cual cambiar de **[!UICONTROL In-Store Delivery]** a otro método de entrega no borra la dirección de almacén asociada del carro de compras.
1. **[ACP2E-5254](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5254.md)**: soluciona el problema en el que los productos agregados a una lista de solicitudes no aparecen cuando un cliente abre la lista hasta que se borra la caché.
1. **[ACP2E-5221](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5221.md)**: corrige el problema en el que el indizador **[!UICONTROL Catalog Product Permissions]** tarda mucho más cuando **[!UICONTROL Quick Order]** está habilitado en instalaciones con muchos almacenes y grupos de clientes.
1. **[ACP2E-5248](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5248.md)**: corrige el problema en el que los usuarios administradores sin el permiso **[!UICONTROL Edit Product Status]** ven el error de obsolescencia *null as array offset* al abrir la página **[!UICONTROL Add Product]** en PHP 8.5.
1. **[ACP2E-5245](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5245.md)**: soluciona el problema en el que un cliente recién registrado que usa la misma dirección para el envío y la facturación en su primer pedido ve esa dirección dos veces en la lista durante su siguiente cierre de compra.
1. **[ACP2E-5268](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5268.md)**: corrige el problema en el que se produce un error al crear un producto configurable cuando **[!UICONTROL Enable Frontend Resize]** está establecido en **[!UICONTROL No]**.
1. **[ACP2E-5280](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5280.md)**: corrige el problema en el que los clientes encuentran un error al iniciar sesión mientras **[!UICONTROL Category Permissions]** está habilitado.
1. **[ACP2E-3752](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-3752.md)**: corrige el problema por el que el procesamiento de importación de productos genera el error *Advertencia: clave de matriz indefinida &quot;apply_to&quot;* cuando se crean muchas operaciones de importación de productos.
1. **[ACP2E-5295](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5295.md)**: corrige el problema en el que la reindexación de precios de productos paralelos falla con el error `Fail in child process` cuando se ejecuta después del indexador **[!UICONTROL Inventory]** en el mismo proceso.
1. **[ACP2E-5298](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5298.md)**: corrige el problema en el cual los usuarios administradores con acceso de solo vista a las reglas de precios del carro de compras pueden generar o eliminar códigos de cupones.
1. **[ACP2E-5333](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5333.md)**: corrige el problema que se produce cuando se actualiza un segmento de cliente con una condición **[!UICONTROL Total Number of Orders]** que usa el operador **[!UICONTROL is not]** y un valor de uno o más falla con el error *Operador desconocido especificado*.
1. **[ACP2E-5425](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-86/acp2e-5425.md)**: corrige el problema en el cual los clientes reciben correos electrónicos de confirmación de pedidos duplicados para el mismo pedido.

Utilice el menú de la izquierda para navegar a una página específica del parche.

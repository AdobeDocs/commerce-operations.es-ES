---
title: 'Información general: [!DNL Quality Patches Tool] (QPT) v1.1.80'
description: Esta subsección proporciona una descripción detallada de los problemas corregidos por los parches disponibles en [!DNL Quality Patches Tool] (QPT) v1.1.80.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
autotag-review: '2026-06-11T01:10:37.916Z'
TQID: 'https://experienceleague.adobe.com/q2sNWUJQCm4eRUP8RusytBAqQoscU4F9qDtDIeNmm6E'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 4820f335-ec9f-5611-8fe3-f5b7e3e56967
    internal-label: Orders
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: 76cfaac4-e563-56dd-8938-708bf8b84956
    internal-label: Attributes
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: e9004f3c-09ae-5d24-acd2-fa0987fdb66e
    internal-label: Companies
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 04d3134c-2afb-5bd7-ac14-e19fa935e848
    internal-label: Shipping/Delivery
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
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
source-git-commit: 6b09a8b5a2eef10561a73804371faf8bf2aa1c56
workflow-type: tm+mt
source-wordcount: '413'
ht-degree: 0%
---
# Información general: [!DNL Quality Patches Tool] (QPT) v1.1.80

Esta subsección proporciona una descripción detallada de los problemas corregidos por los parches disponibles en [!DNL Quality Patches Tool] (QPT) v1.1.80.

QPT v1.1.80 incluye los siguientes parches:

1. **[ACP2E-4493](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4493.md)**: corrige el problema en el que la cuadrícula Archivo de pedidos de ventas muestra un estado de pedido incorrecto cuando la indexación asincrónica está habilitada.
1. **[ACP2E-4239](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4239.md)**: corrige el problema en el que los filtros de cuadrícula de administración que usan atributos de fecha no devuelven resultados debido a la falta de coincidencia de zona horaria entre la fecha seleccionada, los valores de [!DNL UTC] almacenados y la zona horaria de almacén configurada.
1. **[ACP2E-4481](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4481.md)**: corrige el problema en el que la capacidad de venta de productos del paquete se recalcula incorrectamente después de la cancelación del pedido.
1. **[ACP2E-4472](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4472.md)**: corrige el problema por el que se crea un registro de comillas nulas en la tabla de base de datos `quote` durante el flujo **[!UICONTROL Login as Customer]**.
1. **[ACP2E-4488](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4488.md)**: corrige el problema por el cual guardar o editar productos en Administración es lento para productos con grandes conjuntos de atributos.
1. **[ACP2E-4610](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4610.md)**: Corrige el problema en el que el trabajo cron de `sales_clean_quotes` tiene problemas de rendimiento.
1. **[ACP2E-4552](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4552.md)**: corrige el problema donde el estado de la compañía no se devuelve en la respuesta de GraphQL.
1. **[ACP2E-4496](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4496.md)**: corrige el problema en el que el trabajo cron de Analytics causa una degradación del rendimiento durante la ejecución, lo que da como resultado un rendimiento general del sistema mejorado.
1. **[ACP2E-4533](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4533.md)**: corrige el problema por el que las imágenes de marcador de posición no se cargan en la tienda cuando se incluye un código de tienda en la dirección URL.
1. **[ACP2E-4615](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4615.md)**: corrige el problema en el que los reembolsos de pedidos en línea fallan con un error de PayPal que indica que *la puerta de enlace de PayPal rechaza la solicitud. Error interno.*.
1. **[ACP2E-4626](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4626.md)**: corrige el problema donde algunos archivos de Storefront JavaScript se solicitaron y ejecutaron dos veces, causando cargas duplicadas intermitentes y comportamiento inestable.
1. **[ACP2E-4813](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4813.md)**: soluciona el problema en el que los métodos de envío de USPS no están disponibles al realizar el cierre de compra y las estimaciones de envío son incorrectas para determinados productos, incluidos los pedidos que se dividen en varios paquetes.
1. **[ACP2E-4653](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4653.md)**: corrige el problema en el que el ámbito del atributo de condición de regla de precio de carro de compras para **[!UICONTROL Category (Parent Only)]** y **[!UICONTROL Category (Children Only)]** no se expone al recuperar o actualizar reglas a través de la API [!DNL REST].
1. **[ACP2E-4808](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4808.md)**: corrige el problema por el que el atributo Weight de la página de productos de la tienda muestra únicamente un valor numérico sin procesar en la sección **[!UICONTROL Additional Information]** o **[!UICONTROL More Information]** sin la unidad de medida configurada (libras o kg).
1. **[ACP2E-4156](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acp2e-4156.md)**: corrige el problema en el que la validación de la dirección de envío en la API [!DNL REST] no cumple la configuración de atributo definida en Administración.
1. **[ACSD-53502](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-80/acsd-53502.md)**: corrige el problema en el que **[!UICONTROL Add to Cart]** produce un error intermitente en la tienda de iOS [!DNL Safari] debido a llamadas recursivas al script de supervisión de New Relic, lo que provoca que la página se vuelva a cargar.

Utilice el menú de la izquierda para navegar a una página específica del parche.

---
title: 'Información general: [!DNL Quality Patches Tool] (QPT) v1.1.87'
description: Esta subsección proporciona una descripción detallada de los problemas corregidos por los parches disponibles en [!DNL Quality Patches Tool] (QPT) v1.1.87.
feature: Tools and External Services
role: Admin, Developer
type: Troubleshooting
TQID: 'https://experienceleague.adobe.com/5dv9zY4gAxNHypa5Jscb3yYzpRIKQo8gtmIPwSgrcHA'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: 22bad240-8308-569b-a9d5-578f1ff890ca
    internal-label: Customers
  - id: 4067ab89-2e97-5de1-8d98-de8318461a8d
    internal-label: Products
  - id: 792a7e9b-6519-5e99-a913-56c3dd2408da
    internal-label: Quotes
  - id: 87a7991b-da7e-5440-875b-2c60830b183a
    internal-label: Quality Patches Tool
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 8dc0e58b-adf0-51bb-8db5-bb36e3e656fb
    internal-label: Inventory
  - id: bcd8874c-7b93-5596-bdaa-22660e84df14
    internal-label: Deploy
  - id: bd989d82-1e15-4534-88db-f1f51dd77ffa
    internal-label: Accounts
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
  - id: df8eaa0e-dd74-553a-8ad5-28129f8e8d3d
    internal-label: Shopping Cart
  - id: a507b1ed-4937-53da-97ae-57d36bd5b9e0
    internal-label: Price Rules
  - id: 42e094d8-211b-5acf-b52f-d8979151ab30
    internal-label: Taxes
  - id: c18ed297-2187-4aec-affb-9d9654eca6fc
    internal-label: Catalog management
  - id: c4f010fa-1478-4300-a88d-706fbc036a7a
    internal-label: APIs and SDKs
subfeature_v2:
  - id: d9ced453-36f4-4eb5-b2f3-1d593e32476b
    internal-label: Account management
  - id: f56d26ed-050b-4fb7-b29b-8e6e994e80a2
    internal-label: B2B
role_v2:
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: fd25b52e440ac2588bf5e7fb56d8bc9f3e236af4
workflow-type: tm+mt
source-wordcount: '762'
ht-degree: 0%
---
# Información general: [!DNL Quality Patches Tool] (QPT) v1.1.87

Esta subsección proporciona una descripción detallada de los problemas corregidos por los parches disponibles en [!DNL Quality Patches Tool] (QPT) v1.1.87.

QPT v1.1.87 incluye los siguientes parches:

1. **[AC-17867](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/ac-17867.md)**: corrige el problema por el que las configuraciones de caché heredadas de [!DNL Redis], [!DNL Valkey], archivo y L1/L2 dejan de funcionar después de actualizar a Adobe Commerce 2.4.9.
1. **[ACP2E-5278](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5278.md)**: corrige el problema en el cual falla la exportación de conjuntos de datos grandes para informes avanzados.
1. **[ACP2E-5167](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5167.md)**: corrige el problema en el que el indizador [!DNL Customer Grid] se invalida durante la implementación incluso cuando su configuración no ha cambiado, lo que desencadena un reíndice completo innecesario.
1. **[ACP2E-5252](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5252.md)**: corrige el problema en el que guardar un producto para una vista de tienda específica como usuario administrador con permisos limitados puede deshabilitar el producto, aunque su estado esté configurado en el ámbito **[!UICONTROL Global]** y no se haya cambiado.
1. **[ACP2E-5257](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5257.md)**: soluciona el problema de que agregar un producto al carro de compras es lento para los clientes que usan catálogos compartidos, especialmente en tiendas con catálogos de productos grandes o con muchas asignaciones de catálogos compartidos.
1. **[ACP2E-5375](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5375.md)**: corrige el problema en el que las actualizaciones simultáneas a suscripciones para la misma tabla de base de datos pueden fallar con un interbloqueo de base de datos o un error *déclencheur ya existe*.
1. **[ACP2E-5305](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5305.md)**: corrige el problema en el que aparece un error de obsolescencia de PHP 8.5 al crear o editar una tasa de impuestos.
1. **[ACP2E-5320](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5320.md)**: corrige el problema en el que una actualización parcial de la cuenta del cliente a través de la API restablece los atributos del cliente con valores predeterminados, incluso cuando esos atributos no están incluidos en la solicitud.
1. **[ACP2E-5346](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5346.md)**: corrige el problema en el que la mutación de GraphQL `updateCustomerV2` tarda más en responder a medida que aumenta el recuento de direcciones guardadas de un cliente, incluso cuando la actualización solo cambia un campo de cuenta.
1. **[ACP2E-5367](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5367.md)**: corrige el problema en el que los visitantes invitados que coinciden con un segmento de clientes causan una fragmentación de **[!UICONTROL Full Page Cache]** innecesaria.
1. **[ACP2E-5379](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5379.md)**: corrige el problema en el cual la vista previa de una plantilla de correo electrónico con variables genera un error.
1. **[ACP2E-5390](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5390.md)**: soluciona problemas con la administración de URL de categorías, incluidas rutas de URL de vista de tienda obsoletas después de cambios en la clave de URL, actualizaciones incorrectas de la ruta de URL al restablecer las claves de URL a **[!UICONTROL Use Default Value]**, errores al mover categorías en tiendas con un gran número de reescrituras de URL y fallos en los cálculos de las rutas de URL para las categorías movidas y sus subcategorías.
1. **[ACP2E-5326](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5326.md)**: soluciona el problema que causaba que revertir **[!UICONTROL URL Key]** de una categoría principal a su valor predeterminado para una vista de tienda dejara anuladas las rutas de URL de subcategoría, incluso cuando coincidieran con los valores utilizados para todas las vistas de tienda, a menos que una subcategoría tenga su propia anulación de clave de URL.
1. **[ACP2E-5411](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5411.md)**: corrige el problema por el cual guardar la información de cuenta de un cliente que no está asignado a una compañía revoca inesperadamente los tokens de acceso activos del cliente en un sitio web B2B.
1. **[ACP2E-5441](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5441.md)**: corrige el problema en el que los precios de los productos GraphQL se devuelven sin impuestos cuando **[!UICONTROL Display Product Prices in Catalog]** y **[!UICONTROL Display Shipping Amount]** están establecidos en **[!UICONTROL Including Tax]**.
1. **[ACP2E-5477](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5477.md)**: corrige el problema en el cual la actualización de un catálogo compartido puede provocar un tiempo de espera de bloqueo mientras los permisos de categoría se procesan simultáneamente.
1. **[ACP2E-5457](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5457.md)**: corrige el problema en el cual los clientes no pueden completar el cierre de compra de productos cuando **[!UICONTROL Manage Stock]** está deshabilitado durante el procesamiento simultáneo de pedidos.
1. **[ACP2E-5496](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5496.md)**: corrige el problema en el que el cierre de compra muestra la tarifa de envío original en lugar del importe de envío negociado de 0,00 $ en **[!UICONTROL Order Summary]** para una oferta negociable.
1. **[ACP2E-5498](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5498.md)**: corrige el problema en el que las solicitudes de GraphQL para establecer direcciones de facturación o envío en un carro de compras se rechazan cuando se omite el número de teléfono, incluso cuando **[!UICONTROL Show Telephone]** está establecido en *Opcional*.
1. **[ACP2E-5510](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5510.md)**: corrige el problema en el que se produce un error al cambiar un indizador de **[!UICONTROL Update on Save]** a **[!UICONTROL Update by Schedule]** y se indica que falta una tabla de registro de cambios necesaria.
1. **[ACP2E-5522](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5522.md)**: corrige el problema en el que la mutación de GraphQL `updateCustomerV2` no guarda valores de atributo personalizados de cliente para clientes en sitios web no predeterminados cuando el encabezado `X-Adobe-Company` se incluye en la solicitud.
1. **[ACP2E-5532](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5532.md)**: corrige el problema en el cual las operaciones del carro de compras de GraphQL responden lentamente en tiendas que tienen muchos segmentos de clientes y descuentos de reglas de precios de carro de compras basados en segmentos de clientes, y no se actualizan cuando se agregan o eliminan productos calificados del carro de compras.
1. **[ACP2E-3493](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-3493.md)**: corrige el problema en el que las comillas persistentes caducadas no se borran cuando se ejecuta el trabajo cron de `persistent_clear_expired`.
1. **[ACP2E-5547](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5547.md)**: corrige el problema en el que una regla de precio de catálogo reduce el precio de un producto a cero cuando un atributo de producto está explícitamente vacío para una vista de tienda.
1. **[ACP2E-5550](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5550.md)**: corrige el problema en el cual las variantes de productos configurables no reciben todos los descuentos de reglas de precios de catálogo coincidentes cuando las reglas tienen prioridades iguales.
1. **[ACP2E-5240](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/acp2e-5240.md)**: corrige el problema por el que algunas reservas de inventario no se borran cuando se produce un error durante la realización de un pedido.
1. **[AC-15054](/help/tools/quality-patches-tool/patches-available-in-qpt/v1-1-87/ac-15054.md)**: corrige el problema en el cual los productos que no están asignados al sitio web actual se pueden agregar al carro de compras y comprar.

Utilice el menú de la izquierda para navegar a una página específica del parche.

---
title: Instalación y uso
description: Aprenda a utilizar la herramienta Parches de calidad para revisar, aplicar, revertir y administrar parches de calidad para Adobe Commerce.
exl-id: f9ad37e9-2d0f-4bc8-a98b-6d60b6f56d42
feature: Configuration, Install
type: Troubleshooting
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: d378ca77-2da1-4f39-ad92-1917fe974a38
    internal-label: Experienced
source-git-commit: 5219b4574e819db7cb72abdbdfbe30a562e9120c
workflow-type: tm+mt
source-wordcount: '1065'
ht-degree: 0%
---
# Instalación y uso

[[!DNL Quality Patches Tool]](https://github.com/magento/quality-patches) (QPT) proporciona una colección revisada de correcciones de calidad desarrolladas por Adobe y la comunidad de Magento Open Source. Use QPT para revisar, aplicar, revertir y administrar parches para su instalación de Adobe Commerce o Magento Open Source.

QPT complementa el ciclo normal de versiones de Adobe Commerce mediante la distribución de un conjunto específico de correcciones seleccionadas para tener un impacto amplio en toda la base de comerciantes, fuera de las versiones de productos programadas. Es posible que las correcciones de errores individuales no estén disponibles a través de QPT y que la disponibilidad de los parches varíe según la versión de Adobe Commerce. Si un parche no está disponible, no indica necesariamente que el problema no sea compatible.

QPT está diseñado para la resolución de problemas específicos, no para el mantenimiento en curso. Para obtener una estrategia de corrección de calidad a largo plazo, actualice a la última versión compatible de Adobe Commerce. Los parches QPT abordan los problemas de calidad y no sustituyen las actualizaciones de seguridad necesarias. Antes de aplicar un parche, mantenga su instalación actualizada con la versión del parche de seguridad aplicable y siga la [directiva de parches de seguridad de Adobe Commerce](/help/release/security-patching-policy.md).

QPT no reemplaza las actualizaciones de Adobe Commerce, los procedimientos de actualización de seguridad ni el desarrollo personalizado.

Vea el [vídeo técnico](https://experienceleague.adobe.com/docs/commerce-learn/tutorials/tools/quality-patch-tool.html?lang=es) para aprender a utilizar la herramienta Parches de calidad.

>[!INFO]
>
>Consulte [Aplicar parches individuales](#apply-individual-patches) para obtener instrucciones sobre cómo aplicar parches a sus proyectos de Adobe Commerce.
>Ver [[!DNL Quality Patches Tool]: busque parches](https://experienceleague.adobe.com/tools/commerce-quality-patches/index.html?lang=es) para ver los parches publicados y sus versiones de Adobe Commerce admitidas.

>[!WARNING]
>
>La aplicación de un gran número de parches puede aumentar la complejidad de la base de código y dificultar las futuras actualizaciones. Cuando sea posible, actualice a una versión de Adobe Commerce compatible en lugar de depender de varios parches individuales.

## Instalar

Para Adobe Commerce en la infraestructura en la nube, el paquete `magento/quality-patches` está incluido en el paquete ECE-Tools. Para implementaciones locales y Magento Open Source, agregue el paquete al proyecto.

Antes de instalar el paquete en una implementación local o un proyecto de Magento Open Source, instale [[!DNL Git]](https://github.com/git-guides/install-git) o [Patch](https://man7.org/linux/man-pages/man1/patch.1.html). A continuación, agregue el paquete Compositor `magento/quality-patches` a `composer.json`:

```shell
composer require magento/quality-patches
```

## Ver parches individuales

Para ver los parches disponibles para su versión de Adobe Commerce:

```shell
./vendor/bin/magento-patches status
```

Ejemplo de salida:

| Id | Título | Tipo | Estado | Detalles |
|--- |--- |--- |--- |--- |
| MAGECLOUD-5069 | FPC se desactiva durante las implementaciones | Opcional | No aplicado | Componentes afectados: <br> - magento/module-page-cache |
| MCLOUD-5650 | Mantener la configuración de implementación después de leer el archivo | Opcional | No aplicado | Componentes afectados: <br> - magento/framework |
| MCLOUD-5684 | La paginación no funciona - product_list_limit=all | Opcional | No aplicado | Componentes afectados: - magento/module-elasticsearch |
| MCLOUD-5837 | Corregir problema del equilibrador de carga | Obsoleto | Aplicado | Reemplazo recomendado: MC-1 <br> Componentes afectados: - magento/framework |
| PAQUETE-2554 | Establecer error de información de pago | Opcional | No aplicado | Componentes afectados: <br>- amzn/amazon-pay-module |
| MC-1 | Soluciona el problema 1 | Opcional | Aplicado | Componentes afectados: <br> - magento/module-cms |
| MC-2 | Soluciona el problema 2 | Opcional | No aplicado | Componentes afectados: <br> - magento/module-cms |
| MC-3 | Correcciones del problema 3 | Opcional | No aplicado | Revisiones necesarias: <br> - MC-2 <br>Componentes afectados: <br>- magento/module-cms |
| MC-3-V2 | Se ha actualizado la corrección del problema 3, que sustituye al parche de MC-3 | Opcional | N/D | Componentes afectados: <br>- magento/module-cms |

Adobe Commerce 2.3.5.

Los parches disponibles están determinados por:
- La versión de Adobe Commerce instalada.
- La versión instalada de QPT.
- Requisitos de compatibilidad de parches.

### Tipos de parches

| Tipo | Descripción |
|--- |--- |
| Opcional | Todos los parches del paquete [!DNL Quality Patches Tool] y [Commerce on Cloud Infrastructure Guide > Apply patch](https://experienceleague.adobe.com/docs/commerce-cloud-service/user-guide/develop/upgrade/apply-patches.html?lang=es) son opcionales para las instalaciones de Adobe Commerce. |
| Obsoleto | Un parche que ya no se recomienda usar y que normalmente se ha sustituido por un parche alternativo. Si ha aplicado el parche, le recomendamos que lo revierta. Una vez revertido el parche, se elimina de la tabla de estado. |

### Estado del parche

| Estado | Descripción |
|--- |--- |
| Aplicado | Se ha aplicado el parche. |
| No aplicado | No se ha aplicado el parche. |
| N/D | No se puede determinar el estado del parche debido a varios conflictos. |

### Detalles del parche

| Detalle | Descripción |
|--- |--- |
| Componentes afectados | Los módulos de Adobe Commerce afectados por el problema. |
| Parches necesarios | Parches que deben aplicarse antes de que el parche seleccionado pueda funcionar correctamente. |
| Reemplazo recomendado | Un parche que es el reemplazo recomendado de un parche obsoleto. |

## Aplicar parches individuales {#apply-individual-patches}

>[!WARNING]
>
>Pruebe parches en un entorno de ensayo o desarrollo antes de implementarlos en producción. Cree una copia de seguridad antes de aplicar parches. Ver [Realizar copia de seguridad y revertir el sistema de archivos, los medios y la base de datos](https://experienceleague.adobe.com/docs/commerce-operations/installation-guide/tutorials/backup.html?lang=es).

Antes de aplicar un parche, revise la descripción del parche para determinar si el problema afecta a su entorno.

Para aplicar un solo parche, ejecute el siguiente comando donde `ACP2E-XXXX` es el ID de parche especificado en la tabla de estado:

```shell
./vendor/bin/magento-patches apply ACP2E-XXXX
```

También puede aplicar varios parches separando los ID de los parches con espacios:

```shell
./vendor/bin/magento-patches apply ACP2E-XXXX ACP2E-YYYY
```

Después de aplicar un parche, limpie la caché antes de validar los cambios:

```shell
./bin/magento cache:clean
```

>[!INFO]
>
>Después de actualizar a una nueva versión de Adobe Commerce, vuelva a aplicar los parches que no estén incluidos en esa versión. Ver [Volver a aplicar parches después de una actualización](#re-apply-patches-after-an-upgrade). Antes de la actualización, Adobe recomienda mantener un registro de las revisiones aplicadas al proyecto. Este registro puede ayudarle a identificar cualquier parche que deba volver a aplicarse después de la actualización.

## Reversión de parches individuales

>[!WARNING]
>
>Pruebe la reversión de parches en un entorno de ensayo o desarrollo antes de su implementación en producción. Cree una copia de seguridad antes de revertir los parches. Ver [Realizar copia de seguridad y revertir el sistema de archivos, los medios y la base de datos](https://experienceleague.adobe.com/docs/commerce-operations/installation-guide/tutorials/backup.html?lang=es).

Para revertir una única revisión, ejecute el siguiente comando donde `ACP2E-XXXX` es el identificador de revisión especificado en la tabla de estado:

```shell
./vendor/bin/magento-patches revert ACP2E-XXXX
```

Para revertir varios parches:

```shell
./vendor/bin/magento-patches revert ACP2E-XXXX ACP2E-YYYY
```

Para revertir todos los parches aplicados:

```shell
./vendor/bin/magento-patches revert --all
```

Después de revertir los parches, limpie la caché antes de validar los cambios:

```shell
./bin/magento cache:clean
```

## Actualizar QPT

Adobe publica periódicamente nuevos parches individuales. Para acceder a las revisiones recién publicadas, actualice [!DNL Quality Patches Tool] a la versión más reciente:

```shell
composer update magento/quality-patches
```

Para ver los parches recién disponibles, ejecute:

>[!TIP]
>
>Los parches añadidos en la última versión se muestran en la parte inferior de la tabla.

```shell
./vendor/bin/magento-patches status
```

## Volver a aplicar parches después de una actualización {#re-apply-patches-after-an-upgrade}

Después de actualizar Adobe Commerce, vuelva a aplicar los parches que no estén incluidos en la versión actualizada.

1. Actualizar [!DNL Quality Patches Tool]:

   ```shell
   composer update magento/quality-patches
   ```

1. Revise el registro de parches aplicados anteriormente que mantuvo antes de la actualización. Consulte la recomendación en [Aplicar parches individuales](#apply-individual-patches).

1. Aplique los parches que aún sean necesarios:

   ```shell
   ./vendor/bin/magento-patches apply ACP2E-XXXX
   ```

   La aplicación de parches individualmente puede facilitar la validación y la resolución de problemas.

1. Limpie la caché:

   ```shell
   ./bin/magento cache:clean
   ```

   >[!INFO]
   >
   >Cuando ejecute el comando `status`, las revisiones incluidas en la nueva versión ya no se mostrarán en la tabla de revisiones disponibles.

## Registro

El [!DNL Quality Patches Tool] registra todas las operaciones en el archivo `<Commerce_root>/var/log/patch.log`.

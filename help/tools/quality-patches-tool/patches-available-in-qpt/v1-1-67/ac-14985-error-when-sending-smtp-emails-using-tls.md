---
title: 'AC-14985: Error al enviar correos electrónicos SMTP mediante TLS'
description: Aplique el parche de AC-14985 para corregir el problema de Adobe Commerce donde se produce un error al enviar correo electrónico del Protocolo simple de transferencia de correo (SMTP) mediante Seguridad de la capa de transporte (TLS).
feature: Configuration
role: Admin, Developer
type: Troubleshooting
exl-id: 98d91421-ebfd-4414-ade3-f25d29541874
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
source-wordcount: '252'
ht-degree: 0%
---
# AC-14985: Error al enviar correos electrónicos SMTP mediante TLS

El parche de AC-14985 corrige un problema en el que se produce un error al enviar correo electrónico del Protocolo simple de transferencia de correo (SMTP) mediante Seguridad de la capa de transporte (TLS). Esta revisión está disponible cuando está instalado [[!DNL Quality Patches Tool (QPT)]](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) 1.1.67. El ID del parche es AC-14985. Este problema está programado para solucionarse en Adobe Commerce 2.4.9.

## Productos y versiones afectados

**El parche se ha creado para la versión de Adobe Commerce:**

* Adobe Commerce (todos los métodos de implementación) 2.4.8

**Compatible con versiones de Adobe Commerce:**

* Adobe Commerce (todos los métodos de implementación) 2.4.8 - 2.4.8-p1

{{$include /help/_includes/quality-patches-tool/applicability-note.md}}

## Problema

Se produce un error al enviar correo electrónico a través de SMTP con TLS habilitado.

<u>Pasos a seguir</u>:

1. Establezca la configuración de SMTP de la siguiente manera:
* Transporte: SMTP
* Host: url.to.smtp.host
* Puerto: 587
* SSL: TLS

<u>Resultados esperados</u>:

El correo electrónico se envía correctamente sin errores.

<u>Resultados reales</u>:

Aparece el siguiente error:

```text
error:1408F10B:SSL routines:ssl3_get_record:wrong version number [] []
```

## Aplicar el parche

Para aplicar parches individuales, utilice los siguientes vínculos según el método de implementación:

* Adobe Commerce o Magento Open Source local: [[!DNL Quality Patches Tool] > Uso](/help/tools/quality-patches-tool/usage.md) en la guía [!DNL Quality Patches Tool].
* Adobe Commerce en la infraestructura de la nube: [Actualizaciones y parches > Aplicar parches](https://experienceleague.adobe.com/en/docs/commerce-on-cloud/user-guide/develop/upgrade/apply-patches) en la guía Commerce en la infraestructura de la nube.

## Lectura relacionada

Para obtener más información sobre [!DNL Quality Patches Tool], consulte:

* [[!DNL Quality Patches Tool]: herramienta de autoservicio para parches de calidad](/help/tools/quality-patches-tool/quality-patches-tool-to-self-serve-quality-patches.md) en la guía Herramientas.

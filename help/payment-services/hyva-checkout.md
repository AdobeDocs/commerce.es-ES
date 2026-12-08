---
title: Instalar [!DNL Payment Services] para el cierre de compra de Hyvä
description: Instale y configure el módulo de compatibilidad de servicios de pago para el cierre de compra Hyvä.
role: Admin, Developer
feature: Payments, Checkout, Install, Paas
badgePaas: label="Solo PaaS" type="Informative" url="https://experienceleague.adobe.com/es/docs/commerce/user-guides/product-solutions" tooltip="Se aplica solo a proyectos de Adobe Commerce en la nube (infraestructura PaaS administrada por Adobe) y a proyectos locales."
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 6388cf7b-8a81-5248-a1e4-7bb57bbe250f
    internal-label: Install
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
source-git-commit: c6d8e4ba578069e1b3ed22100aa81233d92bdfd4
workflow-type: tm+mt
source-wordcount: '340'
ht-degree: 1%
---

# Instalar [!DNL Payment Services] para el cierre de compra de Hyvä

Instale el módulo de compatibilidad de [!DNL Payment Services] para usar [!DNL Payment Services] con el cierre de compra de Hyvä en [!DNL Adobe Commerce] en la nube o de forma local o [!DNL Magento Open Source].

## Requisitos

| Componente | Versión requerida |
| --- | --- |
| [!DNL Adobe Commerce] o [!DNL Magento Open Source] | 2.4.6 o posterior |
| [!DNL Payment Services] (`magento/payment-services`) | 2.17.0 o posterior |
| Cierre de compra Hyvä | 1.3.6 o posterior |
| PHP | Una versión compatible con la versión de Commerce instalada |

Antes de instalar el módulo de compatibilidad:

* [Instalar [!DNL Payment Services]](install.md), completar la [incorporación](onboard.md) y [configurar la extensión](configure-admin.md).
* Compruebe que el cierre de compra de Hyvä esté activo.
* Compruebe que tiene acceso de Compositor a los repositorios de Magento y Hyvä.

## Instalación del módulo

Ejecute los siguientes comandos desde la raíz del proyecto de Commerce.

Para [!DNL Adobe Commerce] en la infraestructura en la nube, incorpore estos cambios en el flujo de trabajo de generación e implementación del proyecto. Consulte [Instalar la [!DNL Payment Services] extensión](install.md) para las convenciones de instalación en la nube y locales.

1. Instale el paquete:

   ```bash
   composer require magento/hyva-checkout-adobe-payment-services
   ```

1. Habilite el módulo y actualice la base de datos:

   ```bash
   bin/magento module:enable Magento_PaymentServicesHyvaCheckout
   bin/magento setup:upgrade
   ```

1. Solo en el modo de producción, compile la inyección de dependencias e implemente contenido estático:

   ```bash
   bin/magento setup:di:compile
   bin/magento setup:static-content:deploy en_GB
   ```

   Reemplace `en_GB` por la configuración regional o configuraciones regionales utilizadas por su implementación.

1. Borre la caché:

   ```bash
   bin/magento cache:clean
   ```

## Configuración de métodos de pago

1. En la barra lateral _Admin_, vaya a **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. En el panel izquierdo, expanda **[!UICONTROL Sales]** y elija **[!UICONTROL Payment Methods]**.
1. Expanda **[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]** y luego expanda **[!UICONTROL Payment Services]**.
1. Configure las formas de pago y las ubicaciones que desee ofrecer en la página del producto, el minicarrito y la página del carrito. Ver [Apple Pay](configure-admin.md#apple-pay), [Google Pay](configure-admin.md#google-pay) y [botones de pago de PayPal](configure-admin.md#paypal-payment-buttons), incluidos Pay later y Venmo.
1. Haga clic en **[!UICONTROL Save Config]** para guardar los cambios.
1. Vaya a **[!UICONTROL System]** > **[!UICONTROL Cache Management]** y, a continuación, haga clic en **[!UICONTROL Flush Cache]** para actualizar todas las cachés no válidas.

También puede ajustar **[!UICONTROL Hyvä Checkout Messages]** si es necesario. De forma predeterminada, todos los mensajes están habilitados y la duración del mensaje es de 5 segundos.

## Disponibilidad y limitaciones

* Fastlane no es compatible con los módulos de compatibilidad Hyvä y se oculta automáticamente del proceso de cierre de compra Hyvä.
* Los botones de la cartera aparecen únicamente cuando el dispositivo, el navegador, el país y la cartera del comprador son aptos.
* Apple Pay requiere la verificación de cada dominio donde se utilizan sus botones. Consulte [Configuración de Apple Pay](configure-admin.md#apple-pay).

Para validar la configuración de pago, consulta [Probar y validar](test-validate.md).

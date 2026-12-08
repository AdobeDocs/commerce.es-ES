---
title: Protección contra el fraude significativo
description: Habilite la protección contra fraudes automatizada para [!DNL Payment Services] con Signifyd.
role: Admin, User
level: Intermediate
feature: Payments, Checkout, Configuration, Security, Paas, Saas
exl-id: 440296bb-a6ff-408b-8195-3027916e4f84
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '415'
ht-degree: 0%
---
# Protección contra fraudes significativa

Puede habilitar la protección contra fraudes automatizada para [!DNL Payment Services] con la [extensión Signifyd](https://commercemarketplace.adobe.com/signifyd-module-connect.html).

Adobe Commerce es compatible con las versiones 5.4.0 y posteriores de Signifyd. [!DNL Payment Services] admite flujos Signify previos y posteriores a la autenticación.

La integración Signifyd/[!DNL Payment Services] proporciona cobertura para tarjetas de crédito, tarjetas de débito, tarjetas abovedadas, pagos a través del administrador y métodos de pago mediante PayPal y Apple Pay. Si bien algunos detalles de las transacciones no se comparten entre Payment Services y Signifyd, Signifyd proporciona una cobertura de riesgo integral para todos los métodos de pago, garantizando una protección de alto nivel.

>[!CAUTION]
>
> [Fastlane](payments-options.md#fastlane-button) no es compatible con Signifyd.

Para obtener más información sobre cómo instalar y configurar la extensión, consulte [Documentación de Signifyd](https://community.signifyd.com/support/s/article/magento-2-extension-install-guide?language=en_US#downloadandinstallingmagento2extension).

## Incorporación

Comuníquese directamente con Signifyd para incorporar la extensión y usarla con [!DNL Payment Services]; no se necesita la configuración de [!DNL Payment Services]. Puede configurar la extensión Signifyd en el Administrador una vez instalada. Signifyd gestiona cualquier soporte relacionado con esta extensión.

Al incorporar Signifyd, debe:

1. Póngase en contacto con Signifyd para configurar una nueva cuenta.
1. De manera predeterminada, Signifyd está [incluido en la lista de permitidos](https://github.com/signifyd/magento2/blob/main/docs/RESTRICT-PAYMENTS.md) para garantizar que Signifyd no dé su déclencheur para otras opciones de pago que no admite actualmente. Si deseas restringir un método de pago en particular, debes realizar cambios.
1. Confirme con Signifyd que PayPal no rechazará pedidos, a través de la configuración de protección contra fraude del comerciante en PayPal, que Signifyd pueda aprobar.
1. Habilite la extensión Signifyd para que sea compatible con [!DNL Payment Services]:
   * Cuando se usa [!DNL Payment Services] en el modo _Activo_, Signifyd debe estar en el modo de producción.
   * Cuando se usa [!DNL Payment Services] en el modo _espacio aislado_, Signifyd debe estar en modo de prueba.

## Configuración

Debido a que Signifyd realiza alguna acción sobre sus pedidos, es necesario configurar la extensión para que se comporte de manera adecuada en función de la acción de pago que estableció para [!DNL Payment Services].

Estas opciones de configuración no son compatibles con Payment Services ni con la integración de Signifyd:

* Cuando [!DNL Payment Services] está configurado con la acción de pago `Authorize` _y_ Signifyd está en modo `PostAuth` con la opción _[!UICONTROL Decline Guarantees]_&#x200B;establecida en **Crear nota de crédito**.

  Razón: [!DNL Payment Services] crea una transacción de autorización que Signifyd intenta devolver.


* [!DNL Payment Services] está configurado con la acción de pago `Authorize and Capture` _y_ Signifyd está en modo `PostAuth` con la opción _[!UICONTROL Decline Guarantees]_&#x200B;establecida en **Cancelar pedido**.

  Razón: [!DNL Payment Services] crea una transacción de captura que Signifyd intenta anular.


Consulte la documentación de Signifyd para obtener información sobre [configuración de la extensión](https://community.signifyd.com/support/s/article/magento-2-extension-install-guide?language=en_US#configuringmagento2extension).

Consulte Documentación de Signifyd para [obtener más información sobre los flujos de trabajo de pedidos](https://community.signifyd.com/support/s/article/magento-2-extension-install-guide?language=en_US#howmagento2works).

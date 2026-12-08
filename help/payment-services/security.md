---
title: Seguridad y cumplimiento
description: Revise los requisitos de seguridad y cumplimiento del sitio.
exl-id: 083c5a12-1d78-48b5-b9e3-612b104ce7e0
feature: Payments, Checkout, Compliance
redirect_from: https://experienceleague.adobe.com/docs/commerce-merchant-services/payment-services/security.html?lang=es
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
  - id: b5f00040-57a0-4a6d-a39e-383b1936c2c9
    internal-label: Compliance
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '727'
ht-degree: 0%
---
# Seguridad y cumplimiento

La seguridad es de suma importancia en [!DNL Payment Services] y no se pasa información privada o regulada por la industria de tarjetas de pago (PCI) a través de su [!DNL Payment Services].

## Seguridad de Commerce

[!DNL Adobe Commerce] y [!DNL Magento Open Source] incluyen compatibilidad con varias características de seguridad.

Consulte [Seguridad](https://experienceleague.adobe.com/es/docs/commerce-admin/systems/security/security){target="_blank"} en la guía del usuario principal para revisar las prácticas recomendadas de seguridad, y aprender a administrar las sesiones de administración y las credenciales, implementar CAPTCHA y administrar las restricciones del sitio web.

## Conformidad con PCI

La industria de tarjetas de pago (PCI) estableció un conjunto de requisitos para las empresas que aceptan pagos con tarjeta de crédito a través de Internet. Además de mantener un entorno seguro, los comerciantes que gestionan la información de las tarjetas de crédito de los clientes son responsables de cumplir algunas directrices estándar.

Consulte [Directrices de cumplimiento de PCI](https://experienceleague.adobe.com/es/docs/commerce-admin/start/compliance/payments/compliance-pci){target="_blank"} para obtener más información.

Los comerciantes pueden completar un [cuestionario de autoevaluación (SAQ)](https://www.pcisecuritystandards.org/merchants/){target="_blank"}, que es una herramienta de autovalidación para evaluar la seguridad de los datos del titular de la tarjeta.

### Campos de tarjeta de crédito

Con los campos de tarjeta de crédito, no se pasan datos regulados por PCI a través de los servicios. No tiene que almacenar ni mantener esos datos, lo que reduce considerablemente los problemas de conformidad con PCI.

### 3DS

PCI 3-D Secure (3DS) permite la autenticación del comprador con el emisor de su tarjeta de crédito al realizar compras con tarjeta de crédito en línea. Este nivel adicional de seguridad ayuda a prevenir el fraude en línea y es necesario como parte de las regulaciones de cumplimiento de la Unión Europea (UE).

[!UICONTROL Payment Services] proporciona funcionalidad 3DS para permitir que los comerciantes cumplan con las regulaciones de la UE y para proteger a los clientes y comerciantes de cualquier actividad fraudulenta en sus tiendas.

Si es un comerciante de la UE o de Gran Bretaña donde se requiere el cumplimiento de 3DS, debe activar manualmente 3DS (es `Off` de forma predeterminada) en [Administrador de configuración](configure-admin.md#credit-card-fields).

3DS es compatible con **[Campos de tarjeta de crédito](configure-admin.md#credit-card-fields)** y **[[!DNL Google Pay]](configure-admin.md#google-pay)**. Cada método de pago tiene su propia configuración de autenticación 3D Secure en el Administrador, que se puede establecer en `Always`, `When required` o `Off`.

En [!DNL Payment Services] 2.17.0 o posterior, los compradores que paguen con una [tarjeta de crédito guardada](vaulting.md) también pueden completar los desafíos de autenticación 3DS requeridos por el emisor. Una tarjeta guardada no exime a un pago de la autenticación requerida por el emisor de la tarjeta.

>[!IMPORTANT]
>
>El requisito de 3DS se aplica a las transacciones en las que el banco del titular de la tarjeta y la empresa se encuentran en el [Espacio Económico Europeo](https://www.efta.int/eea) (EEE) y Gran Bretaña. Los comerciantes estadounidenses no requieren 3DS, pero pueden habilitarlo para sus transacciones si así lo desean.

Los pedidos realizados para el comprador por el comerciante o el personal de la tienda no están configurados con medidas de cumplimiento de 3DS. Sin embargo, si el emisor de la tarjeta requiere 3DS, este paso no se puede omitir, independientemente de la configuración de [!UICONTROL Payment Services].

>[!MORELIKETHIS]
>
> * Consulte [3DS en la configuración](configure-admin.md#3ds) para obtener más información.
> * Consulte [tarjetas de prueba](https://developer.paypal.com/v5/expanded/3d-secure/test-scenarios) en la documentación para desarrolladores de PayPal para obtener más información sobre tarjetas de crédito específicas para pruebas de 3DS.

### Bóveda de tarjetas

Cuando un comprador [almacena o &quot;guarda&quot; la información de su tarjeta de crédito](vaulting.md) para futuras compras en sus tiendas, se comparte la información mínima de la tarjeta de crédito con el comprador (los últimos cuatro dígitos, la fecha de caducidad de la tarjeta y la marca de la tarjeta). La información de la tarjeta de crédito se almacena con el proveedor de pagos. Cuando una tarjeta caduca o ya no necesita guardar la información, puede eliminar ese token para que el proveedor de pagos ya no almacene la información.

Consulte [Avalúo de tarjetas de crédito](vaulting.md) para obtener más información.

### Botones de pago de PayPal

Con los botones de pago de PayPal, no se pasan datos regulados por PCI a través de sus servicios. No tiene que almacenar ni mantener esos datos, lo que reduce considerablemente los problemas de conformidad con PCI.

Por razones de seguridad, PayPal no pasa la dirección de facturación durante el proceso de pago: el país, el correo electrónico y el nombre son los únicos datos de facturación utilizados. Si lo desea, puede activar el proceso de pago y envío de PayPal para que se devuelva la dirección de facturación completa poniéndose en contacto con PayPal y completando un proceso de verificación de antecedentes.

PayPal también cuenta con una protección contra el fraude integrada que utiliza el aprendizaje automático para ayudarle a combatir el fraude. Consulta la [documentación sobre la protección del vendedor](https://www.paypal.com/us/webapps/mpp/security/seller-protection) de PayPal para obtener más información.

## Protección contra el fraude

Puede habilitar la protección contra fraudes automatizada para Payment Services con la [extensión Signifyd](https://commercemarketplace.adobe.com/signifyd-module-connect.html). Consulte [Protección contra fraudes significativa](fraud-protection.md) para obtener más información.

PayPal ofrece otras opciones para la [protección contra el fraude](https://www.paypal.com/us/cshelp/article/what-is-fraud-protection-help1014){target=_blank} en la documentación para desarrolladores:

* Consulte [Protección contra fraudes avanzada](https://www.paypal.com/us/enterprise/fraud-protection-advanced#fraud-protection-advanced){target=_blank} para obtener más información.
* Consulte [Protección contra reembolso](https://www.paypal.com/us/cshelp/article/what-is-chargeback-protection-help608){target=_blank} para obtener más información.

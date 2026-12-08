---
title: Compatibilidad para [!DNL Payment Services]
description: Aprenda si [!DNL Payment Services] está disponible en su país y si es compatible con la versión de Adobe Commerce.
role: User
level: Intermediate
feature: Payments, Checkout, Paas, Saas
exl-id: 4bef8429-5053-424d-806a-9e8b96295b1b
TQID: 'https://experienceleague.adobe.com/UUD0IiEiwh0sZKMkclOJtoC2bKYcmDN3WAWD16mfad4'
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
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '533'
ht-degree: 0%
---
# Compatibilidad para [!DNL Payment Services]

[!DNL Payment Services] está disponible para [!DNL Adobe Commerce as a Cloud Service], todas las versiones compatibles de [!DNL Adobe Commerce on Cloud], las versiones locales y Magento Open Source. Consulte la página [Política del ciclo vital](https://experienceleague.adobe.com/es/docs/commerce-operations/release/planning/lifecycle-policy) para obtener información específica de la versión.

## Requisitos previos

Para usar [!DNL Payment Services], primero debe conectar la instancia de Commerce. **Solo realiza esta conexión una vez**.

1. Si no está seguro de si la instancia está conectada, vaya a **Sistema** > Servicios > **Conector de servicios de Commerce** para ver las claves de API y los detalles del Identificador SaaS. Si esos valores están presentes, la instancia está conectada.

1. Si todavía necesita conectar su instancia, consulte las instrucciones en la página [Conector de servicios de Commerce](../landing/saas.md).

   >[!TIP]
   >
   > Vea nuestro tutorial de [Adobe Commerce Services Connector](https://experienceleague.adobe.com/es/docs/commerce-learn/tutorials/cloud-infrastructure-and-self-hosted/store-administration/adobe-commerce-services/configure-adobe-commerce-services-connector) para obtener más información.

1. Si ya ha conectado su instancia, vaya a la página [incorporación](onboard.md) para ver los pasos siguientes.

>[!IMPORTANT]
>
> Todos los comerciantes con derecho a [!DNL Payment Services] pueden usar **un espacio de datos de producción** y **dos espacios de datos de prueba**.

## Compatibilidad con Hyvä

Los módulos de compatibilidad están disponibles para los temas Hyvä y el cierre de compra Hyvä en [!DNL Adobe Commerce] y [!DNL Magento Open Source]. Consulte [Requisitos de temas Hyvä](hyva-themes.md#requirements) y [Requisitos de cierre de compra Hyvä](hyva-checkout.md#requirements) para ver las versiones compatibles y los requisitos previos.

## Experiencia estándar y avanzada [!DNL Payment Services]

[!DNL Payment Services] proporciona las opciones de pago y los flujos de incorporación de **Estándar** (Pago exprés) y **Avanzado** (totalmente compatible), según el país en el que opere.

>[!NOTE]
>
> [!DNL Payment Services] proporciona [funciones de Pago y envío exprés](../payment-services/payments-options.md) (subconjunto de opciones de pagos) para otros [países disponibles durante la incorporación](../payment-services/production.md#complete-merchant-onboarding).

### ¿Qué opción de [!DNL Payment Services] es adecuada para usted?

>[!VIDEO](https://video.tv.adobe.com/v/3447921?captions=spa)

Consulte [Connect](connect.md) para obtener más información sobre cómo configurar la extensión de [!DNL Payment Services].

>[!BEGINTABS]

>[!TAB Estándar (Pago y envío exprés)]

![cheque](assets/icon-check.png) Pago y envío mediante PayPal

![cheque](assets/icon-check.png) botón de débito o tarjeta de crédito de PayPal

![comprobar](assets/icon-check.png) configuraciones de cierre de compra personalizadas

![comprobar](assets/icon-check.png) precio estándar

![comprobar](assets/icon-check.png) **Disponible en más de 200 países**

[![más información](assets/learn-more-button.svg)](onboard.md)

>[!TAB Avanzado (Totalmente Compatible)]

![cheque](assets/icon-check.png) tarjeta de débito

![cheque](assets/icon-check.png) crédito de PayPal

![comprobar](assets/icon-check.png) campos de tarjeta de crédito

![comprobar](assets/icon-check.png) botón Apple Pay

![comprobar](assets/icon-check.png) botón Google Pay

![comprobar](assets/icon-check.png) botones de pago de PayPal

![comprobar](assets/icon-check.png) botón Venmo

![cheque](assets/icon-check.png) botón de débito o tarjeta de crédito de PayPal

![cheque](assets/icon-check.png) botón Pagar más tarde

![comprobar](assets/icon-check.png) configuraciones de cierre de compra personalizadas

![comprobar](assets/icon-check.png) precios personalizados

![comprobar](assets/icon-check.png) (capacidades de precios L2/L3 - solo EE. UU.)

![comprobar](assets/icon-check.png) Disponible en 37 países, entre ellos Australia, Austria, Bélgica, Bulgaria, Canadá, China, Chipre, República Checa, Dinamarca, Estonia, Finlandia, Francia, Alemania, Grecia, Hong Kong, Hungría, Irlanda, Italia, Japón, Letonia, Liechtenstein, Lituania, Luxemburgo, Malta, México, Países Bajos, Noruega, Polonia, Portugal, Rumania, Singapur, Eslovaquia, Eslovenia, España, Suecia, Reino Unido, Estados Unidos. **Tarifas negociadas disponibles en Estados Unidos (US), Canadá (CA), Australia (AU), Francia (FR), Reino Unido (GB), Italia (IT), Países Bajos (NL), Alemania (DE)**

[![más información](assets/learn-more-button.svg)](onboard.md)

>[!ENDTABS]

Consulte las páginas [Política del ciclo vital](https://experienceleague.adobe.com/es/docs/commerce-operations/release/planning/lifecycle-policy) y [[!DNL Payment Services] Notas de la versión](release-notes.md) para obtener más información específica de la versión y la versión.

Para obtener las instrucciones completas e iniciar el proceso de incorporación, consulta [Introducción a [!DNL Payment Services]](onboard.md).

### Tarjetas de crédito y divisas aceptadas

[!DNL Payment Services] acepta las monedas de los países en los que está disponible. Consulte [Configuración de moneda](https://experienceleague.adobe.com/es/docs/commerce-admin/stores-sales/site-store/currency/currency-configuration) para obtener más información sobre la configuración de tasas de moneda.

Para obtener más información sobre las divisas y los métodos de pago disponibles con los productos y servicios de PayPal, consulte las siguientes páginas:

* [Documentación sobre monedas admitidas](https://developer.paypal.com/reports/reference/supported-currencies).

* [Documentación sobre métodos de pago](https://developer.paypal.com/payment-methods).

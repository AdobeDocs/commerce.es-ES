---
title: Incorporando flujo de [!DNL Payment Services]
description: Conecte su instancia a [!DNL Payment Services] completando la incorporación para su implementación de Adobe Commerce, con pasos de zona protegida y producción para PaaS, local y SaaS.
role: User
level: Intermediate
exl-id: 1ee8c660-0941-4378-a1d7-ae45de3de211
feature: Payments, Checkout, Integration, Paas, Saas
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
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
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
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '650'
ht-degree: 0%
---
# Incorporando flujo de [!DNL Payment Services]

Para empezar a usar [!DNL Payment Services], debe completar algunos pasos de incorporación. Para obtener más información, seleccione la opción de Adobe Commerce que mejor se ajuste a la instancia y la versión de su organización.

Este diagrama de flujo muestra el proceso general de incorporación de [!DNL Payment Services] en todas las versiones:

![Flujo de incorporación](assets/flow-payment-services.png){width="700" zoomable="yes"}

Vea a continuación su versión de Adobe Commerce específica para incorporar con [!DNL Payment Services].

## Implementación de Hyvä

Si su tienda usa Hyvä, complete la instalación, incorporación y configuración de [!DNL Payment Services] antes de instalar el módulo de compatibilidad. Consulte [Temas Hyvä](hyva-themes.md) y [Cierre de compra Hyvä](hyva-checkout.md) para ver los requisitos e instrucciones de instalación.

## Identificación de la instancia y la versión

### ADOBE COMMERCE o MAGENTO OPEN SOURCE | v2.4.7+

Estos diagramas de flujo muestran el proceso general de incorporación de [!DNL Payment Services] con un Adobe Commerce o Magento Open Source posterior a la versión 2.4.7.

>[!BEGINTABS]

>[!TAB espacio aislado]

Este diagrama de flujo muestra el proceso de integración de la zona protegida con una Adobe Commerce o Magento Open Source posterior a la versión 2.4.7, donde [!DNL Payment Services] se incluye con Adobe Commerce.

![Flujo de incorporación](assets/flow-sandbox-configuration-onboarding-2.4.7.png){width="700" zoomable="yes"}

**Pasos de incorporación para las versiones v2.4.7+, parte 1: espacio aislado**

1. [Conecte su instancia](connect.md#configure-commerce-services) a los servicios de Commerce. Esta conexión solo debe completarse una vez por cada instancia de Commerce. [!BADGE Solo PaaS]{type=Informative tooltip="Solo se aplica a proyectos de Adobe Commerce en la nube (infraestructura PaaS administrada por Adobe)."}
1. [Configuración del servicio de zona protegida](sandbox.md#sandbox-onboarding)
1. Probar pagos en un entorno [sandbox](sandbox.md#test-in-sandbox-environment).

[![más información](assets/learn-more-button.svg)](https://helpx.adobe.com/es/legal/product-descriptions/payment-services-for-Adobe-Commerce-and-Magento-Open-Source-On-demand-Services.html)

>[!TAB Producción]

Este diagrama de flujo muestra los pasos de producción necesarios para habilitar [!DNL Payment Services].

![Flujo de incorporación](assets/flow-production-payment-services.png){width="700" zoomable="yes"}

**Pasos de incorporación para las versiones v2.4.7+, parte 2: producción**

1. Para comenzar a procesar pagos de prueba, [establece [!DNL Payment Services] como tu método de pago](production.md#set-payment-services-as-payment-method) en modo de espacio aislado.
1. [Solicite el derecho de pagos](production.md#request-payments-entitlement-from-adobe) para habilitar la incorporación activa.
1. [Incorporación completa del comerciante](production.md#complete-merchant-onboarding) para habilitar los pagos activos para los sitios web de Commerce.
1. [Obtén tu [!DNL Payment Services] ID de comerciante](production.md#configure-pricing-tier) y envíaselo a Ventas para configurar el nivel de precios correcto.
1. [Activar [!DNL Payment Services] en el modo Activo](production.md#enable-live-payments) para comenzar a procesar pagos activos.
1. Pruebe pagos en los entornos [sandbox](sandbox.md#test-in-sandbox-environment) y [production](production.md#test-in-production).

[![más información](assets/learn-more-button.svg)](production.md)

>[!ENDTABS]

### ADOBE COMMERCE o MAGENTO OPEN SOURCE | v2.4.0-2.4.6 [!BADGE Solo PaaS]{type=Informative tooltip="Solo se aplica a proyectos de Adobe Commerce en la nube (infraestructura PaaS administrada por Adobe)."}

Estos diagramas de flujo muestran el proceso general de incorporación de [!DNL Payment Services] con Adobe Commerce o Magento Open Source versiones 2.4.0 a 2.4.6. Para comenzar la incorporación, descargue e instale [!DNL Payment Services].

>[!BEGINTABS]

>[!TAB espacio aislado]

Este diagrama de flujo muestra los pasos de la zona protegida necesarios para incorporar [!DNL Payment Services] con Adobe Commerce o las versiones 2.4.0 a 2.4.6 de Magento Open Source.

![Flujo de incorporación](assets/flow-sandbox-installation-configuration-onboarding-2.4.0.png){width="700" zoomable="yes"}

**Pasos de incorporación para las versiones v2.4.0-2.4.6, parte 1: espacio aislado**

1. [Instale la [!DNL Payment Services] extensión](install.md#get-payment-services) si es necesario.
1. [Obtener credenciales de API](connect.md#obtain-api-credentials).
1. [Conecte su instancia](connect.md#configure-commerce-services) a los servicios de Commerce. Esta conexión solo debe completarse una vez por cada instancia de Commerce.
1. [Configuración del servicio de zona protegida](sandbox.md#sandbox-onboarding)
1. Probar pagos en un entorno [sandbox](sandbox.md#test-in-sandbox-environment).

[![más información](assets/learn-more-button.svg)](https://helpx.adobe.com/es/legal/product-descriptions/payment-services-for-Adobe-Commerce-and-Magento-Open-Source-On-demand-Services.html)

>[!TAB Producción]

Este diagrama de flujo muestra el proceso general para habilitar [!DNL Payment Services] en un entorno de producción con las versiones 2.4.0 a 2.4.6 de Adobe Commerce o Magento Open Source.

![Flujo de incorporación](assets/flow-production-payment-services.png){width="700" zoomable="yes"}

**Pasos de incorporación para las versiones v2.4.0-2.4.6, parte 2: Producción**

1. Para comenzar a procesar pagos de prueba, [establece [!DNL Payment Services] como tu método de pago](production.md#set-payment-services-as-payment-method) en modo de espacio aislado.
1. [Solicite el derecho de pagos](production.md#request-payments-entitlement-from-adobe) para habilitar la incorporación activa.
1. [Incorporación completa del comerciante](production.md#complete-merchant-onboarding) para habilitar los pagos activos para los sitios web de Commerce.
1. [Obtén tu [!DNL Payment Services] ID de comerciante](production.md#configure-pricing-tier) y envíaselo a Ventas para configurar el nivel de precios correcto.
1. [Activar [!DNL Payment Services] en el modo Activo](production.md#enable-live-payments) para comenzar a procesar pagos activos.
1. Pagos de prueba, tanto en entornos de [espacio aislado](sandbox.md#test-in-sandbox-environment) como de [producción](production.md#test-in-production).

[![más información](assets/learn-more-button.svg)](onboard.md)

>[!ENDTABS]

>[!NOTE]
>
>Si no configura los servicios de Commerce en el Administrador (parte 1), no puede configurar la zona protegida ni los pagos activos.

>[!MORELIKETHIS]
>
> * [Solucionar problemas [!DNL Payment Services] instalación](https://experienceleague.adobe.com/es/docs/experience-cloud-kcs/kbarticles/ka-26826)
> * [Cuenta de zona protegida de PayPal no verificada](https://experienceleague.adobe.com/es/docs/experience-cloud-kcs/kbarticles/ka-26836)
> * [Datos de informe [!DNL Payment Services] aplazados](https://experienceleague.adobe.com/es/docs/experience-cloud-kcs/kbarticles/ka-26837)
> * [La tarjeta de crédito de prueba falla con PayPal al procesar pagos en un entorno limitado](https://experienceleague.adobe.com/es/docs/experience-cloud-kcs/kbarticles/ka-26825)
> * [Deshabilitar la [!DNL Payment Services] extensión](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/configure-store/extensions#manage-extensions-1)
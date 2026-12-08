---
title: Guía de [!DNL Payment Services]
description: Público al que va dirigida esta documentación de [!DNL Payment Services] para [!DNL Adobe Commerce].
seo-title: Adobe Commerce Payments Services Audience
seo-description: Describes contents of the [!DNL Payment Services] for Adobe Commerce documentation
exl-id: 30b23f26-9aac-4a24-a607-2431455fc935
feature: Payments, Checkout, Paas, Saas
recommendations: noCatalog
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
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '553'
ht-degree: 1%
---

# Guía de [!DNL Payment Services]

[!DNL Payment Services] para Adobe Commerce y Magento Open Source es una solución de pago totalmente integrada que le permite supervisar de manera eficiente los datos de pagos y pedidos de todas sus tiendas en un solo lugar: su panel de Commerce.

Con una implementación sencilla, actualizaciones automáticas y una interfaz intuitiva, la gestión de pagos nunca ha sido tan sencilla.  Este sistema optimizado no solo reduce la complejidad operativa, sino que también mejora la experiencia del cliente al ofrecer opciones de pago rápidas, fiables y seguras. Al aprovechar [!DNL Payment Services], los comerciantes pueden centrarse en el crecimiento de su negocio y, al mismo tiempo, proporcionar a sus clientes una experiencia de cierre de compra fluida y fiable.

Esta guía ofrece una descripción general de las características y ventajas de [!DNL Payment Services], junto con información esencial sobre la incorporación y la implementación, incluidas instrucciones detalladas para la configuración y administración de los servicios.

Esta guía describe:

![comprobar](assets/icon-check.png) Información general sobre el propósito, los beneficios y las características clave, como las capacidades de informes y el cumplimiento de la seguridad.

![comprobar](assets/icon-check.png) la compatibilidad y las opciones de experiencia de pago disponibles (determinadas por la región) y los métodos de pago admitidos.

![comprobar](assets/icon-check.png) la documentación paso a paso sobre la incorporación, las opciones de configuración, la configuración de la zona protegida (para pruebas) y la configuración de producción (para procesar pagos activos).

![comprobar](assets/icon-check.png) herramientas para administrar y supervisar pagos, incluyendo informes financieros, procesamiento de reembolsos y anulaciones.

![comprobar](assets/icon-check.png) recursos adicionales, como prácticas recomendadas, canales de soporte y notas de la versión, para actualizaciones continuas.

## Explorar la documentación de [!DNL Payment Services]

Si tiene curiosidad acerca de cómo [!DNL Payment Services] puede transformar sus operaciones comerciales o necesita más orientación técnica sobre [!DNL Payment Services] para Adobe Commerce y Magento Open Source, esta guía le cubre.

Para obtener una descripción general de las soluciones de pago listas para usar, incluidas las características y ventajas, comience con [Ventajas principales](introduction.md). Para obtener instrucciones paso a paso sobre la implementación, vaya a [Incorporación](onboard.md).

Para las tiendas que usan Hyvä, consulta las instrucciones de instalación de [Hyvä Themes](hyva-themes.md) y [Hyvä Checkout](hyva-checkout.md).

<table style="table-layout:fixed">
<tr style="border: 0;">
<td valign="top" style="text-align: center;">
   <div>
      <a href="introduction.md">
      <img alt="Servicios de pago" src="assets/benefits.jpg">
      <strong >Ventajas principales</strong>
      </a>
   </div>
   <p>
      <em>Descubre cómo los Servicios de pago pueden transformar tu negocio. Más información acerca de las características y ventajas principales</em>
   </p>
</td>
<td valign="top" style="text-align: center;">
   <div>
      <a href="compatibility.md">
      <img alt="Servicios de pago" src="assets/compatibility.jpg">
      <strong>Compatibilidad</strong>
      </a>
   </div>
   <p>
      <em>Explore la disponibilidad del mercado, los métodos de pago compatibles y los estándares de seguridad y conformidad de Adobe</em>
   </p>
</td>
<td valign="top" style="text-align: center;">
   <div>
      <a href="onboard.md">
      <img alt="Servicios de pago" src="assets/onboard.jpg">
      <strong>Incorporación</strong>
      </a>
   </div>
   <p>
      <em>Vea guías paso a paso y documentación técnica para ayudarle con la configuración e incorporación</em>
   </p>
</td>
<tr style="border: 0;">
<td valign="top" style="text-align: center;">
   <div>
      <a href="configure-admin.md">
      <img alt="Servicios de pago" src="assets/configuration.jpg">
      <strong>Configuración</strong>
      </a>
   </div>
   <p>
      <em>Personaliza tu configuración y prueba tu experiencia de pago y envío para comenzar a procesar pagos en vivo</em>
   </p>
</td>
<td valign="top" style="text-align: center;">
   <div>
      <a href="reporting.md">
      <img alt="Servicios de pago" src="assets/reporting.jpg">
      <strong>Informes</strong>
      </a>
   </div>
   <p>
      <em>Acceda a informes para administrar operaciones y rastrear el rendimiento en todos los pedidos y métodos de pago</em>
   </p>
</td>
<td valign="top" style="text-align: center;">
   <div>
      <a href="release-notes.md">
      <img alt="Servicios de pago" src="assets/resources.jpg">
      <strong>Recursos</strong>
      </a>
   </div>
   <p>
      <em>Examine vínculos útiles, tutoriales en vídeo e instrucciones para ponerse en contacto con la atención al cliente</em>
   </p>
</td>
</table>

>[!MORELIKETHIS]
>
> * [[!DNL Adobe Commerce] Guía del usuario de 2.4](https://experienceleague.adobe.com/es/docs/commerce-admin/user-guides/home): documentación centrada en el comerciante para [!DNL Adobe Commerce] y [!DNL Magento Open Source]
> * [[!DNL Adobe Commerce] Guía del usuario de 2.4](https://experienceleague.adobe.com/es/docs/commerce-admin/user-guides/home): documentación centrada en el desarrollador utilizada para generar y personalizar [!DNL Adobe Commerce] o [!DNL Magento Open Source]
> * [Notas de la versión](release-notes.md): obtenga más información sobre próximas versiones, detalles del producto y qué versiones de Adobe Commerce admiten la extensión [!DNL Payment Services]
> * [Centro de ayuda](https://experienceleague.adobe.com/es/docs/commerce-knowledge-base/kb/overview)—Busque [!DNL Payment Services] artículos de solución de problemas relacionados en la base de conocimiento
> * [Entradas de soporte técnico](https://experienceleague.adobe.com/es/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case): Los clientes de Commerce pueden enviar un ticket para recibir ayuda adicional

## Asistencia

Si necesita información o tiene preguntas que no se tratan en esta guía acerca de [!DNL Payment Services], póngase en contacto con su representante de ventas de [!DNL Payment Services] o use los recursos disponibles en su casa de [!DNL Payment Services]:

>[!VIDEO](https://video.tv.adobe.com/v/3448230?captions=spa)

Ver [¿Qué opción  [!DNL Payment Services]  es la adecuada para usted?](compatibility.md#which-payment-services-option-is-right-for-you) tema para comprobar cuál es la opción [!DNL Payment Services] más adecuada para usted.

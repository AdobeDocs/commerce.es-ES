---
title: Preparar la página de inicio de sesión en Luma Storefront
description: Permita que los compradores inicien sesión para los agentes de IA en una tienda de Luma con una página de inicio de sesión de [!DNL Adobe Commerce] y una pantalla de consentimiento.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '159'
ht-degree: 0%
---

# Configuración del inicio de sesión en una tienda de Luma

[!BADGE Solo PaaS]{type=Informative url="https://experienceleague.adobe.com/es/docs/commerce/user-guides/product-solutions" tooltip="Se aplica solo a proyectos de Adobe Commerce en la nube (infraestructura PaaS administrada por Adobe) y a proyectos locales."}

En una tienda de Luma, el comprador inicia sesión en una página de [!DNL Adobe Commerce], por lo que el inicio de sesión utiliza la sesión de cliente de [!DNL Adobe Commerce]:

1. En la [configuración de la tienda](../authentication.md#storefront-settings), mantén la **[!UICONTROL Sign-in URL]** sugerida, la página de inicio de sesión nativa (`customer/account/login`) o ingresa otra página de inicio de sesión de tu tienda Luma. La página debe iniciar sesión con el comprador en la sesión de cliente [!DNL Adobe Commerce].

1. Tras el inicio de sesión, el comprador vuelve a la solicitud de autorización y aprueba el acceso solicitado en una pantalla de consentimiento. La pantalla de consentimiento no se muestra de nuevo para ámbitos que el comprador ya ha aprobado para el cliente.

## Siguiente paso {#next-step}

Vuelva a [Configurar la autenticación de comprador](../authentication.md#activate) y activar el MCP de comprador.

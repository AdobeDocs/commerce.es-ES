---
title: Conectar [!DNL Adobe Brand Concierge] a Commerce
description: Conecte [!DNL Adobe Brand Concierge] a su almacén de [!DNL Adobe Commerce] en la interfaz de usuario del compositor, revise las habilidades de Commerce preconfiguradas y pruebe los resultados en la vista previa.
role: Admin, Developer
feature: Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '548'
ht-degree: 0%
---

# Conectar [!DNL Adobe Brand Concierge] a Commerce

Conectar [!DNL Adobe Brand Concierge] al servidor MCP del comprador [!DNL Adobe Commerce] en la interfaz de usuario del compositor [!DNL Adobe Brand Concierge]. A continuación, revise las aptitudes de Commerce y pruébelas en la vista previa.

>[!IMPORTANT]
>
>Desde la interfaz de usuario del compositor de [!DNL Adobe Brand Concierge], puede configurar la conexión solo para [!DNL Adobe Commerce] en la infraestructura en la nube o de forma local. Para proyectos de Commerce que usen [!DNL Adobe Commerce as a Cloud Service] o [!DNL Adobe Commerce Optimizer], comuníquese con el administrador de cuentas de [!DNL Adobe Commerce] y el equipo de implementación de Adobe para solicitar la configuración.

## Requisitos previos {#prerequisites}

- Su organización está aprovisionada para [!DNL Adobe Brand Concierge]. Para obtener acceso, póngase en contacto con el equipo de su cuenta de Adobe. Consulte la [[!DNL Adobe Brand Concierge] documentación](https://experienceleague.adobe.com/es/docs/brand-concierge/content/home){target="_blank"}.
- Su implementación de Commerce tiene configurados [!DNL Catalog Service] y [!DNL Live Search], y cumple los [requisitos previos de Shopper MCP Server](/help/shopper-mcp/prerequisites.md) restantes.
- Tiene el ID de entorno y la clave de API del conector de servicios públicos de Commerce para el entorno de Commerce al que desea conectarse. Un administrador de Commerce puede proporcionar ambos servicios. Ver [Identificar su entorno](/help/shopper-mcp/connect.md#identify-environment).

## Elija la ruta de configuración {#deployment}

La ruta de configuración depende de dónde se implemente el proyecto de Adobe Commerce:

- **[!DNL Adobe Commerce]en infraestructura en la nube o local:** Continúe con [Conectarse al servidor MCP del comprador](#connect).
- **[!DNL Adobe Commerce as a Cloud Service]o [!DNL Adobe Commerce Optimizer]:** Póngase en contacto con el administrador de cuentas de [!DNL Adobe Commerce] para solicitar la configuración de conexión.  Una vez configurada la conexión, continúe con [Revisar las aptitudes de Commerce](#review-skills).

## Conectar con el servidor MCP del comprador {#connect}

1. En la interfaz de usuario del compositor [!DNL Adobe Brand Concierge], abra **[!UICONTROL Browse integrations]**.

   <!-- TBD (SME): Add the navigation path to Browse integrations in the composer UI. -->

1. Haga clic en la tarjeta **[!UICONTROL Commerce MCP]**.

   Se abre el panel de configuración **[!UICONTROL Commerce MCP]**.

   ![Panel de configuración de MCP de Commerce en la página Examinar integraciones de la interfaz de usuario del compositor](assets/cfg-comm-bc.png){width="600" zoomable="yes"}

   <!-- TBD: Replace this screenshot with a sharper capture from the demo environment (Poornima). -->

1. Complete los campos y haga clic en **[!UICONTROL Done]**. Consulte [Campos de conexión](#fields).

### Campos de conexión {#fields}

| Campo | Requerido | Descripción |
| --- | --- | --- |
| [!UICONTROL Instance name] | Sí | Un nombre que identifica esta conexión de Commerce en [!DNL Adobe Brand Concierge], como `Commerce MCP`. |
| [!UICONTROL Environment ID] | Sí | El ID del entorno de Commerce. Una vez que lo ingrese, haga clic en **[!UICONTROL Fetch details]** para cargar el sitio web, almacenar y almacenar las opciones de vista. |
| [!UICONTROL Website code] | Sí | El sitio web al que conectarse. Select de la lista. |
| [!UICONTROL Store code] | Sí | Tienda a la que conectarse. Select de la lista. |
| [!UICONTROL Store view code] | Sí | La vista de la tienda para conectarse. Determina la configuración regional y los datos relacionados que ven los compradores. Select de la lista. |
| [!UICONTROL API key] | Sí | La clave API del conector de servicios de Commerce públicos para el mismo entorno. No introduzca la clave privada. |
| [!UICONTROL Magento endpoint] | No | La dirección URL de Commerce GraphQL, normalmente la dirección URL de base de almacén más `/graphql`. |

<!-- TBD (SME): Confirm the definition of Instance name and when Magento endpoint is needed for Brand Concierge (it is used for cart and checkout requests in Shopper MCP Server, which Brand Concierge does not use yet). -->

## Revisar las aptitudes de Commerce {#review-skills}

Después de conectarse, [!DNL Adobe Brand Concierge] agrega las dos habilidades de Commerce. Ambas están preconfiguradas a partir de plantillas, por lo que, en la mayoría de los casos, solo necesita revisar y aceptar cada aptitud.

![Tarjetas de aptitudes de Adobe Commerce Catalog Discovery y Adobe Commerce Product Comparison en la página de aptitudes de exploración](assets/commerce-skills.png){width="600" zoomable="yes"}

<!-- TBD: Replace this screenshot with sharper captures of the two skill cards from the demo environment (Poornima). -->

### Revisar la aptitud de detección de catálogos {#catalog-discovery}

1. En la página **[!UICONTROL Browse skills]**, haga clic en **[!UICONTROL Adobe Commerce Catalog Discovery]**.
1. Revise la descripción de la aptitud y las instrucciones, y edítelas si su experiencia necesita un comportamiento diferente.
1. Acepte la configuración.

### Revisar la aptitud de comparación de productos {#product-comparison}

1. En la página **[!UICONTROL Browse skills]**, haga clic en **[!UICONTROL Adobe Commerce Product Comparison]**.
1. Revise la descripción de la aptitud y las instrucciones, y edítelas si su experiencia necesita un comportamiento diferente.
1. Acepte la configuración.

<!-- TBD (SME): Add the exact label of the accept action, and note any skill settings that merchants commonly change. -->

## Prueba de la integración {#test}

Use la vista previa para confirmar que [!DNL Adobe Brand Concierge] devuelve los productos correctos del catálogo.

1. Abra la previsualización.
1. Escriba una pregunta de producto, como `Show me running shoes under $100`.
1. Confirme que los productos devueltos existen en la vista de la tienda conectada y que sus nombres y precios son correctos.

<!-- TBD (SME, Codrina): Confirm the preview workflow and labels, and add screenshots when the demo environment is ready. -->

Si la búsqueda no devuelve resultados, confirme que [!DNL Live Search] está habilitado y que los datos del catálogo están disponibles. Si los resultados muestran productos o datos incorrectos, compruebe el ID de entorno y los códigos de vista del sitio web, el almacén y el almacén. Para ver más comprobaciones, consulte [Conexión y herramientas](/help/shopper-mcp/troubleshooting.md#connection).

## Temas relacionados {#related}

- [Resumen de integración de [!DNL Adobe Brand Concierge]](overview.md)
- [Información general sobre Shopper MCP Server](/help/shopper-mcp/overview.md)
- [Documentación de [!DNL Adobe Brand Concierge]](https://experienceleague.adobe.com/es/docs/brand-concierge/content/home)

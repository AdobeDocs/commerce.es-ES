---
title: Resumen de integración de [!DNL Adobe Brand Concierge]
description: Aprenda cómo [!DNL Adobe Brand Concierge] utiliza el servidor MCP de comprador para llevar su catálogo [!DNL Adobe Commerce] a la comparación y descubrimiento de productos conversacional.
role: Admin, Developer, Leader
feature: Integration
recommendations: noCatalog
source-git-commit: 388fee81e7fc03e96b95944e5a851389c9832010
workflow-type: tm+mt
source-wordcount: '378'
ht-degree: 1%
---

# Resumen de integración de [!DNL Adobe Brand Concierge]

[!DNL Adobe Brand Concierge] es una aplicación de Adobe para generar experiencias conversacionales de marca en el sitio web. Los compradores formulan preguntas en lenguaje natural y [!DNL Adobe Brand Concierge] respuestas con el contenido y los productos de su marca. Para obtener más información, consulte la [[!DNL Adobe Brand Concierge] documentación](https://experienceleague.adobe.com/es/docs/brand-concierge/content/home).

[!DNL Adobe Commerce] se integra con [!DNL Adobe Brand Concierge] para:

- Haga que los catálogos de productos grandes y complejos estén disponibles para una detección y participación personalizadas.
- Proporcionar precios precisos y datos de inventario en tiempo real, para que los compradores puedan tomar decisiones de compra bien informadas.
- Impulse la conversión sin fricciones con la desprotección en contexto ([proximamente](#upcoming)).
- Genere lealtad de marca a largo plazo con soporte posterior a la compra y recomendaciones futuras ([próximas](#upcoming)).

Con esta integración, los compradores pueden encontrar productos en su catálogo y compararlos en la conversación, utilizando los datos de productos en vivo.

>[!IMPORTANT]
>
>La interfaz de usuario del compositor de [!DNL Adobe Brand Concierge] solo puede configurar la conexión de [!DNL Adobe Commerce] en la infraestructura en la nube o de forma local. Si usa [!DNL Adobe Commerce as a Cloud Service] o [!DNL Adobe Commerce Optimizer], no configure la conexión usted mismo. Póngase en contacto con el administrador de cuentas de [!DNL Adobe Commerce] y el equipo de implementación de Adobe configurará la conexión automáticamente.

## Funcionamiento de la integración {#how-it-works}

[!DNL Adobe Brand Concierge] se conecta a [!DNL Adobe Commerce] mediante [Shopper MCP Server](/help/shopper-mcp/overview.md). Brand Concierge utiliza las herramientas del Protocolo de contexto de modelo (MCP) del servidor para recuperar los datos del catálogo. No llama directamente a las API de REST o GraphQL subyacentes.

[!DNL Adobe Brand Concierge] organiza lo que su agente puede hacer en *aptitudes*. Cada aptitud de Commerce utiliza una o más herramientas de Shopper MCP Server.

![[!DNL Adobe Commerce] se conecta a [!DNL Adobe Brand Concierge] a través del servidor MCP del comprador](assets/comm-smcp-bc.png){width="500" zoomable="yes"}

<!-- TBD (SME): The diagram lists "Cart & orders" and "Requests and shopping actions," which suggests cart and checkout work in Brand Concierge today. Update the diagram to show discovery and comparison only, or label cart and checkout as upcoming. -->

## Aptitudes disponibles {#skills}

| Aptitud | Qué hace para los compradores | Herramientas de Shopper MCP Server |
| --- | --- | --- |
| [!UICONTROL Adobe Commerce Catalog Discovery] | Busca productos por palabra clave o atributo, busca variantes y devuelve detalles completos para un producto. | `product_search`, `searchable_attributes`, `product_facets`, `product_data`, `product_variants` |
| [!UICONTROL Adobe Commerce Product Comparison] | Compara dos o más productos uno al lado del otro. | `product_data` |

La detección de catálogos usa herramientas de búsqueda, por lo que [!DNL Live Search] debe estar configurado. Ver [Requisitos previos del servidor MCP del comprador](/help/shopper-mcp/prerequisites.md#live-search).

La habilidad Descubrimiento de catálogos utiliza herramientas de búsqueda para encontrar productos en su catálogo de Commerce. Estas herramientas dependen de [!DNL Live Search], que debe configurarse antes de usar la aptitud. Ver [Requisitos previos del servidor MCP del comprador](/help/shopper-mcp/prerequisites.md#live-search).

## Próximas funciones {#upcoming}

Adobe planea agregar estas funcionalidades a la integración de Commerce para [!DNL Adobe Brand Concierge]:

- Carro y cierre de compra en la conversación
- Soporte posterior a la compra
- Recomendaciones de productos

Por ahora, los compradores completan las compras en tu tienda. Cuando estén listos para comprar, [!DNL Adobe Brand Concierge] los vincula a la página del producto, donde pueden agregar el artículo al carro de compras y realizar el cierre de compra.

## Siguiente paso {#next-step}

[Conectar [!DNL Adobe Brand Concierge] a Commerce](connect.md)

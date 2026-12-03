---
title: Capacidades de Commerce agente
description: Explore [!DNL Adobe Commerce] capacidades comerciales auténticas para la detección de productos de IA, las compras conversacionales, el enriquecimiento de datos de productos y la visibilidad de la marca.
role: Admin, Developer, Leader, User
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: ec73dddeedc88f1908443740c07f58593cf94c52
workflow-type: tm+mt
source-wordcount: '429'
ht-degree: 0%
---

# Capacidades comerciales de la agencia

El comercio agéntico utiliza agentes de IA para ayudar a los compradores a descubrir y evaluar los productos y avanzar hacia una compra. Los compradores pueden delegar partes de una tarea y tomar el control cuando necesiten tomar una decisión. Las capacidades de [!DNL Adobe Commerce] admiten diferentes partes de este recorrido a través de conexiones de agentes, compras conversacionales, enriquecimiento de datos de productos y visibilidad de la marca. Las acciones disponibles dependen del producto y de la implementación.

## Conectar agentes de IA

[!DNL Adobe Commerce] El servidor MCP del comprador, basado en el Protocolo de contexto de modelo (MCP), expone las funciones de catálogo y tienda de [!DNL Adobe Commerce] como herramientas para clientes de IA compatibles. Los agentes pueden utilizar estas herramientas para buscar productos, recuperar detalles de productos y administrar carros de compras cuando sea compatible. Esto permite a los clientes utilizar [!DNL Adobe Commerce] sin llamar directamente a sus API de REST o GraphQL. Las herramientas disponibles dependen de la implementación y la configuración del inquilino.

Más información sobre [Shopper MCP Server](../../shopper-mcp/overview.md).

## Compatibilidad con las compras conversacionales

[!DNL Brand Concierge] puede usar las herramientas de Shopper MCP Server para detectar y comparar productos. La introducción en el catálogo hace que la información del producto esté disponible para [!DNL Brand Concierge], mientras que el servidor MCP de comprador proporciona herramientas para buscar en el catálogo y recuperar detalles del producto. En la integración actual de [!DNL Adobe Commerce], los compradores continúan en la tienda para agregar productos al carro de compras y completar el cierre de compra.

Más información sobre la [[!DNL Brand Concierge] integración con Commerce](../../comm-bc-integration/overview.md).

## Mejorar la visibilidad de la marca

[!DNL AI Product Discovery] es una funcionalidad [!DNL Adobe Commerce] nativa que enriquece la información del producto para la detección de IA. El enriquecimiento de la página de detalles del producto (PDP) prepara hechos estructurados del producto, como atributos, variantes, opciones, relaciones de categoría, precios y disponibilidad, para los rastreadores de IA. Utiliza [!DNL Optimize at Edge] sin cambiar la tienda orientada al comprador. El enriquecimiento de catálogo mejora los nombres y las descripciones de los productos para alinearlos con la intención del comprador. Los comerciantes pueden revisar y aprobar las sugerencias antes de aplicarlas al catálogo [!DNL Adobe Commerce], y las reglas de control de marca pueden guiar la copia sugerida. Más información sobre [[!DNL AI Product Discovery]](https://experienceleague.adobe.com/en/docs/commerce-admin/ai-product-discovery/guide-overview).

[!DNL Adobe Brand Visibility] es una integración con [!DNL Adobe Commerce] que ayuda a los comerciantes a revisar las oportunidades de visibilidad de productos y marcas en las experiencias de detección de IA. La integración varía según la arquitectura del catálogo. Los comerciantes pueden conectar un catálogo [!DNL Adobe Commerce] directamente o usar [!DNL Adobe Commerce Optimizer] como intermediario para catálogos de terceros. Más información sobre la [[!DNL Adobe Brand Visibility] integración con Commerce](../../comm-abv-integration/overview.md).

## Cómo encajan las capacidades

Estas funciones admiten diferentes etapas del recorrido del cliente. Descubrimiento de productos de IA y [!DNL Adobe Brand Visibility] ayudan a los comerciantes a preparar la información del producto y mejorar la visibilidad del producto en las experiencias de descubrimiento de IA. Shopper MCP Server expone las funciones admitidas de [!DNL Adobe Commerce] a los agentes y [!DNL Brand Concierge] usa los datos del producto y las herramientas de Shopper MCP Server para admitir la detección conversacional de productos. Juntos, admiten el descubrimiento y la participación para ayudar a los clientes a encontrar y, en última instancia, comprar productos en su tienda.

Para obtener una guía de arquitectura más amplia, consulte [Diseño de una plataforma de comercio para compradores y agentes de IA](../guidance-and-insights/agentic-commerce/architectural-foundations-agentic-commerce.md).

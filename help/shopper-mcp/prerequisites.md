---
title: Requisitos previos del servidor MCP de comprador
description: Revise los servicios de Commerce, los datos del catálogo y los requisitos de acceso para conectar su implementación de [!DNL Adobe Commerce] al servidor MCP del comprador.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 7d7310758c3dcf9b4564a31e548b3f9dd5bc213b
workflow-type: tm+mt
source-wordcount: '614'
ht-degree: 1%
---

# Requisitos previos

El servidor MCP de comprador responde a las solicitudes con servicios de Commerce, como los servicios de catálogo, búsqueda y recomendaciones. Los servicios que configure y el modo en que lo haga dependen de la implementación. Para cada implementación, los servicios que necesitan sus casos de uso deben estar configurados y en uso. No basta con instalar o incluir un servicio.

Complete los siguientes pasos en orden.

## Paso 1: Identificar el tipo de implementación {#deployment}

| Implementación | Servicios de Commerce | Lo que ha configurado |
| --- | --- | --- |
| [!DNL Adobe Commerce as a Cloud Service] | Incluido | Omitir [Paso 2](#catalog-data). [Configure los servicios](#services) que sus casos de uso necesitan. |
| [!DNL Adobe Commerce Optimizer] | Incluido | Omitir [Paso 2](#catalog-data). [Configure los servicios](#services) que sus casos de uso necesitan. |
| [!DNL Adobe Commerce] en infraestructura en la nube o local | Se instala por separado | [Hacer que los datos del catálogo estén disponibles](#catalog-data) y [configurar los servicios](#services) que sus casos de uso necesitan. |

## Paso 2: Hacer que los datos del catálogo estén disponibles {#catalog-data}

Este paso se aplica solamente a [!DNL Adobe Commerce] en la infraestructura en la nube o en línea. Elija una opción:

| Opción | Cuándo se debe utilizar |
| --- | --- |
| [[!DNL Catalog Service]](/help/catalog-service/overview.md) | Ya está usando [!DNL Catalog Service] o planea hacerlo. |
| [Módulo de habilitación del catálogo MCP del comprador](install-enablement-module.md) | Desea exportar los datos del catálogo a [!DNL Adobe Commerce] servicios SaaS sin configurar [!DNL Catalog Service]. |

>[!IMPORTANT]
>
>El módulo de habilitación del catálogo MCP del comprador comparte información del catálogo, incluidos productos, atributos, precios y categorías, con los servicios SaaS de Adobe. Antes de instalarla, confirme que su organización aprueba el uso compartido de estos datos.

## Paso 3: Configurar los servicios que necesita {#services}

Solicite al administrador de Commerce que configure cada servicio que necesiten sus casos de uso:

| Servicio | Lo que habilita | Utilizado por |
| --- | --- | --- |
| Datos del catálogo: [[!DNL Catalog Service]](/help/catalog-service/overview.md) o el [módulo de habilitación del catálogo MCP del comprador](#catalog-data) ([!DNL Adobe Commerce] en la infraestructura en la nube o de forma local). Incluido en [!DNL Adobe Commerce as a Cloud Service] y [!DNL Adobe Commerce Optimizer]. | Datos de producto, categoría y variante | Todas las herramientas de descubrimiento de productos |
| [[!DNL Live Search]](/help/live-search/overview.md) ([!DNL Adobe Commerce]) o [descubrimiento de productos](/help/optimizer/merchandising/rules/overview.md) ([!DNL Adobe Commerce Optimizer]) | Búsqueda de productos, facetas de búsqueda y búsqueda de categorías | `product_search`, `searchable_attributes`, `product_facets`, `search_categories`. Consulte [Paso 4](#live-search). |
| [[!DNL Product Recommendations]](/help/product-recommendations/overview.md) ([!DNL Adobe Commerce]) o [Recommendations](/help/optimizer/merchandising/recommendations/overview.md) ([!DNL Adobe Commerce Optimizer]) | Recomendaciones de productos | `product_recommendations` |
| [[!DNL Payment Services]](/help/payment-services/guide-overview.md) ([!DNL Adobe Commerce] en infraestructura en la nube o local, [!DNL Adobe Commerce as a Cloud Service]) | Pagos de monedero, como [!DNL Google Pay] | `get_payment_configuration`, `create_payment_order`, `get_payment_order`. Ver [Configuración [!DNL Google Pay]](payments-integration.md). |

## Paso 4: Configurar la búsqueda {#live-search}

El comportamiento de las herramientas de búsqueda depende de la configuración de la búsqueda:

| Configuración de búsqueda | Resultado |
| --- | --- |
| [!DNL Live Search] o la detección de productos está configurada | Shopper MCP Server utiliza la configuración de búsqueda, incluidas las facetas, la clasificación y las reglas de comercialización. Los agentes de IA devuelven los mismos resultados que los compradores ven en su tienda. |
| No se ha configurado ningún servicio de búsqueda | Shopper MCP Server vuelve a una búsqueda básica. Los resultados pueden diferir de la tienda. |
| Utiliza otro proveedor de búsqueda, como [!DNL Algolia] | No necesita configurar [!DNL Live Search]. Incluya las API de su proveedor en el servidor MCP del comprador con [herramientas personalizadas](custom-tools/create-server.md), que están en [acceso anticipado](early-access.md). |

Para obtener resultados consistentes, configure [!DNL Live Search] en el administrador de Commerce aunque su tienda no lo use.

<!-- TBD (SME): Confirm where Adobe Commerce Optimizer customers configure the search behavior that Shopper MCP Server uses, and whether the basic search fallback also applies to Adobe Commerce Optimizer. -->

## Paso 5 (opcional): Instalación del módulo de habilitación de autenticación MCP de comprador {#authentication}

Instale este módulo solamente si los agentes necesitan actuar para compradores con sesión iniciada, por ejemplo, para pagos autenticados, y solo en [!DNL Adobe Commerce] en infraestructura en la nube o locales. El módulo no proporciona datos de catálogo. Ver [Cuando necesite este módulo](authentication/install-module.md#when-needed).

- [!DNL Adobe Commerce as a Cloud Service] incluye las capacidades del módulo. Vaya a [Configurar la autenticación de comprador](authentication.md).
- [!DNL Adobe Commerce Optimizer] no utiliza el módulo. Ver [Configurar la autenticación de comprador para Adobe Commerce Optimizer](authentication/aco-merchant.md).

## Obtener acceso {#request-access}

La detección de productos y la administración del carro de compras suelen estar disponibles. Los clientes que participan en el programa de acceso anticipado pueden acceder a las herramientas personalizadas y de cierre de compra. Para unirte, consulta [Acceso anticipado](early-access.md).

Adobe asigna un punto de conexión y detalles de conexión para su inquilino y entorno. Para obtenerlos, comuníquese con el representante de [!DNL Adobe Commerce]. Realice pruebas en un entorno que no sea de producción antes de utilizar la producción.

## Pasos siguientes {#next-step}

| Implementación | Siguiente paso |
| --- | --- |
| [!DNL Adobe Commerce] en infraestructura en la nube o local | Si eligió el módulo en el paso 2, [instale el módulo de habilitación del catálogo MCP de comprador](install-enablement-module.md). Para compradores con sesión iniciada, [instale el módulo de habilitación de autenticación MCP de comprador](authentication/install-module.md). Luego [conéctese al servidor MCP del comprador](connect.md). |
| [!DNL Adobe Commerce as a Cloud Service] | Para compradores con sesión iniciada, [configura la autenticación de comprador](authentication.md). Luego [conéctese al servidor MCP del comprador](connect.md). |
| [!DNL Adobe Commerce Optimizer] | [Conectarse al servidor MCP del comprador](connect.md). |

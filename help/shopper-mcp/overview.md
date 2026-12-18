---
title: Información general sobre Shopper MCP Server
description: Descubra cómo Shopper MCP Server permite que los asistentes de IA busquen en su catálogo [!DNL Adobe Commerce], administren carros de compras y comprueben los compradores, así como las herramientas que admite cada implementación.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
product_v2:
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: b5ce8718-c3af-4fdb-a1e9-fca32f83a87c
    internal-label: Implementation
source-git-commit: 006b1c7eca1622f6e8eb4695a8df175de262fa99
workflow-type: tm+mt
source-wordcount: '725'
ht-degree: 0%
---

# Información general sobre Shopper MCP Server

El servidor MCP del comprador [!DNL Adobe Commerce] permite que los asistentes de IA compatibles utilicen las herramientas del Protocolo de contexto de modelo (MCP) para la detección de catálogos, la administración del carro de compras y el cierre de compra. Expone las capacidades de Commerce existentes a cualquier agente o cliente compatible, incluido [[!DNL Adobe Brand Concierge]](/help/comm-bc-integration/overview.md), de modo que el cliente no necesita llamar directamente a las API de REST o GraphQL subyacentes.

El servidor MCP del comprador admite [!DNL Adobe Commerce] en infraestructura en la nube o local, [!DNL Adobe Commerce as a Cloud Service] y [!DNL Adobe Commerce Optimizer].

## Cómo funciona {#how-it-works}

Un cliente MCP envía solicitudes JSON-RPC 2.0 a través de HTTP al extremo del servidor MCP del comprador configurado para el entorno de destino. Solicite encabezados que identifiquen el inquilino y el entorno, y especifique el ámbito de datos: sitio web, almacén y vista de almacén para [!DNL Adobe Commerce] en la nube o local, o la vista de catálogo para [!DNL Adobe Commerce as a Cloud Service with CCDM] y [!DNL Adobe Commerce Optimizer]. El servidor MCP del comprador utiliza este contexto para procesar la solicitud y, a continuación:

- Responde a las solicitudes de descubrimiento de productos de los servicios de Commerce, como los servicios de catálogo, búsqueda y recomendaciones.
- Enruta las solicitudes de carro y cierre de compra a su backend de Commerce.
- Reenvía solicitudes de [herramientas personalizadas](custom-tools/create-server.md) al servidor [!DNL Adobe App Builder] que usted registró.

## Casos de uso {#use-cases}

Los agentes compatibles pueden utilizar las herramientas disponibles para admitir estos escenarios de tienda:

- **Buscar productos.** Interprete la solicitud de un comprador, busque en el catálogo y perfeccione los resultados con filtros o contexto de categoría.
- **Evaluar productos.** Recupere detalles del producto y variantes configurables, resuma las diferencias entre productos y, si las recomendaciones están configuradas, sugiera productos relacionados.
- **Administrar un carro de compras.** Agregar productos a un carro de compras de invitado, mostrar contenido y totales, cambiar cantidades y quitar artículos.
- **Retirar como invitado** ([acceso anticipado](early-access.md)). Recopile los detalles de pago de los huéspedes, ofrezca opciones de envío y pago, y realice el pedido después de que el comprador lo confirme. Ver [Pedido de llamada para pago y envío de invitados](tools-reference.md#guest-checkout). Para aceptar [!DNL Google Pay], consulte [Configuración [!DNL Google Pay]](payments-integration.md).
- **Retirar como comprador registrado** ([acceso anticipado](early-access.md)). Una vez que el comprador inicie sesión desde el agente, utilice su carro de compras, direcciones y cuenta para cerrar la compra y consultar sus pedidos. Ver [Configurar la autenticación de comprador](authentication.md).

Para ver las herramientas y dependencias detrás de cada escenario, consulte la [Referencia de herramientas](tools-reference.md).

El siguiente vídeo muestra un asistente de compra de demostración que utiliza Shopper MCP Server para realizar el descubrimiento de productos, la administración del carro de compras y el cierre de compra en una sola conversación.

>[!VIDEO](https://video.tv.adobe.com/v/3492317?captions=spa)

## Disponibilidad por implementación {#availability}

| Grupo de herramientas | [!DNL Adobe Commerce] en infraestructura en la nube o local | [!DNL Adobe Commerce as a Cloud Service] | [!DNL Adobe Commerce Optimizer] |
| --- | --- | --- | --- |
| [Descubrimiento de productos](tools-reference.md#product-discovery) | Disponible de forma general | Disponible de forma general | Disponible de forma general |
| [Administración del carro de compras](tools-reference.md#cart-management) | Disponible de forma general | Disponible de forma general | No disponible ([!DNL Adobe Commerce Optimizer] no tiene backend de transacción Commerce). Use [herramientas personalizadas](custom-tools/create-server.md) (planificadas) basadas en las API de su sistema de comercio de terceros. |
| [Cierre de compra](tools-reference.md#checkout) | [Acceso anticipado](early-access.md) | [Acceso anticipado](early-access.md) | No disponible ([!DNL Adobe Commerce Optimizer] no tiene backend de transacción Commerce). Use [herramientas personalizadas](custom-tools/create-server.md) (planificadas) basadas en las API de su sistema de comercio de terceros. |
| [Herramientas personalizadas](custom-tools/create-server.md) | [Acceso anticipado](early-access.md) | [Acceso anticipado](early-access.md) | Planificado |

La disponibilidad de la herramienta también depende de la habilitación de funcionalidades y la configuración del inquilino. La respuesta activa `tools/list` para su conexión es autoritativa. Para obtener información sobre las funcionalidades de acceso anticipado y cómo solicitar una invitación, consulte [Acceso anticipado](early-access.md).

## Disponibilidad regional {#regions}

| Implementación | Regiones compatibles | Otras regiones |
| --- | --- | --- |
| [!DNL Adobe Commerce as a Cloud Service] | América del Norte (NA), Unión Europea (UE), Australia (AU), Reino Unido (UK), Singapur (SG), India (IN) y Japón (JP) | Muy pronto |
| [!DNL Adobe Commerce Optimizer] | América del Norte (NA), Unión Europea (UE), Australia (AU), Reino Unido (UK), Singapur (SG), India (IN) y Japón (JP) | Muy pronto |
| [!DNL Adobe Commerce] en infraestructura en la nube o local | América del Norte (NA) | Todas las regiones ruta a América del Norte |

Las herramientas de pago y envío solo están disponibles para el acceso anticipado en Norteamérica (NA), la Unión Europea (UE), el Reino Unido (Reino Unido), Singapur (SG) y Australia (AU). Todavía no están disponibles en la India (IN) y Japón (JP), ni siquiera para el acceso anticipado. Ver [acceso anticipado](early-access.md#regions).

## Introducción {#get-started}

Siga la ruta para la implementación. Para ver los detalles de cada paso, consulte [Requisitos previos](prerequisites.md).

| Implementación | Ruta |
| --- | --- |
| [!DNL Adobe Commerce] en infraestructura en la nube o local | &#x200B;1. Complete [los requisitos previos](prerequisites.md).<br>2. Opcional, para la desprotección autenticada: [instale el módulo de habilitación de autenticación MCP del comprador](authentication/install-module.md) y, a continuación, [configure la autenticación de comprador](authentication.md).<br>3. [Conectarse al servidor MCP del comprador](connect.md). |
| [!DNL Adobe Commerce as a Cloud Service] | &#x200B;1. Complete [los requisitos previos](prerequisites.md).<br>2. Opcional, para desprotección autenticada: [configurar autenticación de comprador](authentication.md).<br>3. [Conectarse al servidor MCP del comprador](connect.md). |
| [!DNL Adobe Commerce Optimizer] | &#x200B;1. Complete [los requisitos previos](prerequisites.md).<br>2. [Conectarse al servidor MCP del comprador](connect.md).<br>3. Opcional, para el cierre de compra: cree [herramientas personalizadas](custom-tools/create-server.md) que llamen a las API de cierre de compra de su sistema de comercio de terceros, luego [configure la autenticación de comprador para las herramientas personalizadas](authentication/aco-merchant.md) y [configure su agente de IA](authentication/aco-agent.md). Se han planificado las herramientas personalizadas de [!DNL Adobe Commerce Optimizer]. |

En [!DNL Adobe Commerce] en la infraestructura en la nube o en línea y [!DNL Adobe Commerce as a Cloud Service], también puede [crear herramientas personalizadas](custom-tools/create-server.md) para la funcionalidad específica de la empresa.

## Documentación relacionada {#related}

- [Integrar [!DNL Adobe Brand Concierge] con Commerce](/help/comm-bc-integration/overview.md)
- [Configuración de servicios de Commerce](/help/information-center/implementation-guides/set-up-commerce-services.md)
- [Tiendas](/help/information-center/storefronts/overview.md)

---
title: Programa de acceso anticipado del servidor MCP del comprador
description: Conozca qué capacidades de Shopper MCP Server están en acceso anticipado, dónde están disponibles y cómo solicitar una invitación para pagar y herramientas personalizadas.
role: Admin, Developer, Leader
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 3b5861fd4ff44655e8ecf53de50bbe61aaa146ec
workflow-type: tm+mt
source-wordcount: '298'
ht-degree: 0%
---

# Programa de acceso anticipado

La detección de productos y la administración del carro de compras suelen estar disponibles y no requieren inscripción. Las funcionalidades de esta página están en acceso anticipado, por lo que necesita una invitación para unirse al programa de acceso anticipado antes de poder utilizarlas.

## Funciones de acceso anticipado {#capabilities}

| Capacidad | Qué incluye | Implementaciones compatibles |
| --- | --- | --- |
| [Pago y envío](tools-reference.md#checkout) | Herramientas de pago para invitados, que incluyen envío, facturación y selección de métodos de pago, ubicación de pedidos y búsqueda de pedidos para invitados. Ver [Configurar [!DNL Google Pay]](payments-integration.md) para [!DNL Google Pay]. | [!DNL Adobe Commerce] en infraestructura en la nube o local, [!DNL Adobe Commerce as a Cloud Service] |
| [Herramientas personalizadas](custom-tools/create-server.md) | Sus propias herramientas, creadas en [!DNL Adobe App Builder] y registradas con el servidor MCP de Shopper. Utilice herramientas personalizadas para añadir funcionalidades específicas a la empresa o para incorporar API de otros proveedores, como un servicio de búsqueda de terceros. | [!DNL Adobe Commerce] en infraestructura en la nube o local, [!DNL Adobe Commerce as a Cloud Service]. Se ha planificado la compatibilidad con herramientas personalizadas para [!DNL Adobe Commerce Optimizer]. |

## Disponibilidad regional {#regions}

Las herramientas de pago y envío solo están disponibles para el acceso anticipado en Norteamérica (NA), la Unión Europea (UE), el Reino Unido (Reino Unido), Singapur (SG) y Australia (AU). Todavía no están disponibles en la India (IN) y Japón (JP), ni siquiera para el acceso anticipado.

Hay herramientas personalizadas disponibles para el acceso anticipado en todas las regiones donde Shopper MCP Server esté disponible, para las [implementaciones admitidas](#capabilities). Consulte [Disponibilidad regional](overview.md#regions).

## Solicitar acceso anticipado {#request}

Para solicitar una invitación, envía un correo electrónico a [commerceeap@adobe.com](mailto:commerceeap@adobe.com) que incluya lo siguiente:

- La capacidad que desea utilizar: cierre de compra, herramientas personalizadas o ambas
- Su tipo de implementación
- Su entorno de destino, y si es de producción o de no producción
- Su caso de uso previsto

El equipo de Adobe responde con los siguientes pasos y los requisitos de idoneidad. Una vez inscritas, prueben las funcionalidades de acceso anticipado en un entorno que no sea de producción antes de utilizarlas en producción.

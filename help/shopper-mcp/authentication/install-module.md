---
title: Instalación del módulo de habilitación de autenticación MCP de comprador
description: Instale el módulo de habilitación de autenticación MCP de Shopper en [!DNL Adobe Commerce] en la infraestructura en la nube o de forma local para agregar el servidor OAuth 2.0 y registrar su tienda con el servidor MCP de Shopper.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 4f38353c1d4b900f6452dfe57aba87e0d719965b
workflow-type: tm+mt
source-wordcount: '255'
ht-degree: 0%
---

# Instalación del módulo de habilitación de autenticación MCP de comprador

[!BADGE Solo PaaS]{type=Informative url="https://experienceleague.adobe.com/es/docs/commerce/user-guides/product-solutions" tooltip="Se aplica solo a proyectos de Adobe Commerce en la nube (infraestructura PaaS administrada por Adobe) y a proyectos locales."}

El módulo de habilitación de autenticación MCP de comprador agrega el servidor OAuth 2.0 de [!DNL Adobe Commerce] que permite a los compradores iniciar sesión desde un agente de IA y registrar su tienda con el servidor MCP de comprador. Es el primer paso en [configurar la autenticación de comprador](../authentication.md).

## Cuando necesite este módulo {#when-needed}

| Desea que los agentes | ¿Módulo necesario? |
| --- | --- |
| Buscar, examinar y comparar productos | No |
| Administrar un carro de invitados | No |
| Leer o actualizar el carro, los pedidos, las direcciones, el perfil o la lista de deseos de un comprador que ha iniciado sesión | Sí, en [!DNL Adobe Commerce] en infraestructura en la nube o local |

El módulo no proporciona datos de catálogo. Consulte [Requisitos previos](../prerequisites.md#catalog-data).

[!DNL Adobe Commerce as a Cloud Service] incluye estas funcionalidades, por lo que no es necesario instalar el módulo allí.

<!-- TBD (SME, dilie or Codrina): Confirm that store registration (Activate on the Shopper MCP page) is needed only for shopper authentication, and not for guest product discovery or guest cart connections. If every store must register, update the table above. -->

## Antes de empezar {#before-you-begin}

- Complete [requisitos previos](../prerequisites.md).
- Configure las claves de API del conector de servicios de Commerce para el entorno de producción o de zona protegida que desee conectar. Consulte [Conector de servicios de Commerce](https://experienceleague.adobe.com/es/docs/commerce/user-guides/integration-services/saas).

## Instalación del módulo {#install}

1. Añada el módulo. También instala el servidor OAuth 2.0 [!DNL Adobe Commerce] (`adobe-commerce/module-oauth2-server`):

   ```bash
   composer require adobe-commerce/module-shopper-mcp-enablement
   bin/magento setup:upgrade
   ```

1. En el modo de producción, compile el código e implemente contenido estático.

   ```bash
   bin/magento setup:di:compile
   bin/magento setup:static-content:deploy
   ```

El servidor OAuth 2.0 está activo en cuanto se instala el módulo.

## Siguiente paso {#next-step}

[Configurar la autenticación de comprador](../authentication.md)

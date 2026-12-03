---
title: Instalación del módulo de habilitación del catálogo MCP del comprador
description: Instale el módulo de habilitación del catálogo MCP de Shopper en [!DNL Adobe Commerce] en la infraestructura en la nube o de forma local para exportar los datos del catálogo para el servidor MCP de Shopper.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '197'
ht-degree: 0%
---

# Instalación del módulo de habilitación del catálogo MCP de comprador

El módulo de habilitación del catálogo MCP de Shopper es una forma opcional para que [!DNL Adobe Commerce] en implementaciones locales o de infraestructura en la nube ponga los datos del catálogo a disposición del servidor MCP de Shopper. Exporta datos de catálogo de su instancia de Commerce a [!DNL Adobe Commerce] servicios SaaS. Si ya usa [!DNL Catalog Service], no necesita este módulo.

El módulo solo proporciona datos de catálogo. No configura [!DNL Live Search] ni [!DNL Product Recommendations]. Consulte [Configurar los servicios que necesita](prerequisites.md#services).

## Antes de empezar {#before-you-begin}

- Confirme que su organización aprueba el uso compartido de información de catálogo, incluidos productos, atributos, precios y categorías, con los servicios SaaS de Adobe.
- Confirme que los trabajos cron y los indexadores se están ejecutando.

## Instalación del módulo {#install}

1. Añada e instale el módulo:

   ```bash
   composer require magento/module-storefront-mcp-enablement --no-update
   composer update magento/module-storefront-mcp-enablement --with-dependencies
   bin/magento setup:upgrade
   ```

1. Configure las claves API del conector de servicios de Commerce.

   <!-- TBD (SME): Link to the Commerce Services Connector configuration topic. -->

1. Iniciar la sincronización inicial del catálogo:

   ```bash
   bin/magento saas:resync --feed productattributes
   bin/magento saas:resync --feed products
   bin/magento saas:resync --feed scopesCustomerGroup
   bin/magento saas:resync --feed scopesWebsite
   bin/magento saas:resync --feed prices
   bin/magento saas:resync --feed productoverrides
   bin/magento saas:resync --feed variants
   bin/magento saas:resync --feed categories
   bin/magento saas:resync --feed categoryPermissions
   ```

La sincronización inicial puede tardar entre aproximadamente 30 minutos y varias horas, según el tamaño y la complejidad del catálogo.

Para obtener detalles acerca de cómo administra el módulo los tipos de productos personalizados, consulte [Compatibilidad con tipos de productos personalizados en la exportación de datos del catálogo SaaS](/help/data-export/custom-product-types.md).

## Siguiente paso {#next-step}

[Conectar con el servidor MCP del comprador](connect.md)

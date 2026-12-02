---
title: Enriquecimiento de página de detalles del producto
description: Descubra cómo [!DNL Adobe Brand Visibility] utiliza su catálogo conectado para encontrar detalles de productos ocultos a los agentes de IA y ofrece páginas de productos enriquecidas en el perímetro de CDN.
feature: Opportunities
autotag-review: '2026-05-15T17:46:41.487Z'
TQID: 'https://experienceleague.adobe.com/l4hTGNNg1NW40ceI00P41KZBSGcqmr-t1RWM-NXtRV4'
product_v2:
  - id: d830747e-f8f3-4fce-8eff-d53b333b1639
    internal-label: Adobe Brand Visibility
feature_v2:
  - id: c0713b97-4af8-4c41-b742-5afcc6ced468
    internal-label: Insights
subfeature_v2:
  - id: e1b649f0-0a61-46e4-9082-64d5cb2576c6
    internal-label: Opportunities
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '219'
ht-degree: 0%
---

# Enriquecimiento de página de detalles del producto

La oportunidad de enriquecimiento de la página de detalles del producto (PDP) encuentra páginas de producto en las que los agentes de IA no pueden acceder a todos los detalles del producto disponibles en el catálogo conectado. Compara el contenido de la tienda que los agentes de IA pueden leer con los datos del catálogo y las superficies a las que les faltan atributos, variantes y características del producto.

Al implementar una optimización de PDP, se entrega a través de [Optimizar en Edge](https://experienceleague.adobe.com/es/docs/brand-visibility/using/resources/optimize-at-edge/overview) en el perímetro de CDN y solo se sirve a los agentes de IA. Los compradores ven las páginas sin cambios y el catálogo, el código de la tienda y el backend comercial no se modifican.

El enriquecimiento de PDP funciona de la misma manera para cada [origen de catálogo](../overview.md#supported-sources).

Para revisar e implementar sugerencias, consulte [Enriquecer páginas de detalles del producto](https://experienceleague.adobe.com/es/docs/brand-visibility/using/dashboards/opportunities/enrich-product-detail-pages) en la documentación de [!DNL Adobe Brand Visibility].

## Verificar una optimización implementada {#verify}

1. En [!DNL Adobe Brand Visibility], abra la oportunidad y vaya a **[!UICONTROL Fixed Suggestions]**.
1. Busque la página con el estado **[!UICONTROL Optimized]** y haga clic en **[!UICONTROL View Live]**.
1. Compruebe la página de productos orientada al comprador para confirmar que no ha cambiado.

<!-- TBD (SME): Confirm what View Live shows (the AI-agent version of the page?), and whether there is a recommended way to check the AI-facing response directly. -->

## Reversión de una optimización {#rollback}

Revertir la optimización de [!DNL Adobe Brand Visibility]. Edge deja de ofrecer la versión enriquecida y los agentes de IA reciben la página original.

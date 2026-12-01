---
title: Resumen de enriquecimiento
description: Aprenda a encontrar oportunidades de Commerce en [!DNL Adobe Brand Visibility], leer sus métricas y estados de sugerencias, y comparar el enriquecimiento del catálogo de productos y de la página de detalles del producto.
role: Admin, User
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '275'
ht-degree: 0%
---
# Resumen de enriquecimiento

Después de [conectar un catálogo comercial](../connect-to-abv/overview.md), [!DNL Adobe Brand Visibility] proporciona dos oportunidades de Commerce:

| Oportunidad | Qué hace | Dónde van los cambios aprobados |
| --- | --- | --- |
| [Enriquecimiento del catálogo de productos](enrich-product-catalog.md) | Sugiere nombres de productos y descripciones más claros en los casos en los que la copia es fina, vaga o incoherente. | Su catálogo. El destino depende de tu [origen del catálogo](../overview.md#supported-sources). |
| [Enriquecimiento de la página de detalles del producto](enrich-product-detail-pages.md) | Identifica los detalles del producto a los que los agentes de IA no pueden acceder en la tienda. | Servido a los agentes de IA en el perímetro de la CDN mediante [Optimizar en Edge](https://experienceleague.adobe.com/en/docs/brand-visibility/using/resources/optimize-at-edge/overview). La tienda orientada al comprador no cambia. |

## Abra las oportunidades de Commerce {#open-opportunities}

1. En el carril izquierdo de [!DNL Adobe Brand Visibility], haga clic en **[!UICONTROL Opportunities]**.
1. Haga clic en **[!UICONTROL Commerce Opportunity]**.
1. Seleccione **[!UICONTROL Product Catalog Enrichment]** o **[!UICONTROL Product Detail Page Enrichment]**.

![Filtro de oportunidades de Commerce y tipos de optimización](../assets/abv-opportunities.png)

## Métricas de oportunidad {#metrics}

| Oportunidad | Qué aparece en la lista |
| --- | --- |
| Enriquecimiento del catálogo de productos | URL evaluadas para la calidad del enriquecimiento |
| Enriquecimiento de página de detalles del producto | Páginas de producto con huecos de visibilidad de datos del catálogo |

Ambas vistas incluyen **Tráfico agéntico**, que informa de visitas e interacciones iniciadas por agentes de inteligencia artificial.

## Estados de sugerencias {#suggestion-states}

Ambas oportunidades organizan las sugerencias en estas vistas:

| Ver | Contiene |
| --- | --- |
| [!UICONTROL Current Suggestions] | Elementos nuevos o activos para revisar. |
| [!UICONTROL Fixed Suggestions] | Elementos que ha implementado o resuelto. El enriquecimiento del catálogo de productos muestra el estado **[!UICONTROL Applied]**. El enriquecimiento de la página de detalles del producto muestra el estado **[!UICONTROL Optimized]** y una acción **[!UICONTROL View Live]**. |
| [!UICONTROL Ignored Suggestions] | Elementos que ha decidido no abordar. |

Una sugerencia de catálogo implementado se marca **[!UICONTROL Stale]** cuando el valor del catálogo activo ya no coincide con la sugerencia, por ejemplo, después de una importación o una edición manual en el administrador. Ver [Anulaciones e ingesta de catálogo](enrich-product-catalog.md#overrides-ingestion).

<!-- TBD (SME): Confirm which view Stale suggestions appear in, and whether Stale also applies to PDP enrichment. -->

Para ver los pasos de revisión, implementación y reversión en la interfaz [!DNL Adobe Brand Visibility], consulte la [[!DNL Adobe Brand Visibility] documentación de oportunidades](https://experienceleague.adobe.com/en/docs/brand-visibility/using/dashboards/opportunities/enrich-product-catalog).

---
title: Enriquecimiento del catálogo de productos
description: Obtenga información sobre cómo [!DNL Adobe Brand Visibility] enriquece los nombres y las descripciones de los productos, cómo comprobar las actualizaciones del catálogo y cómo otros procesos de ingesta interactúan con ellas.
feature: Opportunities
autotag-review: '2026-05-15T17:45:51.619Z'
TQID: 'https://experienceleague.adobe.com/5ihGQ8L-37uWsZSDo4TVCUPBPqsqqQ5waGbH3VKPIig'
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
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '600'
ht-degree: 0%
---

# Enriquecimiento del catálogo de productos

La oportunidad de ampliar el catálogo de productos encuentra productos cuyos nombres y descripciones son demasiado genéricos, demasiado técnicos o demasiado ambiguos para que los modelos de lenguaje grande (LLM) los interpreten. [!DNL Adobe Brand Visibility] utiliza los datos del catálogo conectado para generar sugerencias más claras y con mayor número de intenciones.

<!-- TBD (SME): The previous draft said "Catalog Agent uses product data available through Adobe Commerce Optimizer." Confirm whether "Catalog Agent" is a user-facing name worth introducing, and whether the data source is Adobe Commerce Optimizer for all catalog sources. -->

Para revisar e implementar sugerencias, consulte [Enriquecimiento del catálogo de productos](https://experienceleague.adobe.com/en/docs/brand-visibility/using/dashboards/opportunities/enrich-product-catalog) en la documentación de [!DNL Adobe Brand Visibility]. Esta página explica lo que sucede en el catálogo después de la implementación.

## Hacia dónde va el enriquecimiento implementado {#where-enrichment-goes}

| Origen del catálogo | Resultado |
| --- | --- |
| [!DNL Adobe Commerce] en infraestructura en la nube o local, o [!DNL Adobe Commerce as a Cloud Service] | El nombre y la descripción enriquecidos se aplican al producto en el catálogo [!DNL Adobe Commerce]. |
| [!DNL Adobe Commerce Optimizer] | Los valores enriquecidos se almacenan en la capa [!DNL Adobe Brand Visibility]. El catálogo base no se ha modificado. |
| Plataforma de comercio de terceros | Los valores enriquecidos se almacenan en la capa [!DNL Adobe Brand Visibility] de [!DNL Adobe Commerce Optimizer]. Su [integración de sincronización y recuperación](../connect-to-abv/third-party/sync-back.md) los escribe en su plataforma. |

## Verificar actualizaciones del catálogo {#verify-catalog-updates}

Después de implementar un enriquecimiento en [!DNL Adobe Brand Visibility], compruebe el producto en el catálogo.

### [!DNL Adobe Commerce] catálogo {#verify-commerce}

Estos pasos se aplican a [!DNL Adobe Commerce] en la infraestructura en la nube o en línea y a [!DNL Adobe Commerce as a Cloud Service].

1. Inicie sesión en el administrador de [!DNL Adobe Commerce].
1. Ir a **[!UICONTROL Catalog]** > **[!UICONTROL Products]**.
1. Busque el SKU mediante filtros y el selector de vista de tienda, según sea necesario.
1. Abra el producto en modo de edición.

   El formulario del producto muestra el nombre del producto enriquecido.

   ![Campo de nombre de producto después de [!DNL Adobe Brand Visibility] enriquecimiento](../assets/abv-admin-name.png)

1. Expanda **[!UICONTROL Content]** y busque el campo de descripción.

   Si ha implementado cambios de descripción, aparecerá la descripción enriquecida.

   ![Campo de descripción después de [!DNL Adobe Brand Visibility] enriquecimiento](../assets/abv-admin-description.png)

Para conservar un valor ingresado manualmente en lugar del enriquecimiento, seleccione **[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Product Name]** o **[!UICONTROL Override [!DNL Adobe Brand Visibility] provided Description]**.

### [!DNL Adobe Commerce Optimizer] {#verify-optimizer}

Lea el producto a través de una vista de catálogo que incluya la capa [!DNL Adobe Brand Visibility]. La respuesta devuelve el catálogo base con el nombre enriquecido y la descripción combinados en. Para ver una consulta de ejemplo, vea [Leer el producto enriquecido](../connect-to-abv/third-party/sync-back.md#build-sync-back-app).

<!-- TBD (SME): Add steps for viewing the Adobe Brand Visibility layer in the Adobe Commerce Optimizer user interface. The previous draft had a placeholder copy of the Commerce Admin steps here. -->

### Plataforma de comercio de terceros {#verify-third-party}

1. Compruebe los valores enriquecidos en [!DNL Adobe Commerce Optimizer], tal como se describe en la sección anterior.
1. Confirme que la integración de sincronización de retorno recibió el evento de catálogo y escribió los valores enriquecidos en el campo que eligió en la plataforma.

### Tienda {#verify-storefront}

Busque el SKU en su tienda y abra la página de detalles del producto. Confirme que el nombre y la descripción coinciden con el enriquecimiento aprobado. Compruebe también los canales descendentes que utilizan los mismos campos de catálogo.

## Reversión de un enriquecimiento {#rollback}

Revertir el enriquecimiento en [!DNL Adobe Brand Visibility].

- **[!DNL Adobe Commerce Optimizer]y de terceros:** [!DNL Adobe Commerce Optimizer] quitan el valor de la capa, por lo que la vista del catálogo devuelve el valor base original. Para una plataforma de terceros, la integración sync-back escribe el valor original de nuevo. Ver [Reversión de identificador](../connect-to-abv/third-party/sync-back.md#handle-rollback).
- **[!DNL Adobe Commerce]en infraestructura en la nube o local, o [!DNL Adobe Commerce as a Cloud Service]:** <!-- TBD (SME): Describe what happens to the product fields in the Commerce catalog on rollback. -->

## Anulaciones e ingesta de catálogo {#overrides-ingestion}

Para un catálogo [!DNL Adobe Commerce], otros procesos, como llamadas a la API de REST, importaciones de CSV, fuentes de PIM y ediciones manuales en el administrador, pueden actualizar los mismos campos de producto que [!DNL Adobe Brand Visibility].

| ¿Qué sucede? | Resultado |
| --- | --- |
| Un proceso externo envía el valor que existía **antes de la implementación de** | El valor implementado mediante [!DNL Adobe Brand Visibility] permanece en vigor. La oportunidad no se revierte automáticamente. |
| Un proceso externo envía un valor **new** | [!DNL Adobe Commerce] acepta el nuevo valor. [!DNL Adobe Brand Visibility] marca normalmente la oportunidad como **[!UICONTROL Stale]**. |
| Alguien edita el valor manualmente en el administrador | El valor Admin tiene prioridad. [!DNL Adobe Brand Visibility] marca la oportunidad como **[!UICONTROL Stale]**. Cuando el análisis se vuelva a ejecutar, puede volver a basar la oportunidad o aceptar una nueva sugerencia. |

<!-- TBD (SME): The previous draft said the deployed value stays in effect "according to the integration rules." Confirm the rule (for example, whether ingestion of the original value is ignored only when it exactly matches the pre-deployment value). -->

## Prácticas recomendadas {#best-practices}

- Documente qué sistema posee nombres de productos y descripciones para evitar conflictos con los trabajos de PIM o de fuentes.
- Coordine implementaciones masivas con los equipos de SEO y de marca.
- Volver a sincronizar o analizar después de las importaciones del catálogo principal para que las oportunidades reflejen el catálogo actual.

## Probar en la demostración {#demo}

Consulte la oportunidad de ampliar el catálogo de productos en el [entorno de demostración de Frescopa](https://play.llmo.now/org/demo-org/opportunities/commerce-product-catalog-enrichment/e5f2a854-7477-421c-820f-74d5dd595647?siteId=9ae8877a-bbf3-407d-9adb-d6a72ce3c5e3).

<!-- TBD: Confirm that the play.llmo.now demo link is intended for public documentation. -->

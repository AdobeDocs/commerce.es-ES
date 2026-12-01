---
title: Integrar catálogos de Commerce con [!DNL Adobe Brand Visibility]
description: Aprenda cómo conectar un catálogo de Adobe Commerce, Adobe Commerce Optimizer o de comercio de terceros a [!DNL Adobe Brand Visibility] ayuda a los asistentes de IA a encontrar, comprender y recomendar sus productos.
role: Admin, User, Leader, Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '536'
ht-degree: 1%
---
# Integrar catálogos de comercio con [!DNL Adobe Brand Visibility]

[!DNL Adobe Brand Visibility] es una solución empresarial que ayuda a las marcas a supervisar, analizar y optimizar el aspecto de su contenido en las respuestas de modelos de lenguaje grande (LLM) y asistentes de IA. A medida que los compradores utilizan cada vez más las herramientas de IA para buscar y descubrir productos, [!DNL Adobe Brand Visibility] ayuda a garantizar que su marca y catálogo se citen con precisión y aparezcan en contexto.

Al conectar un catálogo comercial, [!DNL Adobe Brand Visibility] puede pasar de perspectivas de contenido generales a recomendaciones de **según el catálogo**. Puede:

- **Identifique** lagunas e incoherencias en los datos del catálogo, como títulos, descripciones y atributos estructurados, que afectan a la manera en que los LLM interpretan sus productos.
- **Revisar** sugirió mejoras con contexto de soporte, incluyendo justificaciones y comparaciones de antes y después.
- **Implementa** optimizaciones aprobadas en tu catálogo y tienda, y reviértelas cuando sea necesario.

Su catálogo sigue siendo la fuente de la verdad. Revise y apruebe cada sugerencia antes de que se ponga en marcha.

>[!NOTE]
>
>Esta guía describe la parte de Commerce de la integración. Para obtener información general acerca de [!DNL Adobe Brand Visibility], consulte la [[!DNL Adobe Brand Visibility] documentación](https://experienceleague.adobe.com/es/docs/brand-visibility/using/home).

## Para quién es esta guía {#who-this-is-for}

- **Comerciantes y especialistas en marketing digital** que desean que los datos de los productos sean precisos y coherentes en las respuestas generadas por IA y necesitan una forma controlada de mejorar la copia del catálogo a escala.
- **Administradores de Commerce** propietarios de la integridad del catálogo, los procesos de administración y las integraciones (API, CSV, PIM) que alimentan los atributos del producto.
- **Desarrolladores** que crean las integraciones de ingesta y sincronización retroactiva necesarias para una plataforma de comercio de terceros.

## Tipos de enriquecimiento {#enrichment-types}

La integración ofrece dos tipos de optimización. Para obtener más información, consulte [Resumen del enriquecimiento](enrich-products/overview.md).

| | Enriquecimiento del catálogo de productos | Enriquecimiento de la página de detalles del producto (PDP) |
| --- | --- | --- |
| Qué cambios | Nombres y descripciones de productos | Una versión de la página de producto orientada a IA con datos de producto estructurados |
| Quién lo ve | Todos, en cada canal que use su catálogo | Solo agentes de IA. Los compradores no ven cambios en sus páginas. |
| Cómo se entrega | Escrito en su catálogo (consulte la tabla siguiente) | [Optimizar en Edge](https://experienceleague.adobe.com/es/docs/brand-visibility/using/resources/optimize-at-edge/overview), en el perímetro de la red de entrega de contenido (CDN) |

## Fuentes de catálogo compatibles {#supported-sources}

El modo en que el enriquecimiento de **catalog** aprobado llegue a su catálogo depende de dónde se administre. El enriquecimiento de PDP funciona de la misma manera para cada fuente.

| Origen del catálogo | Adónde va el enriquecimiento de catálogo aprobado | Guía de conexión |
| --- | --- | --- |
| [!DNL Adobe Commerce] en infraestructura en la nube o local, o [!DNL Adobe Commerce as a Cloud Service] | Se aplica a los campos de producto del catálogo [!DNL Adobe Commerce]. Los usuarios administradores pueden anular los valores enriquecidos. | [Conectar un [!DNL Adobe Commerce] catálogo](connect-to-abv/cloud-on-prem.md) |
| [!DNL Adobe Commerce Optimizer] (incluido sin encabezado) | Se almacena en [!DNL Adobe Commerce Optimizer] como una capa de catálogo denominada [!DNL Adobe Brand Visibility]. El catálogo base no se ha modificado. | [Conectar un [!DNL Adobe Commerce Optimizer] catálogo](connect-to-abv/optimizer.md) |
| Plataforma de comercio de terceros, como [!DNL Salesforce B2C Commerce] o [!DNL SAP Commerce] | Se almacena en [!DNL Adobe Commerce Optimizer] como una capa. La integración de sincronización de retorno recupera los valores y los escribe en la plataforma. | [Funcionamiento de la integración de terceros](connect-to-abv/third-party/overview.md) |

## Flujo de datos {#data-flow}

![Resumen de la integración](./assets/abv-integration-overview.png)

| Dirección | Qué se mueve |
| --- | --- |
| **Catálogo externo a[!DNL Adobe Brand Visibility]** | El catálogo conectado proporciona datos de productos y direcciones URL que [!DNL Adobe Brand Visibility] usa para generar oportunidades y sugerencias. |
| **[!DNL Adobe Brand Visibility]al catálogo y tienda** | El enriquecimiento del catálogo aprobado se escribe tal como se describe en [Fuentes de catálogo compatibles](#supported-sources). El enriquecimiento de PDP aprobado se entrega a los agentes de IA en la tienda a través de Optimizar en Edge. |

## Introducción {#get-started}

1. Revise los [requisitos previos](prerequisites.md).
1. [Elija una ruta de conexión](connect-to-abv/overview.md) y conecte su catálogo.
1. [Revisar e implementar oportunidades de enriquecimiento](enrich-products/overview.md).

## Temas relacionados {#related-topics}

- [Límites y límites](boundaries-limits.md)
- [Notas de la versión](release-notes.md)

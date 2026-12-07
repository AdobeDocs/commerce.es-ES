---
title: Funcionamiento de la integración de Commerce de terceros
description: Descubra cómo un catálogo de comercio de terceros se conecta a [!DNL Adobe Brand Visibility] a través de [!DNL Adobe Commerce Optimizer], desde la ingesta hasta la sincronización.
role: Admin, User, Developer
recommendations: noCatalog
source-git-commit: 0eda6a850438207767f280787a4295806f946405
workflow-type: tm+mt
source-wordcount: '969'
ht-degree: 1%
---
# Funcionamiento de la integración comercial de terceros

Los comerciantes de plataformas como [!DNL Salesforce B2C Commerce], [!DNL SAP Commerce] o una plataforma local pueden usar [!DNL Adobe Brand Visibility] sin tener que volver a crear la plataforma. Mantiene su plataforma de comercio, tienda y sistema de catálogos, y envía su catálogo de productos a [!DNL Adobe Commerce Optimizer]. [!DNL Adobe Brand Visibility] usa ese catálogo para generar [PDP y enriquecimiento de catálogo](../../enrich-products/overview.md) para que usted lo revise y apruebe.

>[!NOTE]
>
>Esta capacidad está disponible con [!DNL Adobe Commerce Optimizer] y sin encabezado [!DNL Adobe Commerce Optimizer]. Esta guía usa [!DNL Adobe Commerce Optimizer] para hacer referencia a ambos.

## Flujo de datos {#data-flow}

La siguiente imagen muestra cómo se envía un catálogo de comercio de terceros a [!DNL Adobe Brand Visibility] mediante [!DNL Adobe Commerce Optimizer].

![Información general sobre la integración de terceros](../../assets/abv-integration-overview.png)

| Dirección | Qué se mueve |
| --- | --- |
| **Catálogo externo a[!DNL Adobe Brand Visibility]** | El catálogo conectado proporciona datos de productos y direcciones URL que [!DNL Adobe Brand Visibility] usa para generar oportunidades y sugerencias. |
| **[!DNL Adobe Brand Visibility]al catálogo y tienda** | El enriquecimiento del catálogo aprobado se escribe tal como se describe en [Fuentes de catálogo compatibles](../../overview.md#supported-catalog-sources). El enriquecimiento de PDP aprobado se entrega a los agentes de IA en la tienda a través de Optimizar en Edge. |

En el siguiente vídeo se muestra la integración entre Adobe Brand Visibility y Adobe Commerce Optimizer mediante una tienda de Salesforce Commerce Cloud.

>[!VIDEO](https://video.tv.adobe.com/v/3509186?captions=spa)

## Ventajas {#benefits}

- **Sin replataformas.** [!DNL Adobe Commerce Optimizer] funciona junto con la plataforma, tienda y sistema de catálogo existentes.
- **Una fuente para ambas optimizaciones.** Una sola fuente de catálogo de [!DNL Adobe Commerce Optimizer] alimenta el enriquecimiento de PDP y el enriquecimiento de catálogo.
- **Enriquecer una vez, usar en todas partes.** Después de volver a sincronizar el enriquecimiento del catálogo, llega a la tienda, los mercados, los canales de publicidad y otros canales que utilizan el catálogo.
- **No hay cambios de tienda para el enriquecimiento de PDP.** Solo se sirve a los agentes de IA en el perímetro de la CDN, por lo que no cambia el código de la tienda ni las plantillas.
- **Permaneces en control.** Revise y apruebe cada sugerencia antes de que se ponga en marcha y deshágase de ella en cualquier momento. Adobe nunca escribe directamente en su plataforma comercial.

## Arquitectura {#architecture}

![Arquitectura de comercio de terceros](../../assets/third-party-commerce-architecture.png){width="100%" zoomable="yes"}

1. **Envíe su catálogo a [!DNL Adobe Commerce Optimizer].** Una integración que se ejecuta en [!DNL Adobe App Builder] lee datos de productos de su plataforma y los envía a [!DNL Adobe Commerce Optimizer].
1. **Revisar sugerencias en [!DNL Adobe Brand Visibility].** [!DNL Adobe Brand Visibility] analiza las páginas de catálogo y de producto y genera sugerencias de PDP y de enriquecimiento de catálogo. Los revisa, edita y aprueba.
1. **Implementar optimizaciones aprobadas.**
   - **Enriquecimiento de PDP (3a):** [!DNL Adobe Brand Visibility] implementa optimizaciones de PDP aprobadas en su perímetro de CDN mediante Optimización en Edge. Los agentes de IA reciben la página enriquecida. Los compradores reciben su página original.
   - **Enriquecimiento del catálogo (3b):** [!DNL Adobe Brand Visibility] escribe optimizaciones de catálogo aprobadas en [!DNL Adobe Commerce Optimizer] como capa. No se ha modificado el catálogo base de [!DNL Adobe Commerce Optimizer].
1. **Recuperar el catálogo optimizado.** [!DNL Adobe Commerce Optimizer] emite un evento cuando se optimiza un producto. Una segunda integración de App Builder escucha el evento, lee el producto optimizado y lo escribe en la fuente fiable del catálogo.

### Qué cambios y dónde {#what-changes}

| | Enriquecimiento de PDP | Enriquecimiento del catálogo |
| --- | --- | --- |
| Qué cambios | Una versión de la página de producto orientada a IA con datos de producto estructurados | Nombre y descripción del producto |
| Dónde vive el cambio | En el perímetro de la CDN | En [!DNL Adobe Commerce Optimizer] como la capa [!DNL Adobe Brand Visibility], luego en el catálogo después de sincronizarlo de nuevo |
| Quién lo ve | Solo agentes de IA | Todos, en cada canal que use su catálogo |
| Cambios en el backend del catálogo o del comercio | Ninguno | Solo lo que escribe la integración de sincronización y devolución |
| Trabajo de desarrollador | Ingesta en catálogo | Ingesta en el catálogo y una integración sync-back |
| Reversión | Volver atrás en [!DNL Adobe Brand Visibility]. El perímetro de deja de servir a la optimización. | Volver atrás en [!DNL Adobe Brand Visibility]. [!DNL Adobe Commerce Optimizer] quita la capa y la integración de sincronización con versiones anteriores restaura los valores originales. |

## Conceptos clave {#key-concepts}

| Término | Definición |
| --- | --- |
| Fuente de verdad del catálogo | El sistema en el que se administran los datos del producto hoy en día, como su plataforma de comercio o el sistema de administración de la información del producto (PIM). |
| Catálogo base | Los datos del producto sin modificar que envía a [!DNL Adobe Commerce Optimizer]. |
| Origen del catálogo | Un conjunto de datos de productos específico de la configuración regional en [!DNL Adobe Commerce Optimizer], como `en-US`. Envía cada producto una vez por origen de catálogo. |
| Capa de catálogo | Un conjunto de invalidaciones almacenadas sobre el catálogo base sin cambiarlo. [!DNL Adobe Brand Visibility] escribe el enriquecimiento del catálogo en una capa denominada [!DNL Adobe Brand Visibility]. |
| Vista de catálogo | Vista configurada del catálogo [!DNL Adobe Commerce Optimizer] que define el origen y las capas del catálogo que se devuelven. Al leer un producto a través de una vista de catálogo, se devuelve el catálogo base con las capas combinadas. |

## Tecnologías Adobe {#adobe-technologies}

| Tecnología | Función en esta solución |
| --- | --- |
| [!DNL Adobe Brand Visibility] | Proporciona perspectivas de visibilidad de IA. Genera, implementa y revierte las optimizaciones de catálogo y PDP. |
| [!DNL Adobe Commerce Optimizer] | Servicio de comercialización y catálogo de software como servicio (SaaS). Almacena el catálogo base y la capa [!DNL Adobe Brand Visibility], y proporciona la página [!UICONTROL Data Sync], las vistas de catálogo y los eventos de catálogo. |
| [!DNL Commerce Cloud Manager] | Proporciona su id. de inquilino [!DNL Adobe Commerce Optimizer], región y tipo de entorno. |
| [!DNL Adobe Commerce Optimizer] API y SDK de ingesta de datos | API de REST y SDK de TypeScript/JavaScript y Java para enviar productos, metadatos de atributos, categorías, libros de precios y precios. |
| API de GraphQL de comercialización [!DNL Adobe Commerce Optimizer] | Lee el producto optimizado a través de una vista de catálogo. |
| [!DNL Adobe Developer Console] | Crea el proyecto, las credenciales, los servicios de API y los registros de eventos para sus integraciones. |
| [!DNL Adobe App Builder] y [!DNL Adobe I/O Runtime] | Aloje las integraciones de ingesta y sincronización de retorno como acciones en tiempo de ejecución, con programación y almacenamiento del estado de la aplicación. |
| [!DNL Adobe I/O Events] | Envía [!DNL Adobe Commerce Optimizer] eventos de catálogo a su acción de tiempo de ejecución sync-back. |

## Requisitos previos {#prerequisites}

Además de los [requisitos previos generales](../../prerequisites.md), necesita:

| Lo que necesita | Por qué | ¿Dónde se consigue? |
| --- | --- | --- |
| inquilino [!DNL Adobe Commerce Optimizer] (comience con una zona protegida) | Almacena el catálogo y el catálogo optimizado. | [!DNL Commerce Cloud Manager]. Tenga en cuenta el ID de inquilino, la región (como `na1`) y el tipo de entorno. |
| [!DNL Adobe Developer Console] proyecto en la misma organización de Adobe, creado a partir de la plantilla [!DNL Adobe App Builder] | Aloja las aplicaciones de ingesta y sincronización posterior. | [!DNL Adobe Developer Console] |
| Servicios de API: [!DNL Adobe Commerce Optimizer Ingestion], [!DNL I/O Events] y [!DNL I/O Management API] | Permita que sus aplicaciones envíen datos a [!DNL Adobe Commerce Optimizer] y se suscriban a sus eventos. | [!DNL Adobe Developer Console] > [!UICONTROL Add service] |

## Ciclo de implementación {#implementation-lifecycle}

![Ciclo de vida de implementación](../../assets/third-party-commerce-lifecycle.png){width="100%" zoomable="yes"}

| Etapa | Lo que ha configurado | Propietario | Listo cuando |
| --- | --- | --- | --- |
| Antes de comenzar: [Prepare los datos del catálogo](prepare-catalog-data.md) | Asignación de campo entre su plataforma y [!DNL Adobe Commerce Optimizer] | Desarrollador y comerciante | La asignación abarca los datos principales, de intención y de relación. |
| [Paso 1: ingerir el catálogo](ingest-catalog.md) | Una aplicación de ingesta y una vista de catálogo | Desarrollador | Los productos aparecen en la página [!UICONTROL Data Sync] y se pueden leer en la vista de catálogo. |
| [Paso 2: Sincronizar datos enriquecidos](sync-back.md) | Una aplicación de sincronización que escribe nombres y descripciones enriquecidos en la plataforma | Desarrollador | La aplicación se implementó y se suscribió a [!DNL Adobe Commerce Optimizer] eventos de catálogo. |
| [Paso 3: Conectar [!DNL Adobe Commerce Optimizer]](../optimizer.md) | La conexión entre [!DNL Adobe Brand Visibility] y su inquilino | [!DNL Adobe Brand Visibility] administrador | [!DNL Adobe Brand Visibility] muestra la conexión como activa. |

Después de completar estos pasos, [!DNL Adobe Brand Visibility] lee el catálogo de [!DNL Adobe Commerce Optimizer] y el enriquecimiento del catálogo aprobado regresa automáticamente a la fuente fiable del catálogo.

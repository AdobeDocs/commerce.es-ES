---
title: Preparar los datos del catálogo
description: Planifique cómo asignar datos de productos de terceros al catálogo [!DNL Adobe Commerce Optimizer] para que [!DNL Adobe Brand Visibility] pueda generar un enriquecimiento de alta calidad.
role: Developer, User
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '322'
ht-degree: 3%
---
# Preparación de los datos del catálogo

[!DNL Adobe Brand Visibility] solo puede usar los datos que usted envía. Un catálogo completo de [!DNL Adobe Commerce Optimizer] produce un mejor enriquecimiento y ayuda a los agentes de inteligencia artificial a hacer coincidir los productos con las solicitudes de los compradores. Envíe tantos datos de productos como tenga, no solo los campos obligatorios.

## Asignar tres tipos de información de producto {#map-information}

Los agentes de IA buscan tres tipos de información del producto. Planifique la asignación para cubrir cada uno:

| Tipo | Qué cubre | Ejemplos | [!DNL Adobe Commerce Optimizer] campos |
| --- | --- | --- | --- |
| Núcleo | Hechos básicos | Nombre, precio, disponibilidad, descripción, marca, categoría | `name`, `description`, `shortDescription`, `prices`, `routes`, `attributes` |
| Significado e intención | Cómo es el producto y para quién es | Audiencia, material, color, ajuste, cuidado, compatibilidad, casos de uso | `attributes` (uno por característica), `description` |
| Relaciones | Relación entre los productos | Variantes, productos similares, accesorios, paquetes | `configurations`, `links`, `bundles` |

Comience con una configuración regional y un conjunto limitado de productos en una zona protegida [!DNL Adobe Commerce Optimizer] y, a continuación, expanda.

<!-- TBD: The previous draft referenced a mapping worksheet in "Appendix A," which does not exist. Add the worksheet or a link to it. -->

## Organización de los datos del catálogo de [!DNL Adobe Commerce Optimizer] {#how-aco-organizes-data}

- Todos los datos de productos y precios se almacenan en un catálogo base.
- Cada producto se envía una vez por origen de catálogo, identificado por `source.locale`, como `en-US`. Si vende en varios idiomas, envíe una versión de cada producto por configuración regional.
- Antes de enviar productos, defina los atributos de cada configuración regional, incluido el código, la etiqueta, el tipo de datos y el comportamiento de búsqueda y listado.
- Las categorías, los libros de precios y los precios se envían por separado de los productos.
- Las vistas y directivas de catálogo, creadas en la interfaz de usuario [!DNL Adobe Commerce Optimizer], controlan qué origen de catálogo, capas y subconjuntos de datos se devuelven cuando se lee el catálogo.
- La ingesta es asincrónica. La API acepta su solicitud (`{"status": "ACCEPTED", "acceptedCount": n}`) y la procesa en segundo plano. Utilice la página [!UICONTROL Data Sync] para confirmar la llegada de los datos.

>[!IMPORTANT]
>
>Envíe entidades en este orden: metadatos de atributos, categorías, productos, libros de precios y precios. Los productos hacen referencia a atributos y categorías. Precios libros de precios de referencia.

Para obtener más información, consulte la [[!DNL Adobe Commerce Optimizer] documentación de la API de ingesta de datos](https://developer.adobe.com/commerce/services/optimizer/data-ingestion/using-the-api).

## Siguiente paso {#next-step}

[Paso 1: Ingesta del catálogo](ingest-catalog.md)

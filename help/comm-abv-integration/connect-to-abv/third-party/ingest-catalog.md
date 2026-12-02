---
title: 'Paso 1: Ingesta del catálogo'
description: Cree o implemente una aplicación de ingesta que envíe un catálogo de comercio de terceros a [!DNL Adobe Commerce Optimizer] y, a continuación, cree una vista de catálogo.
role: Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '441'
ht-degree: 0%
---
# Paso 1: Ingesta del catálogo

Genere o implemente una aplicación de ingesta en [!DNL Adobe App Builder] que lea datos de productos de su plataforma y los envíe a [!DNL Adobe Commerce Optimizer]. A continuación, cree una vista de catálogo que [!DNL Adobe Brand Visibility] y su aplicación de sincronización de retorno utilicen para leer el catálogo.

Antes de comenzar, [prepare los datos del catálogo](prepare-catalog-data.md).

![Patrón de aplicación de ingesta de catálogo](../../assets/third-party-commerce-ingestion-app.png){width="100%" zoomable="yes"}

## Elija su enfoque {#choose-approach}

| Su plataforma | Aproximación |
| --- | --- |
| [!DNL Salesforce B2C Commerce] | Use el Starter Kit [!DNL Adobe Commerce Optimizer] de SFCC ([Github](https://github.com/adobe-commerce/aco-sfcc-starter-kit)) y el cartucho de SFCC [!DNL Adobe Commerce Optimizer] ([Github](https://github.com/adobe-commerce/aco-sfcc-cartridges)), ambos disponibles en GitHub. |
| [!DNL SAP Commerce] | Un conector precompilado está planificado para principios de diciembre de 2026. |
| Cualquier otra plataforma | Genere su propia aplicación de ingesta en App Builder con el SDK [!DNL Adobe Commerce Optimizer]. Utilice el Starter Kit de la SFCC como referencia. |

<!-- TBD: Add GitHub links for the SFCC Starter Kit and cartridge, and the SAP Commerce connector link when available. -->

## Creación de una aplicación de ingesta {#build-ingestion-app}

1. **Configurar SDK.** Use TypeScript SDK (`@adobe-commerce/aco-ts-sdk`) o Java SDK. Configure el cliente con su credencial, ID de inquilino, región y entorno. SDK proporciona métodos de creación, actualización y eliminación de productos, metadatos de productos, categorías, libros de precios y precios.
1. **Asigne sus datos.** Asigne datos de plataforma al esquema [!DNL Adobe Commerce Optimizer], incluidos campos, atributos personalizados, funciones de imagen, variantes y `variantReferenceId`, rutas de categoría y configuraciones regionales. Mantenga la asignación en un lugar del código para que sea fácil de actualizar.
1. **Envíe entidades en orden:** atributo metadatos, categorías, productos, libros de precios y precios.
1. **Implementar modos de sincronización.** La mayoría de las aplicaciones de ingesta ofrecen tres:

   | Modo | Úselo para lo siguiente |
   | --- | --- |
   | Sincronización completa | Cargue todo el catálogo la primera vez o vuelva a crearlo. |
   | Sincronización Delta | Enviar solo lo que ha cambiado desde la última ejecución. Prográmalo con un déclencheur de alarma de App Builder, adaptado a la frecuencia con la que cambia tu catálogo. La referencia de Salesforce se ejecuta cada hora 15 minutos después de la hora. |
   | Sincronización a petición | Envíe una lista específica de SKU para pruebas y correcciones. |

1. **Detectar cambios para la sincronización delta.** Utilice marcas de hora modificadas por última vez, un trabajo de seguimiento de cambios, un archivo de exportación o enlaces web. La referencia de Salesforce utiliza un cartucho que rastrea los objetos cambiados y los expone a través de una API personalizada.

## Verificar ingesta {#verify-ingestion}

1. En [!DNL Adobe Commerce Optimizer], vaya a **[!UICONTROL Store setup]** > **[!UICONTROL Data Sync]**.
1. Seleccione el origen del catálogo (configuración regional) que ha enviado.
1. Compruebe el número total de productos y los productos recibidos recientemente.
1. Busque un SKU y abra sus datos JSON para confirmar que los campos y atributos llegaron según lo esperado.

## Creación de una vista de catálogo {#create-catalog-view}

En la interfaz de usuario [!DNL Adobe Commerce Optimizer], cree una vista de catálogo para el origen de catálogo que ha enviado. Incluya la capa [!DNL Adobe Brand Visibility] para que al leer un producto a través de la vista se devuelvan el nombre y la descripción enriquecidos.

Tenga en cuenta el ID de vista de catálogo. Lo necesita en los pasos 2 y 3.

## Siguiente paso {#next-step}

[Paso 2: Sincronizar datos enriquecidos](sync-back.md)

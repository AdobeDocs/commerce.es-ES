---
title: 'Paso 2: Sincronizar datos enriquecidos de nuevo'
description: Compile una aplicación sync-back que escuche eventos de catálogo [!DNL Adobe Commerce Optimizer] y escriba nombres y descripciones de productos enriquecidos en la plataforma de terceros.
role: Developer
recommendations: noCatalog
source-git-commit: 512a368e915faf181ec6d40fecc43a8564d6cde3
workflow-type: tm+mt
source-wordcount: '381'
ht-degree: 0%
---
# Paso 2: Sincronizar datos enriquecidos

Cuando aprueba el enriquecimiento de catálogo en [!DNL Adobe Brand Visibility], se escribe en [!DNL Adobe Commerce Optimizer] en una capa denominada [!DNL Adobe Brand Visibility]. El catálogo base no ha cambiado. Una aplicación sync-back, una acción [!DNL Adobe I/O Runtime] en [!DNL Adobe App Builder], escucha eventos de catálogo, lee el producto enriquecido y escribe los campos modificados en la plataforma.

![Patrón de aplicación de sincronización y devolución de catálogo](../../assets/third-party-commerce-sync-back-app.png){width="100%" zoomable="yes"}

## Decida adónde van los datos enriquecidos {#decide-destination}

Responda a estas preguntas antes de crear:

| Pregunta | Por qué importa |
| --- | --- |
| ¿Qué campo recibe la descripción enriquecida? | Muchas plataformas tienen descripciones cortas, largas y meta. Elija el campo que la tienda mostrará en la página del producto. |
| ¿Cómo se almacenan las configuraciones regionales y si una actualización las reemplaza o combina? | Determina si debe devolver todas las configuraciones regionales en cada escritura. |

## Generar la aplicación sync-back {#build-sync-back-app}

1. **Suscribirse a eventos de catálogo.** En el proyecto [!DNL Adobe Developer Console], en el mismo espacio de trabajo que la acción en tiempo de ejecución, agregue un registro de evento:

   - Proveedor de eventos: `Commerce SaaS Catalog Events`
   - Evento: `Product Events ACO/CCDM` (`com.adobe.commerce.storefront.events.product.ccdm`)
   - Método de envío: acción en tiempo de ejecución que apunta a la acción de sincronización y devolución

   El evento es solo una notificación. Identifica el SKU, el origen del catálogo y el tipo de cambio, pero no contiene contenido del producto.

1. **Filtrar eventos.** La fuente cubre cada cambio de producto en su inquilino, no solo el enriquecimiento. Procese un evento solamente cuando `instanceId` coincida con su ID de inquilino y la capa sea [!DNL Adobe Brand Visibility]. Ignora a todos los demás.

1. **Lea el producto enriquecido.** Consulte la API de GraphQL de comercialización [!DNL Adobe Commerce Optimizer] a través de la vista de catálogo. El encabezado `AC-View-ID` selecciona la vista, que determina la configuración regional y las capas devueltas:

   ```http
   POST https://<region>[-sandbox].api.commerce.adobe.com/<tenantId>/graphql
   Content-Type: application/json
   AC-View-ID: <catalog-view-id>
   
   {"query": "query { products(skus: [\"<sku>\"]) { sku name description } }"}
   ```

1. **Asignar, comparar y escribir.**

   - Asigne los campos y la configuración regional [!DNL Adobe Commerce Optimizer] a la configuración regional de la plataforma y a los campos que haya elegido.
   - Lea los valores actuales de su plataforma. Escriba solo campos que difieran. Si nada difiere, no haga nada.
   - Escriba solo la configuración regional afectada. Si la API de plataforma reemplaza un campo localizado completo al actualizar, envíe todos los demás valores de configuración regional sin cambios para que no se eliminen.
   - Omita o dé formato al texto como espera su plataforma, como HTML en los campos de descripción.

## Controlar reversión {#handle-rollback}

Cuando revierte el enriquecimiento en [!DNL Adobe Brand Visibility], [!DNL Adobe Commerce Optimizer] quita la capa y envía un evento de eliminación. Trátelo como una actualización: vuelva a leer el producto a través de la vista de catálogo, que ahora devuelve los valores base originales y escriba esos valores de nuevo.

## Siguiente paso {#next-step}

[Paso 3: Conectar [!DNL Adobe Commerce Optimizer] a [!DNL Adobe Brand Visibility]](../optimizer.md)

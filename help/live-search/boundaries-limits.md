---
title: Límites y límites
description: Obtenga información acerca de los límites y limitaciones de [!DNL Live Search] para asegurarse de que cumple con las necesidades de su empresa.
role: Admin, Developer
exl-id: 28b8d98f-0784-4c4d-b382-81c01838e0de
TQID: https://experienceleague.adobe.com/QIKvaTUGLWd6yw6cEAyDkP9tCgEcJHLdiwpZDtx1-p4
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: a004cc84-67b9-4a33-a3a7-8ec7273ef4dc
    internal-label: Metadata
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 972fd39b5fea0a15f33cb9035cc796ff061bf511
workflow-type: tm+mt
source-wordcount: '1471'
ht-degree: 0%
---
# Límites y límites

Cuando se trata de buscar sitios, Adobe Commerce le da opciones. Para asegurarse de que [!DNL Live Search] y [!DNL Catalog Service] satisfacen las necesidades de su empresa, revise los límites y límites siguientes. Si necesita funcionalidades de búsqueda avanzadas como búsqueda de contenido, traer su propio algoritmo (BYOA) o comercialización basada en atributos, considere una solución de búsqueda de terceros.

## General

- El adaptador de búsqueda ha sido [obsoleto](release-notes.md#live-search-400) desde [!DNL Live Search] 4.0.0. El widget de página de lista de productos (PLP) es la solución compatible para todas las implementaciones de [!DNL Live Search] en adelante. El adaptador de búsqueda solo recibirá actualizaciones relacionadas con la seguridad. Consulte la [guía de migración](migrate-to-plp.md) para obtener información sobre cómo migrar al widget PLP.
- El módulo [Búsqueda avanzada](https://experienceleague.adobe.com/en/docs/commerce-admin/catalog/catalog/search/search) se deshabilita al instalar [!DNL Live Search] y se quita el vínculo Búsqueda avanzada del pie de página de la tienda.
- El campo [!DNL Live Search] y el widget de página de lista de productos no admiten [precios de nivel](https://experienceleague.adobe.com/en/docs/commerce-admin/catalog/products/pricing/product-price-tier).
- Los precios de los productos incluyen el impuesto sobre el valor agregado (IVA), pero [!DNL Live Search] no puede mostrar el IVA como un valor separado.
- No se admite la búsqueda de contenido (páginas y bloques de CMS).
- El número máximo de resultados que se pueden paginar es 10 000. Para garantizar que los compradores no tengan que utilizar la paginación profunda cuando una categoría o resultado de búsqueda incluya un gran número de productos, proporcione formas significativas de filtrar los productos.
- Hay un límite estricto de 1 MB por atributo, incluida la descripción y los atributos personalizados.
- El adaptador de búsqueda no admite atributos de producto creados con un modelo de origen personalizado y utilizados como facetas. Para admitir esta funcionalidad, debe usar el [Widget de la página de lista de productos](plp-styling.md).
- No se admiten los tipos de producto personalizados.
- No se admiten los atributos personalizados creados mediante programación con `"is_user_defined": false`.
- Puede filtrar los resultados usando las condiciones &quot;comienza con&quot; o &quot;contiene&quot; con algunas limitaciones como se describe en [documentación para desarrolladores](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search#limitations).
- Solo puede realizar el seguimiento de las métricas de rendimiento durante el último año.
- Si una consulta de búsqueda contiene varias palabras, el espacio en blanco entre las palabras hace que se traten como términos de búsqueda independientes. Use [sinónimos](./synonyms.md) si quiere dar cuenta de consultas de búsqueda de varias palabras.
- [!DNL Live Search] no admite [redirecciones de términos de búsqueda](https://experienceleague.adobe.com/en/docs/commerce-admin/catalog/catalog/search/search-terms) de forma nativa. Implemente redirecciones mediante Fastly u otra configuración personalizada.

## Indexación

- [!DNL Live Search] [índices](indexing.md) hasta un total de 450 atributos de producto por vista de tienda. Estos atributos se distribuyen de la siguiente manera:
  - 50 atributos que se pueden ordenar
  - 200 atributos filtrables
  - 200 atributos en los que se puede buscar
- [!DNL Live Search] solo indexa productos de la base de datos de Adobe Commerce.
- Las páginas de CMS no están indexadas.
- Los atributos SKU, nombre y categoría se pueden buscar de forma predeterminada y no se pueden excluir de la búsqueda. Asegúrese de anular la asignación de los productos de las categorías si no están pensados para estar en esas categorías.

## Facetas

- De forma predeterminada, se pueden configurar hasta 100 atributos filtrables como facetas. Los comerciantes elegibles pueden solicitar un aumento de hasta un máximo de 500 facetas a través de [Soporte de Adobe](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide){target="_blank"}; la aprobación está sujeta a la elegibilidad y a la evaluación del rendimiento.
- Dentro de una faceta, se puede devolver un máximo de 100 contenedores. Si necesita devolver más de 100 contenedores, [cree un vale de soporte técnico](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide) para que Adobe pueda analizar el impacto en el rendimiento y determinar si es factible aumentar este límite para su entorno.
- Las facetas dinámicas pueden causar problemas de rendimiento en índices grandes e índices con una alta ordinalidad. Si ha creado facetas dinámicas y observa algún deterioro del rendimiento o si la página no se carga con errores de tiempo de espera, intente cambiar las facetas a ancladas para determinar si esto resuelve el problema de rendimiento.
- El estado de las existencias (`quantity_and_stock_status`) no se admite como faceta. El [!DNL Adobe Commerce] en la infraestructura en la nube y de forma local, puede establecer [!UICONTROL Display Out of Stock Products] = [!UICONTROL No] en el administrador para filtrar los productos sin existencias. Esta funcionalidad se admite de forma nativa en el módulo [PLP Widget](plp-styling.md). La configuración no está disponible en el administrador de [!DNL Adobe Commerce as a Cloud Service], por lo que debe usar un filtro de API `inStock` en su lugar. Para obtener más información, consulte [Administrar productos sin existencias](manage-out-of-stock-products.md).
- Los atributos de tipo de fecha no se admiten como faceta.
- Los cambios realizados en los metadatos del atributo después de añadir dicho atributo como faceta no se reflejarán en la faceta.
- Puede tener hasta 50 atributos que se pueden ordenar y 200 atributos que se pueden buscar.

## Consulta

- [!DNL Live Search] usa un único [extremo de GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/) para que las consultas admitan características como facetas dinámicas y búsqueda mientras escribe. Aunque es similar a la [API de GraphQL](https://developer.adobe.com/commerce/webapi/graphql/), existen algunas diferencias y algunos campos no son totalmente compatibles.
- El número máximo de resultados que se pueden devolver en una consulta de búsqueda es 10 000.
- El número máximo de resultados por página es 100.
- No es posible filtrar los resultados mediante un atributo de tipo de fecha.

>[!NOTE]
>
>Para ordenar por posición, es necesario que esté activo un filtro `categoryPath` o `categoryIds` válido. [Más información](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search#error-handling-for-categorypath-and-categoryids).

## Buscar en comercialización

- El número máximo de [reglas](rules.md) de comercialización de búsqueda por vista de tienda es 50.
- El número máximo de condiciones por regla es 10.
- El número máximo de eventos por regla es 25.
- Las reglas y los productos clasificados manualmente se aplican a los resultados de búsqueda cuando se selecciona el orden predeterminado, &quot;Ordenar por: Más relevante&quot;. Si un comprador cambia el criterio de ordenación, las reglas y las clasificaciones manuales ya no están en vigor.
- Para evitar resultados impredecibles en respuestas paginadas, el número de productos anclados no debe superar el tamaño de página solicitado.

## Sinónimos

- [!DNL Live Search] puede administrar hasta 200 [sinónimos](synonyms.md) por vista de tienda.

## Comercialización por categorías

- Puede crear una regla por categoría para cada vista de tienda.
- El número máximo de condiciones por regla es 10.
- El número máximo de eventos por regla es 25.
- Las reglas se aplican cuando se abre una categoría específica en la tienda y existe una regla para esa categoría. Para las reglas de comercialización de categorías, el orden predeterminado es &quot;Ordenar por: Posición&quot;. Si un comprador cambia el orden, todos los productos ocultos, anclados y enterrados ya no se ordenarán.

## Permisos B2B y de categoría

- Los productos no se muestran si no se añaden a un catálogo compartido predeterminado.
- Para restringir grupos de clientes que usen [permisos de categoría](https://experienceleague.adobe.com/en/docs/commerce-admin/catalog/categories/category-permissions):
  - Los productos deben asignarse a la categoría raíz. (**Nota:** Puede eliminar esta limitación actualizando la extensión de exportación de datos SaaS a la versión 103.4.0+. Ver [Administrar la extensión de exportación de datos](../data-export/manage-extension.md).
  - El grupo de clientes &quot;Sin sesión iniciada&quot; debe tener permisos de navegación &quot;Permitir&quot;.
  - Para restringir productos al grupo de clientes &quot;No se inició sesión&quot;, vaya a cada categoría y establezca permisos para cada [grupo de clientes](https://experienceleague.adobe.com/en/docs/commerce-admin/b2b/shared-catalogs/catalog-shared-manage).
- En este momento no se admite la compatibilidad predeterminada con B2B con el widget PLP en PWA Studio. Sin embargo, puede [usar la API](install.md#pwa-support) para implementar esta funcionalidad.
- Las facetas de categoría de [!DNL Live Search] pueden mostrar categorías que no se pueden mostrar a un [grupo de clientes](https://experienceleague.adobe.com/en/docs/commerce-admin/b2b/shared-catalogs/catalog-shared-manage) específico.
- [!DNL Live Search] admite hasta 1000 grupos de clientes.

## [!DNL Storefront popover]

- [[!DNL popover]](storefront-popover.md) solo está disponible para tiendas que usen el tema *Luma* o un tema personalizado basado en *Luma*. A las rutas de exploración de la página de resultados de búsqueda les falta el estilo *Luma*.
- [!DNL popover] no admite el tema *En blanco*.
- [!DNL popover] no es compatible con el formulario de pedido rápido.
- No se admiten listas de deseos ni comparaciones de productos.
- El símbolo de moneda para el sol peruano (PEN) no es compatible.

## Resolución de problemas

Para obtener ayuda con la solución de problemas comunes de [!DNL Live Search], vea los siguientes artículos de la base de conocimiento:

- [[!DNL Live Search] catálogo no sincronizado](https://experienceleague.adobe.com/en/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-catalog-data-sync): proporciona soluciones para los casos en los que los datos del catálogo de productos no se sincronizan correctamente entre la tienda Adobe Commerce y el servicio Live Search. Este artículo explica cómo comprobar el estado de sincronización, identificar errores de sincronización y resolver problemas de sincronización de datos.
- [[!DNL Live Search] La clasificación del tablero y los resultados de búsqueda es incorrecta](https://experienceleague.adobe.com/en/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-dashboard-ranking-incorrect): soluciona problemas en los que los resultados de búsqueda o las métricas de rendimiento mostrados en el tablero de Live Search no se muestran según lo esperado. Este artículo explica cómo solucionar discrepancias de clasificación e incoherencias en los datos del panel.
- [[!DNL Live Search] las facetas no están ordenadas alfabéticamente](https://experienceleague.adobe.com/en/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-facets-not-sorted). Resuelve el problema de que los valores de faceta aparezcan en un orden inesperado en lugar de hacerlo alfabéticamente. Este artículo proporciona los pasos para configurar y corregir el comportamiento de ordenación de facetas en la tienda.

Si necesita ayuda adicional, comuníquese con [soporte técnico](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide).

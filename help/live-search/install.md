---
title: Instalar o actualizar [!DNL Live Search]
description: Conozca los requisitos del sistema y los pasos para instalar o actualizar [!DNL Live Search] desde Adobe Commerce.
autotag-review: '2026-06-17T15:08:59.000Z'
role: Admin, Developer
exl-id: 45b985f1-9afb-4a07-93e8-f2fe231c5400
badgePaas: label="Solo PaaS" type="Informative" url="https://experienceleague.adobe.com/es/docs/commerce/user-guides/product-solutions" tooltip="Se aplica solo a proyectos de Adobe Commerce en la nube (infraestructura PaaS administrada por Adobe) y a proyectos locales."
TQID: https://experienceleague.adobe.com/63Lia0NKyJV2ngoXLlcGkciK3xZWYsmtwzfkyOg5Bfw
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: f42e0a1a-0d79-488d-a83f-f2c30672b137
    internal-label: Reporting
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: c4147b6e-073b-4d3c-9ab1-d60f2f4434ef
    internal-label: Behavioral data
  - id: d3cdead0-685a-4489-9250-4bb709942f66
    internal-label: Data collection
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: ebde5b41-29c9-4f5e-9ef6-1197e85409e3
    internal-label: Data management
  - id: f4e6943a-c91a-4134-a2c7-f4f20cfff2f0
    internal-label: Privacy
last-update: 2026-09-16
source-git-commit: 70a28237d3c5b35e70f47002b7c1f3066f9c125d
workflow-type: tm+mt
source-wordcount: '2987'
ht-degree: 0%
---
# Instalar o actualizar [!DNL Live Search]

Adobe Commerce [!DNL Live Search] y [[!DNL Catalog Service]](../catalog-service/guide-overview.md) trabajan juntos para proporcionar una solución de búsqueda eficaz, relevante e intuitiva. Esta solución permite a sus clientes encontrar exactamente lo que necesitan, rápidamente. Específicamente, [!DNL Catalog Service] muestra los datos del catálogo para servicios SaaS, como [!DNL Live Search] para usar.

Este artículo proporciona instrucciones paso a paso para implementar [!DNL Live Search] con [!DNL Catalog Service]. Para actualizar una instalación existente, consulta [Actualizando Live Search](#updating-live-search).

## Público

Este artículo está dirigido al desarrollador o integrador de sistemas de su equipo, responsable de instalar y configurar la instancia de Adobe Commerce.

## Requisitos

- [Adobe Commerce](https://business.adobe.com/es/products/magento/magento-commerce.html) 2.4.4+. Para obtener más información, consulte [Requisitos del sistema](https://experienceleague.adobe.com/es/docs/commerce-operations/installation-guide/system-requirements){target="_blank"}.
- Ejecución de trabajos cron e indexadores

>[!IMPORTANT]
>
>Antes de implementar [!DNL Live Search], consulte la sección [Límites y límites](boundaries-limits.md) para asegurarse de que [!DNL Live Search] se adapta a sus necesidades comerciales.

## Actualizaciones importantes

- A partir de [!DNL Live Search] 3.0.2, la extensión [!DNL Catalog Service] está empaquetada con la instalación.

- A partir de [!DNL Live Search] 4.0.0, el adaptador de búsqueda ha quedado [obsoleto](release-notes.md#live-search-400).

## Plataformas compatibles

- Adobe Commerce en la nube (ECE) : 2.4.4+
- Adobe Commerce local (EE) : 2.4.4+

>[!IMPORTANT]
>
> **Preparación para HIPAA**
>
>Si utiliza Adobe Commerce con la extensión compatible con HIPAA y el complemento para atención médica, no procese ninguna información médica protegida (PHI) a través de Live Search. Live Search no es un servicio compatible con HIPAA.
>
>Para obtener más información, consulte [Preparación para HIPAA en Adobe Commerce](https://experienceleague.adobe.com/es/docs/commerce-admin/start/compliance/hipaa-ready-service/overview) y la guía [Operaciones](https://experienceleague.adobe.com/es/docs/commerce-admin/start/compliance/hipaa-ready-service/operations), que enumera Live Search entre los servicios de Commerce no preparados para HIPAA.

## Resumen de flujo de trabajo

La incorporación de [!DNL Live Search] requiere que:

1. [Instalar](#install) la extensión [!DNL Live Search]
1. [Configurar](#configure) las claves API
1. [Sincronizar](#sync) los datos del catálogo
1. [Verificar](#verify) que se exportaron los datos del catálogo
1. [Configurar](#configuredata) los datos
1. [Probar](#test) la conexión
1. [Validar](#capture) que los eventos están capturando datos
1. [Personalizar](#customize) tu tienda

## &#x200B;1. Instalar la extensión [!DNL Live Search] {#install}

[!DNL Live Search] está instalado como una extensión desde [Adobe Marketplace](https://commercemarketplace.adobe.com/magento-live-search.html) hasta [Composer](https://getcomposer.org/). Después de instalar y configurar [!DNL Live Search], Adobe [!DNL Commerce] comienza a compartir los datos de la búsqueda y del catálogo con los servicios SaaS. En este punto, los usuarios de *Admin* pueden configurar, personalizar y administrar las facetas de búsqueda, los sinónimos y las reglas de comercialización.

>[!BEGINTABS]

>[!TAB Nueva instancia de Commerce]

Siga estas instrucciones si va a instalar [!DNL Live Search] en una nueva instancia de Commerce.

1. Confirme que se están ejecutando [trabajos cron](https://experienceleague.adobe.com/es/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs) y [indexadores](https://experienceleague.adobe.com/es/docs/commerce-admin/systems/tools/index-management).

1. Use Compositor para añadir el módulo de Live Search al proyecto:

   ```bash
   composer require magento/live-search --no-update
   ```

1. Actualice las dependencias e instale la extensión:

   ```bash
   composer update magento/live-search --with-dependencies
   ```

1. Deshabilite [!DNL OpenSearch] y los módulos relacionados e instale [!DNL Live Search]. [!DNL OpenSearch] y [!DNL Live Search] no se pueden habilitar a la vez en la misma instancia de Commerce.

   ```bash
   bin/magento module:disable Magento_Elasticsearch Magento_Elasticsearch8 Magento_Elasticsearch7 Magento_OpenSearch Magento_ElasticsearchCatalogPermissions Magento_InventoryElasticsearch Magento_ElasticsearchCatalogPermissionsGraphQl
   ```

   [!DNL Elasticsearch] continúa administrando solicitudes de búsqueda desde la tienda mientras el servicio [!DNL Live Search] sincroniza los datos del catálogo e indexa los productos en segundo plano.

1. Instale las actualizaciones.

   ```bash
   bin/magento setup:upgrade
   ```

1. Compruebe que los siguientes [indexadores](https://experienceleague.adobe.com/es/docs/commerce-admin/systems/tools/index-management) estén configurados en &quot;Actualizar según lo programado&quot;:

   - Fuente de productos
   - Fuente de variante del producto
   - Fuente de atributos de catálogo
   - Fuente de precios de productos
   - Fuente de datos del sitio web Ámbitos
   - Fuente de datos de grupos de clientes ámbitos
   - Fuente de categorías
   - Fuente de permisos de categoría

Después de comprobar los indizadores, el siguiente paso es [configurar las claves API](#configure).

>[!TAB Instancia de Commerce existente]

Siga estas instrucciones si está instalando [!DNL Live Search] en una instancia de Commerce existente.

>[!NOTE]
>
>La configuración *Admin* > _[!UICONTROL Stores]_> [!UICONTROL Settings] >_[!UICONTROL Configuration]_ > **[!UICONTROL Live Search]** > **[!UICONTROL Storefront Features]** > **[!UICONTROL Enable Product Listing Widgets]** solo controla los widgets de la lista de productos. No hay ninguna configuración de *Admin* que deshabilite la experiencia completa de la tienda [!DNL Live Search] (como la ventana emergente de búsqueda). Use los comandos del módulo CLI en este procedimiento para mantener activa la búsqueda de tienda existente mientras configura [!DNL Live Search].

1. Confirme que se están ejecutando [trabajos cron](https://experienceleague.adobe.com/es/docs/commerce-operations/configuration-guide/cli/configure-cron-jobs) y [indexadores](https://experienceleague.adobe.com/es/docs/commerce-admin/systems/tools/index-management).

1. Use Compositor para añadir el módulo de Live Search al proyecto:

   ```bash
   composer require magento/live-search --no-update
   ```

1. Actualice las dependencias e instale la extensión:

   ```bash
   composer update magento/live-search --with-dependencies
   ```

1. Deshabilite los módulos de tienda [!DNL Live Search] y mantenga `Magento_LiveSearchAdapter` habilitado.

   ```bash
   bin/magento module:disable Magento_LiveSearchStorefrontPopover Magento_LiveSearchProductListing
   ```

   [!DNL Elasticsearch] continúa administrando solicitudes de búsqueda desde la tienda mientras el servicio [!DNL Live Search] sincroniza los datos del catálogo e indexa los productos en segundo plano. Mantener `Magento_LiveSearchAdapter` habilitado no cambia la búsqueda de tiendas a [!DNL Live Search]; el módulo solo debe permanecer habilitado para que las dependencias del motor de búsqueda de Commerce sigan resolviéndose correctamente.

   >[!IMPORTANT]
   >
   >Mantener `Magento_LiveSearchAdapter` habilitado durante esta fase, aunque estuviera [obsoleto](release-notes.md#live-search-400) a partir de [!DNL Live Search] 4.0.0. `Magento\Search\Model\EngineResolver` depende de que este módulo esté habilitado, por lo que al deshabilitarlo se interrumpe la búsqueda de tienda existente con un error `500`. `Magento_LiveSearchAdapter` tampoco se puede deshabilitar mientras `Magento_LiveSearchMetrics` esté habilitado, ya que `composer.json` del módulo `Magento_LiveSearchMetrics` declara una dependencia en `Magento_LiveSearchAdapter`. No necesita deshabilitar `Magento_LiveSearchMetrics` para este flujo de trabajo.

1. Instale las actualizaciones.

   ```bash
   bin/magento setup:upgrade
   ```

1. Compruebe que los siguientes [indexadores](https://experienceleague.adobe.com/es/docs/commerce-admin/systems/tools/index-management) estén configurados en &quot;Actualizar según lo programado&quot;:

   - Fuente de productos
   - Fuente de variante del producto
   - Fuente de atributos de catálogo
   - Fuente de precios de productos
   - Fuente de datos del sitio web Ámbitos
   - Fuente de datos de grupos de clientes ámbitos
   - Fuente de categorías
   - Fuente de permisos de categoría

1. Habilite la extensión [!DNL Live Search] y deshabilite [!DNL OpenSearch] (módulos Magento Elasticsearch y OpenSearch).

   ```bash
   bin/magento module:enable Magento_LiveSearchAdapter Magento_LiveSearchStorefrontPopover Magento_LiveSearchProductListing
   ```

   ```bash
   bin/magento module:disable Magento_Elasticsearch Magento_Elasticsearch6 Magento_Elasticsearch7 Magento_Elasticsearch8 Magento_OpenSearch Magento_ElasticsearchCatalogPermissions Magento_InventoryElasticsearch Magento_ElasticsearchCatalogPermissionsGraphQl
   ```

   >[!NOTE]
   >
   >[!DNL OpenSearch] y [!DNL Live Search] no se pueden habilitar a la vez en la misma instancia de Commerce. El comando disable incluye la lista de módulos de Commerce que admiten OpenSearch. Si la instancia de Commerce no tiene un módulo instalado, verá un error de `module does not exist`.

1. Instale las actualizaciones.

   ```bash
   bin/magento setup:upgrade
   ```

Después de comprobar los indizadores, el siguiente paso es [configurar las claves API](#configure).

>[!ENDTABS]

## &#x200B;2. Configuración de claves API {#configure}

La clave de API de Adobe Commerce y su clave privada asociada son necesarias para conectar [!DNL Live Search] a una instalación de Adobe Commerce. La clave de API se genera y se mantiene en la cuenta del titular de la licencia [!DNL Commerce], que puede compartirla con el desarrollador o el integrador de sistemas. A continuación, el desarrollador puede crear y administrar los espacios de datos SaaS en nombre del titular de la licencia. Si ya tiene un conjunto de claves API, no es necesario que las vuelva a generar.

Aprenda a configurar las claves API en el artículo [Conector de servicios de Commerce](../landing/saas.md).

## &#x200B;3. Sincronización de los datos del catálogo {#sync}

[!DNL Live Search] mueve los datos del catálogo a la infraestructura SaaS de Adobe. Los datos se indexan y los resultados de búsqueda se envían desde este índice directamente a la tienda. Según el tamaño y la complejidad, la indexación puede tardar entre 30 minutos y varias horas.

Para comenzar la sincronización inicial de los datos del catálogo con los servicios SaaS, ejecute los siguientes comandos en este orden:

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

Al ejecutar estos comandos, comienza la sincronización inicial de los datos del catálogo con los servicios SaaS.

>[!WARNING]
>
>Las operaciones de búsqueda y exploración de categorías no están disponibles durante la sincronización. El proceso puede tardar más de 1 hora según el tamaño del catálogo.

### Monitorización del progreso de sincronización

{{$include /help/_includes/data-export/verify-commerce-service-data-sync.md}}

{{install-data-sync-feed-status}}

### Futuras actualizaciones de productos

Después de la sincronización inicial, las actualizaciones incrementales de productos pueden tardar hasta 15 minutos en estar disponibles para la búsqueda de tiendas. Para obtener más información, consulte [Actualizaciones de productos de transmisión](indexing.md) en la documentación de indexación.

## &#x200B;4. Compruebe que los datos se han exportado {#verify}

Puede comprobar los datos de catálogo exportados desde Adobe Commerce en la base de datos y confirmar que los datos se han sincronizado correctamente con [!DNL Live Search] mediante el espacio de trabajo de GraphQL [!DNL Live Search].

- Desde la base de datos, utilice consultas SQL para buscar entradas en las siguientes tablas:

  - `cde_products_feed`
  - `cde_product_attributes_feed`

  >[!NOTE]
  >
  >Si recibe un error de `table does not exist`, busque las entradas en las tablas `catalog_data_exporter_products` y `catalog_data_exporter_product_attributes`. Estos nombres de tabla se usan en [!DNL Live Search] versiones anteriores a la 4.2.1.

- Use el [área de reproducción de GraphQL](https://experienceleague.adobe.com/es/docs/commerce/live-search/live-search-admin/graphql) con la consulta predeterminada (consulte [referencia de GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/) para obtener más información) para comprobar lo siguiente:

  - El recuento de productos devuelto está cerca de lo que se espera en la vista de la tienda.
  - Se devuelven las facetas.

Para obtener ayuda adicional, consulte [[!DNL Live Search] catálogo no sincronizado](https://experienceleague.adobe.com/es/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-catalog-data-sync) en la Base de conocimiento de soporte técnico.

## &#x200B;5. Configuración de los datos {#configuredata}

Configurar correctamente los datos del producto garantiza buenos resultados de búsqueda para los clientes. En esta sección, se habilitan los widgets de la lista de productos y se asignan categorías.

### Habilitar widgets de lista de productos

Al instalar [!DNL Live Search] 4.0.0+, el sistema habilita las utilidades de listado de productos de forma predeterminada. Cuando los widgets están habilitados, se utiliza un componente de interfaz de usuario diferente para los resultados de búsqueda y las páginas de lista de productos de exploración de categorías. Este componente de interfaz de usuario realiza llamadas directas a la [API del servicio de catálogo](https://developer.adobe.com/commerce/webapi/graphql/schema/live-search/queries/product-search), lo que resulta en tiempos de respuesta más rápidos.

Si tiene una versión de [!DNL Live Search] anterior a la 4.0.0 o posterior, debe habilitar manualmente el widget de lista de productos.

1. Desde *Admin*, vaya a **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. En **[!UICONTROL Live Search]**, seleccione **[!UICONTROL Storefront Features]**.
1. Establezca **[!UICONTROL Enable Product Listing Widgets]** en `Yes`.

   ![Habilitar widgets de lista de productos](assets/ls-admin-enable-widget.png)

Al cambiar esta configuración, aparece el mensaje `Page cache is invalidated`. Debe vaciar la caché de Magento para guardar el cambio.

1. Para tener acceso a la página [Administración de caché](https://experienceleague.adobe.com/es/docs/commerce-admin/systems/tools/cache-management), siga uno de estos procedimientos:

   - Haga clic en el vínculo **[!UICONTROL Cache Management]** en el mensaje situado encima del área de trabajo.
   - En la barra lateral _Admin_, vaya a **[!UICONTROL System]** > _[!UICONTROL Tools]_>**[!UICONTROL Cache Management]**.

1. Select la **configuración** [!UICONTROL Cache Type] y haga clic en **[!UICONTROL Flush Magento Cache]**.

   Los cambios en la tienda son inmediatos después de vaciar la caché.

### Asignar categorías

Los productos devueltos en [!DNL Live Search] deben asignarse a una [categoría](https://experienceleague.adobe.com/es/docs/commerce-admin/catalog/categories/categories). En Luma, por ejemplo, los productos se clasifican en categorías como &quot;Hombres&quot;, &quot;Mujeres&quot; y &quot;Engranajes&quot;. También se configuran subcategorías para &quot;Tops&quot;, &quot;Bottom&quot; y &quot;Watches&quot;. Estas asignaciones de categoría mejoran la granularidad al filtrar.

## &#x200B;6. Prueba de la conexión {#test}

Con los datos del catálogo ahora en SaaS, pruebe para asegurarse de que los datos del producto se devuelvan en los siguientes casos:

- La casilla [!UICONTROL Search] devuelve los resultados correctamente
- La exploración de categorías devuelve los resultados correctamente
- Las facetas están disponibles como filtros en las páginas de resultados de búsqueda

Si todo funciona correctamente, [!DNL Live Search] está instalado, conectado y listo para usarse.

Si encuentra problemas en la tienda, compruebe en el archivo `var/log/system.log` si hay errores de comunicación de API o errores en el lado de los servicios.

Para permitir que [!DNL Live Search] pase a través de un firewall, agregue `commerce.adobe.io` a la lista de permitidos.

## &#x200B;7. Verificar que los eventos capturan datos {#capture}

Asegúrese de que los eventos de tienda implementados en el sitio funcionen. Esta comprobación es especialmente importante para implementaciones sin encabezado.

- Revise los [eventos](https://developer.adobe.com/commerce/services/shared-services/storefront-events/#live-search) necesarios para [!DNL Live Search].
- Asegúrese de que el [tablero de Live Search](performance.md) muestre los datos de los entornos que no sean de producción.
- [Verificar la colección de eventos](https://developer.adobe.com/commerce/services/shared-services/storefront-events/collector/verify).

## &#x200B;8. Personalizar para tu tienda {#customize}

Ha instalado la extensión [!DNL Live Search], ha sincronizado, validado y configurado los datos. El siguiente paso es garantizar que los widgets de [!DNL Live Search] se ajusten al aspecto y la presentación de la tienda.

Puede aplicar estilo a los widgets de ventana emergente y PLP definiendo reglas CSS personalizadas según sea necesario. Ver [Elementos emergentes de estilo](storefront-popover.md#styling-popover-example) y [widget de página de lista de productos](plp-styling.md#styling-example).

Si desea ampliar la funcionalidad de los widgets, el código fuente de cada uno está disponible en un repositorio público.
En esta situación, puede personalizar JavaScript para sus propias necesidades y, a continuación, alojar su código personalizado en su CDN. Este script personalizado se comunica con el servicio [!DNL Live Search] y devuelve los resultados como de costumbre, lo que le permite controlar la funcionalidad del widget.

- [Repositorio de widgets PLP](https://github.com/adobe/storefront-product-listing-page)
- [Buscar repositorio de barra](https://github.com/adobe/storefront-search-as-you-type)

## Actualizando [!DNL Live Search] {#updating-live-search}

Antes de actualizar [!DNL Live Search], compruebe la versión de [!DNL Live Search] que se instaló con Composer.

```bash
composer show magento/module-live-search | grep version
```

Para actualizar [!DNL Live Search], ejecute lo siguiente desde la línea de comandos:

```bash
composer update magento/live-search --with-dependencies
```

Para actualizar a una versión principal como de la 3.1.1 a la 4.0.0, edite el archivo raíz [!DNL Composer] `.json` del proyecto de la siguiente manera:

1. Si su versión de `magento/live-search` instalada actualmente es `3.1.1` o inferior y está actualizando a la versión `4.0.0` o superior, ejecute el siguiente comando antes de la actualización:

   ```bash
   bin/magento module:enable Magento_AdvancedSearch
   ```

   Para obtener información acerca de la versión de `magento/live-search` instalada actualmente, ejecute el siguiente comando:

   ```bash
   composer show magento/live-search
   ```

1. Abra el archivo raíz `composer.json` y busque `magento/live-search`.

1. En la sección `require`, actualice el número de versión de la siguiente manera:

   ```json
   "require": {
      ...
      "magento/live-search": "^4.0",
      ...
    }
   ```

1. Guardar `composer.json`. A continuación, ejecute lo siguiente desde la línea de comandos:

   ```bash
   composer update magento/live-search --with-dependencies
   ```

## Desinstalando [!DNL Live Search]

Para desinstalar [!DNL Live Search], consulte [Desinstalar módulos](https://experienceleague.adobe.com/es/docs/commerce-operations/installation-guide/tutorials/uninstall-modules).

## [!DNL Live Search] paquetes

La extensión [!DNL Live Search] consta de los siguientes paquetes:

| Paquete | Descripción |
| --- | --- |
| `module-live-search` | Permite a los comerciantes definir la configuración de búsqueda para facetas, sinónimos, reglas de consulta, etc., y proporciona acceso a un área de reproducción de GraphQL de solo lectura para probar consultas de *Admin*. |
| `module-live-search-storefront-popover` | Una ventana emergente de &quot;búsqueda mientras escribe&quot; reemplaza la búsqueda rápida estándar y devuelve datos y miniaturas de los resultados de búsqueda principales. |
| `module-live-search-product-listing` | Proporciona cobertura para los resultados de búsqueda y exploración (PLP) e incluye las áreas de faceteado, ordenación y tarjeta de producto de la página. |
| `module-live-search-adapter` | **(A partir de [!DNL Live Search] 4.0.0, el adaptador de búsqueda ha quedado [obsoleto](release-notes.md#live-search-400).)** Enruta las solicitudes de búsqueda de la tienda al servicio [!DNL Live Search] y procesa los resultados en la tienda. <br /> - Examen de categorías - Enruta solicitudes desde la tienda [navegación superior](https://experienceleague.adobe.com/es/docs/commerce-admin/catalog/catalog/navigation/navigation-top) al servicio de búsqueda.<br />- Búsqueda global - Enruta solicitudes desde el campo [búsqueda rápida](https://experienceleague.adobe.com/es/docs/commerce-admin/catalog/catalog/search/search) al servicio [!DNL Live Search]. El campo de búsqueda rápida se encuentra en la esquina superior derecha de la página de la tienda. |

## Dependencias de [!DNL Live Search]

El metapaquete [!DNL Composer] para instalar la extensión [!DNL Live Search] incluye las siguientes dependencias de módulo.

- `magento/module-saas-catalog`
- `magento/module-saas-category`
- `magento/module-saas-category-permissions`
- `magento/module-saas-product-override`
- `magento/module-saas-product-variant`
- `magento/module-saas-price`
- `magento/module-saas-scopes`
- `magento/module-bundle-product-data-exporter`
- `magento/module-catalog-inventory-data-exporter`
- `magento/module-catalog-url-rewrite-data-exporter`
- `magento/module-configurable-product-data-exporter`
- `magento/module-parent-product-data-exporter`
- `magento/module-gift-card-product-data-exporter`
- `magento/module-bundle-product-override-data-exporter`
- `data-services`
- `services-id`

## Conceptos avanzados

Las secciones siguientes proporcionan temas más avanzados al utilizar [!DNL Live Search] y [!DNL Catalog Service].

### Extremo

[!DNL Live Search] se comunica a través del extremo en `https://catalog-service.adobe.io/graphql`.

Como [!DNL Live Search] no tiene acceso a la base de datos de productos completa, las API de GraphQL y Commerce Core GraphQL de [!DNL Live Search] no tienen paridad completa.

Adobe recomienda llamar a las API de SaaS directamente, específicamente al punto final del servicio de catálogo.

- Obtenga rendimiento y reduzca la carga del procesador omitiendo el proceso de Graphql/base de datos de Commerce
- Para obtener rendimiento y reducir la carga del procesador, llame a [!DNL Live Search], [!DNL Catalog Service] y [!DNL Product Recommendations] desde un único extremo mediante la federación [!DNL Catalog Service].

En algunos casos de uso, sería mejor llamar al [!DNL Catalog Service] para obtener detalles del producto y escenarios similares. Consulte la consulta de GraphQL [refineProduct](https://developer.adobe.com/commerce/webapi/graphql/schema/catalog-service/queries/refine-product) para obtener más información.

Si tiene una implementación personalizada sin encabezado, consulte las implementaciones de referencia de [!DNL Live Search]:

- [Widget PLP](https://github.com/adobe/storefront-product-listing-page)
- [[!DNL Live Search] campo](https://github.com/adobe/storefront-search-as-you-type)

La recopilación automática de datos de interacción del usuario no funciona de forma predeterminada si no se utilizan componentes estándar como el adaptador de búsqueda, los widgets de Luma o los widgets de CIF de AEM. Adobe AI utiliza estos datos recopilados para la comercialización inteligente y el seguimiento del rendimiento. Para resolver este problema, debe desarrollar una solución personalizada para implementar esta recopilación de datos de forma directa.

La última versión de [!DNL Live Search] ya usa [!DNL Catalog Service].

### Compatibilidad de idiomas

[!DNL Live Search] widgets admiten los siguientes idiomas:

|  |  |  |  |
|---|---|---|---|
| Idioma | Región | Código de idioma | Configuración regional de Magento |
| Búlgaro | Bulgaria | bg_BG | bg_BG |
| Catalán | España | ca_ES | ca_ES |
| Checo | República Checa | cs_CZ | cs_CZ |
| Danés | Dinamarca | da_DK | da_DK |
| Alemán | Alemania | de_DE | de_DE |
| Griego | Grecia | el_GR | el_GR |
| Inglés | Reino Unido | en_GB | en_GB |
| Inglés | Estados Unidos | en_US | en_US |
| Español | España | es_ES | es_ES |
| Estonio | Estonia | et_EE | et_EE |
| Vasco | España | eu_ES | eu_ES |
| persa | Irán | fa_IR | fa_IR |
| Finés | Finlandia | fi_FI | fi_FI |
| francés | Francia | fr_FR | fr_FR |
| Gallego | España | gl_ES | gl_ES |
| Hindi | India | hi_IN | hi_IN |
| Húngaro | Hungría | hu_HU | hu_HU |
| Indonesio | Indonesia | id_ID | id_ID |
| Italiano | Italia | it_IT | it_IT |
| Japonés | Japón | ja_JP | ja_JP |
| Coreano | Corea del Sur | ko_KR | ko_KR |
| Lituano | Lituania | lt_LT | lt_LT |
| Letón | Letonia | lv_LV | lv_LV |
| Noruego | Noruega Bokmal | nb_NO | nb_NO |
| Neerlandés | Países Bajos | nl_NL | nl_NL |
| Polaco | Polonia | pl_PL | pl_PL |
| Portugués | Brasil | pt_BR | pt_BR |
| Portugués | Portugal | pt_PT | pt_PT |
| Rumano | Rumanía | ro_RO | ro_RO |
| Ruso | Rusia | ru_RU | ru_RU |
| Sueco | Suecia | sv_SE | sv_SE |
| Tailandés | Tailandia | th_TH | th_TH |
| Turco | Turquía | tr_TR | tr_TR |
| Chino | China | zh_CN | zh_Hans_CN |
| Chino | Taiwán | zh_TW | zh_Hant_TW |

Si el widget detecta que la configuración del idioma de administración de Commerce coincide con un idioma compatible, establece de forma predeterminada ese idioma. De lo contrario, el widget toma el valor predeterminado Inglés. En el Administrador, la configuración de idioma se establece navegando hasta _[!UICONTROL Stores]_> [!UICONTROL Settings] >_[!UICONTROL Configuration]_ > _[!UICONTROL General]_> [!UICONTROL Country Options].

Los administradores también pueden establecer el idioma de [índice de búsqueda](settings.md#language) para garantizar mejores resultados de búsqueda.

### Repositorio de código Widget

El código del widget de página de lista de productos y del widget de campo [!DNL Live Search] está disponible para su descarga en GitHub.

Los desarrolladores que tengan acceso al código pueden personalizar su funcionamiento y aspecto. Alojan el código en sus propios servidores pero siguen usando el servicio [!DNL Live Search].

- [Widget PLP](https://github.com/adobe/storefront-product-listing-page)
- [Barra de búsqueda](https://github.com/adobe/storefront-search-as-you-type)

### Extensión de Data Export

Una vez habilitado [!DNL Live Search], la extensión de exportación de datos sincroniza los datos de Commerce entre la aplicación de Commerce y [!DNL Live Search]. Este proceso garantiza que los datos de Commerce más actuales estén disponibles en la tienda. En Admin, puede comprobar el estado de la sincronización mediante el panel de control de Data Management. Puede administrar y solucionar problemas del proceso de exportación de datos mediante la CLI de Commerce y los registros. Para obtener más información, consulte la [Guía de exportación de datos](../data-export/overview.md).

### Inventory management

[!DNL Live Search] admite las funciones de [Inventory management](https://experienceleague.adobe.com/es/docs/commerce-admin/inventory/introduction) en Commerce. Para habilitar la compatibilidad total, debe [actualizar](install.md#updating-live-search) el módulo de dependencia `commerce-data-export` a la versión 102.2.0+.

[!DNL Live Search] devuelve un valor booleano que indica si un producto está disponible en Inventory management, pero no contiene información sobre el origen que tiene las existencias.

### Indexador de precios

Los clientes de [!DNL Live Search] pueden usar el [indexador de precios SaaS](../price-index/price-indexing.md), que proporciona actualizaciones de cambio de precios y tiempo de sincronización más rápidos.

### Tarifa soportada

[!DNL Live Search] widgets admiten la mayoría de los tipos de precios admitidos por Adobe Commerce, pero no todos.

Actualmente, se admiten precios básicos. Los precios avanzados que no son compatibles son:

- Coste
- Precio Mínimo Anunciado

Consulte [Malla de API](../catalog-service/mesh.md) para cálculos de precios más complejos.

El formato de precio admite la configuración regional en la instancia de Commerce: *Tiendas* > Configuración > *Configuración* > General > *General* > Opciones locales > Configuración regional.

### Compatibilidad con tienda sin encabezado

De forma opcional, instale el módulo `module-data-services-graphql` que expanda la cobertura de GraphQL existente de la aplicación para incluir los campos necesarios para la recopilación de datos de comportamiento de la tienda.

```bash
composer require magento/module-data-services-graphql
```

Este módulo agrega contextos adicionales a las consultas de GraphQL:

- `dataServicesStorefrontInstanceContext`
- `dataServicesMagentoExtensionContext`
- `dataServicesStoreConfigurationContext`

### Compatibilidad con B2B

[!DNL Live Search] admite [funcionalidad B2B](https://experienceleague.adobe.com/es/docs/commerce-admin/b2b/guide-overview) con [limitaciones](boundaries-limits.md#b2b-and-category-permissions) adicionales.

### Compatibilidad con PWA

[!DNL Live Search] funciona con PWA Studio, pero los desarrolladores de tiendas ven diferencias en comparación con otras implementaciones de Commerce, especialmente en ciertos escenarios impulsados por GraphQL y características de respuesta.

- La implementación actual de PWA de [!DNL Live Search] requiere más tiempo de procesamiento para devolver resultados de búsqueda que [!DNL Live Search] con la tienda nativa de Commerce.
- [!DNL Live Search] en PWA no admite [administración de eventos](https://developer.adobe.com/commerce/services/shared-services/storefront-events/sdk/). Como resultado, los informes de búsqueda y la comercialización inteligente no funcionan en las tiendas de PWA.
- Al usar [PWA Studio](https://developer.adobe.com/commerce/pwa-studio/), GraphQL no admite el filtrado directamente en `description`, `name`, `short_description`, pero estos campos se pueden devolver con un filtro más general.

Para usar [!DNL Live Search] con PWA Studio, los integradores también deben:

1. Instalar [livessearch-storefront-utils](https://www.npmjs.com/package/@magento/ds-livesearch-storefront-utils).
1. Establezca `environmentId` en el objeto `storeDetails`.

   ```javascript
   const storeDetails: StoreDetailsProps = {
       environmentId: <Storefront_ID>,
       websiteCode: "base",
       storeCode: "main_website_store",
       storeViewCode: "default",
       searchUnitId: searchUnitId,
       config: {
           minQueryLength: 5,
           pageSize: 8,
           currencySymbol: "$",
           },
       };
   ```

### Cookies

Para mejorar la funcionalidad de búsqueda, [!DNL Live Search] recopila datos de interacción del usuario y almacena esta información en cookies del explorador. Esta recopilación de datos requiere el consentimiento del usuario cuando las restricciones de cookies están habilitadas. [!DNL Live Search] y [!DNL Product Recommendations] comparten el mismo mecanismo de recopilación de datos y administración de cookies. Para obtener más información sobre las restricciones de cookies y el cumplimiento de la privacidad, consulte [Administrar restricciones de cookies](../product-recommendations/setting-cookie.md).

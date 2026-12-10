---
title: Solucionar problemas de [!DNL Live Search]
description: Solucionar problemas comunes de [!DNL Live Search], incluida la clasificación, los resultados duplicados, los códigos de error, las facetas y la sincronización.
role: Admin, Developer
feature: Services, Search
mini-toc-levels: 3
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
source-git-commit: a2af43c6096e62da6cdaff9b32b51708923cfe1a
workflow-type: tm+mt
source-wordcount: '1974'
ht-degree: 1%
---
# Solucionar problemas de [!DNL Live Search]

En este tema se tratan los problemas con los que se encuentran los comerciantes con más frecuencia con [!DNL Live Search], por qué ocurren y cómo resolverlos. Utilícelo con [Prácticas recomendadas](best-practice.md) cuando investigue un problema de relevancia y con [Agregar reglas](rules-add.md) para la configuración de comercialización.

Cada problema sigue el mismo patrón: el síntoma, su causa y cómo resolverlo.

## Relevancia de búsqueda y clasificación {#relevance}

Estos problemas se producen cuando la búsqueda devuelve los productos correctos en un orden incorrecto o devuelve productos relacionados de forma temporal.

### Un producto principal clasifica por debajo de sus propios accesorios {#primary-below-accessories}

**Síntoma:** Un comprador busca un producto específico, a menudo por SKU o nombre de modelo, pero los accesorios relacionados o las variantes de menor valor están por encima de él.

**Ejemplo:** Un comerciante vende una barra de luces LED de buque insignia bajo el número de modelo `LH2569`. Al buscar `LH2569`, se devuelve una cubierta de barra de luz y, a continuación, un modelo de barra de luz diferente, antes del propio `LH2569`.

**Causa:** De manera predeterminada, [!DNL Live Search] se clasifica según la relevancia de texto basada en palabras clave, no según la intención del comprador. Varios factores comúnmente se combinan para causar esto:

- **Normalización de longitud de campo:** Los nombres de productos más cortos, que son típicos de los accesorios, pueden tener una puntuación tan alta como o más alta que los nombres descriptivos más largos, incluso cuando el nombre más largo es la mejor coincidencia.
- **Frecuencia de palabras clave:** Si el término de búsqueda aparece con mayor frecuencia en los nombres y descripciones de los accesorios que en el producto principal, la puntuación basada en la frecuencia favorece al accesorio.
- **Datos de comportamiento ligeros:** Si las señales de clasificación inteligente, como *Más comprados* y *Más visitados*, aún no se han acumulado para el SKU principal, nada contradice la relevancia del texto.
- **No hay ningún atributo que distinga los productos principales de los accesorios:** Sin un atributo de ampliación, regla o específico, [!DNL Live Search] no tiene ninguna señal para preferir uno sobre el otro.

La relevancia del texto a menudo domina la clasificación porque su puntuación es ilimitada, mientras que la influencia del comportamiento está limitada. Consulte [Aumento de clasificación inteligente](rules-add.md#intelligent-ranking-boost).

**Resolución:**

1. Ejecute la consulta en el panel **[!UICONTROL Test your rule]** para ver la clasificación de los resultados principales. Ver [Agregar reglas](rules-add.md).

   <!-- TBD (SME): The previous draft started with "Run the query with debugOptions/explain output enabled to see the score breakdown." Document how merchants enable debugOptions (or link to the developer documentation), then restore this step. -->

1. Reduzca la duplicación de palabras clave. Asegúrese de que los nombres y las descripciones de los accesorios no repitan innecesariamente el número de modelo del producto principal.
1. Cree una [regla de comercialización de búsqueda](rules-add.md) de destino para fijar o ampliar el SKU principal para su propia consulta.
1. Confirme que la clasificación y los eventos inteligentes están correctamente configurados para que las señales de comportamiento se puedan acumular. Ver [Aprovechar metadatos de productos](best-practice.md#leverage-product-metadata) y [[!DNL Live Search] eventos](https://developer.adobe.com/commerce/services/shared-services/storefront-events/#live-search).
1. Vuelva a realizar la prueba en el panel **[!UICONTROL Test your rule]** y supervise **[!UICONTROL Avg. click position]** en el [área de trabajo de rendimiento](performance.md).

### Las coincidencias de palabras parciales y de derivación devuelven productos relacionados de forma flexible {#partial-word-stemming}

**Síntoma:** Las búsquedas devuelven productos que coinciden con solo una parte de una palabra o con una forma diferente de la palabra.

**Ejemplos:**

- **Términos compuestos:** La búsqueda de &quot;helado&quot; devuelve productos que contienen solo &quot;helado&quot; o solo &quot;crema&quot;, aunque no sean productos de helado.
- **Transmisión:** [!DNL Live Search] reduce las palabras a su forma raíz, de modo que &quot;caminar&quot; y &quot;caminar&quot; coinciden con &quot;caminar&quot;. En ocasiones, una palabra se origina en un fragmento corto que también coincide con un producto no relacionado.

**Causa:** [!DNL Live Search] divide las palabras compuestas en partes y deriva las palabras a su forma raíz para admitir coincidencias parciales. Para algunos términos, esto muestra productos no relacionados.

**Resolución:**

1. Confirme el comportamiento con el término de búsqueda exacto y los productos afectados.
1. Cuando un término específico no funcione correctamente de forma consistente, agregue un [sinónimo](synonyms-add.md) que asigne los formularios divididos y combinados, o ajuste una regla de búsqueda, para reducir el impacto.
1. Si el problema afecta a un término de búsqueda de alto valor, abra un ticket de asistencia con la consulta exacta y los resultados actuales y esperados. La asistencia técnica puede aplicar una excepción de derivación específica para términos específicos.

### Las variaciones de nombre y número de modelo devuelven resultados inesperados {#model-variations}

**Síntoma:** las búsquedas devuelven resultados irrelevantes cuando los compradores introducen nombres de modelo o identificadores en un formato diferente de los datos del catálogo.

**Ejemplo:** Un comprador busca `1855pro2`, pero el producto está almacenado como `18-55 Pro II`.

**Causa:** Las diferencias de espaciado, puntuación y números romanos pueden impedir que la consulta coincida con el identificador tal como aparece en el catálogo. Como resultado, la búsqueda puede devolver productos no relacionados u omitir el producto deseado.

**Resolución:**

- Agregue [sinónimos](synonyms-add.md) que asignen los formatos, por ejemplo `1855pro2` a `18-55 Pro II`.
- Cuando muchos productos necesiten variaciones, cree un atributo de producto en el que se pueda buscar y que contenga alias comunes, como `1855pro2`, `18-55 Pro II` y `18 55 Pro 2`:

  1. En **[!UICONTROL Storefront Properties]** para el atributo, establezca **[!UICONTROL Use in Search]** en **[!UICONTROL Yes]**.
  1. En los productos relevantes, añada los términos de búsqueda que desee hacer coincidir.
  1. Espere al siguiente ciclo de sincronización e índice.

  El producto aparece ahora para los términos adicionales.

## Precisión de resultados de búsqueda {#accuracy}

Estos problemas se producen cuando los resultados incluyen productos duplicados, no incluyen productos o difieren entre las superficies de la tienda.

### El mismo producto aparece más de una vez {#duplicate-results}

**Síntoma:** El mismo producto aparece más de una vez en los resultados.

**Causa:** Normalmente, la SKU de un producto se cambió mientras el producto estaba habilitado.

**Resolución:**

1. Vuelva a establecer el SKU en su valor original.
1. Deshabilite el producto y guárdelo.
1. Espere a que el producto deje de aparecer en los resultados de búsqueda.
1. Actualice el SKU al nuevo valor.
1. Vuelva a activar el producto y guárdelo.

Para evitarlo, deshabilite siempre un producto antes de cambiar su SKU, espere a que se sincronice y, a continuación, actualícelo y actívelo.

### Faltan productos en las páginas de búsqueda, categoría o listado {#missing-products}

**Síntoma:** Menos productos aparecen de lo esperado. Por ejemplo, un tamaño de página de 12 devuelve solo 11 productos.

**Causas y resoluciones:**

- **Disparidad en la configuración de existencias:** Si **[!UICONTROL Enable Product Listing Widgets]** se establece en **[!UICONTROL No]** y **[!UICONTROL Display Out of Stock Products]** se establece en **[!UICONTROL No]**, la API [!DNL Live Search] devuelve productos sin existencias, pero la tienda los elimina cuando procesa la página. Confirme que los cambios de estado de las existencias se han sincronizado y vacíe la caché de la página de Commerce. Los resultados también se almacenan en caché durante un máximo de 15 minutos. **[!UICONTROL Display Out of Stock Products]** no está disponible en el administrador de [!DNL Adobe Commerce as a Cloud Service]. Consulte [Administrar productos sin existencias](manage-out-of-stock-products.md).
- **Se cambió un SKU sin deshabilitar primero el producto:** Consulte [El mismo producto aparece más de una vez](#duplicate-results).

Para solucionar problemas, ejecute una consulta de GraphQL directamente en el índice del catálogo y compare los resultados con lo que muestra la página de la tienda. Ver [GraphQL](graphql.md).

### La ventana emergente y la página de resultados muestran resultados diferentes {#popover-mismatch}

**Síntoma:** La ventana emergente y la página de resultados de búsqueda devuelven resultados diferentes para la misma consulta.

**Causa:** La ventana emergente y la página de resultados usan configuraciones o cachés diferentes. En implementaciones híbridas o personalizadas, también pueden utilizar diferentes tecnologías de búsqueda. Ver [widgets de tienda](storefront-widgets.md).

**Resolución:** Confirme que ambos llaman a [!DNL Live Search] de la misma manera y que ninguna implementación de búsqueda heredada o de reserva sigue parcialmente activa.

## Errores al consultar {#errors}

Estos errores se devuelven al consultar [!DNL Live Search], desde la tienda o directamente a través de la API.

### Código de error 1001: índice no encontrado {#error-1001}

**Causa:** El índice de productos para la consulta aún no se ha creado o la asignación de derechos o sincronización no se ha completado.

**Resolución:**

1. Confirme que su derecho a la cuenta está activo.
1. Confirme que los datos del catálogo y los metadatos de atributos se han sincronizado correctamente.
1. Si el problema persiste después del tiempo de sincronización esperado, póngase en contacto con el servicio de asistencia técnica con el ID de entorno y la consulta exacta. Para ver los tiempos de sincronización, consulte [Indexación](indexing.md).

### Código de error 1002: error de ejecución de búsqueda {#error-1002}

**Causa:** Los metadatos del atributo no coinciden con la configuración de faceta para ese atributo. Por ejemplo, el tipo de datos o el tipo de filtro difieren.

**Resolución:**

1. En el Administrador, vaya a **[!UICONTROL Marketing]** > _[!UICONTROL SEO & Search]_>**[!UICONTROL Live Search]**>**[!UICONTROL Faceting]**.
1. Compare la configuración de faceta con los metadatos de atributo de los atributos implicados.
1. Si encuentra una discrepancia, como numérica, de selección múltiple, de entrada de front-end o de tipo de datos, quite el atributo de las facetas, agréguelo de nuevo y publique.
1. Espere al menos 15 minutos antes de volver a realizar la consulta.
1. Si el problema afecta a vistas de tienda específicas, repita estos pasos para cada vista de tienda.

### &quot;ID de cliente no válido&quot; o errores de clave de API {#api-key-errors}

**Causa:** La clave de API (`x-api-key`) no coincide con el entorno al que llama.

**Resolución:**

- Para el extremo de producción (`catalog-service.adobe.io/graphql`), use su **[!UICONTROL Production Public Key]** desde Commerce Services Connector.
- Para el extremo de la zona protegida (`catalog-service-sandbox.adobe.io/graphql`), use **[!UICONTROL Sandbox Public Key]**.

Confirme que la clave coincide con el entorno y vuelva a realizar la prueba.

## Facetas y filtrado {#facets}

Estos problemas afectan a las facetas que aparecen y a las opciones que devuelven.

### Un atributo no aparece en la lista de facetas {#attribute-missing-from-facets}

**Causa:** El atributo no se puede filtrar o sus metadatos no se sincronizaron.

**Resolución:**

- Confirme que el atributo tiene las siguientes propiedades de tienda. Para obtener instrucciones,
consulte [Agregar una faceta](facets-add.md).
  - **[!UICONTROL Use in Search]**: `Yes`
  - **[!UICONTROL Use in Layered Navigation]**: `Filterable (with results)`
  - **[!UICONTROL Use in Search Results Layered Navigation]**: `Yes`
- Confirme que los metadatos del atributo se sincronizaron correctamente con [!DNL Catalog Service].

### Una consulta de faceta no devuelve ninguna faceta {#no-facets}

**Causa:** Las facetas no están configuradas para la vista de almacén o los metadatos de atributo no se han sincronizado.

**Resolución:**

- Confirme que las facetas están configuradas para la vista de tienda.
- Confirme que los metadatos del atributo se hayan sincronizado con el servicio de indexación.

### Las opciones de faceta tienen un límite de 100 {#facet-cap}

**Causa:** De forma predeterminada, una faceta devuelve hasta 100 opciones.

**Resolución:** Para aumentar el límite, abra un ticket de asistencia que describa el tamaño del catálogo y el caso de uso. Adobe evalúa el impacto en el rendimiento antes de aumentarlo para su entorno. Consulte [Límites y límites](boundaries-limits.md#facets).

## Tipos de productos {#product-types}

Algunos tipos de producto requieren una versión mínima del módulo de exportación de datos.

### El paquete y los productos agrupados no aparecen correctamente {#bundle-grouped}

**Causa:** El paquete y los productos agrupados son compatibles, pero requieren `commerce-data-export` versión 101.3.1 o posterior.

**Resolución:** Confirme la versión del módulo y actualícela si es necesario antes de seguir solucionando problemas.

## Cambios de configuración y sincronización de sincronización {#sync-timing}

Los cambios en el administrador o en el catálogo tardan un tiempo en llegar a los resultados de búsqueda. Utilice esta sección cuando un cambio no aparezca según lo esperado.

### Un cambio aún no se refleja en los resultados de búsqueda {#change-not-reflected}

**Causa:**

- Los resultados de la búsqueda se almacenan en caché durante un máximo de 15 minutos.
- Los cambios en los metadatos de atributos del producto, como la configuración que permite búsquedas, ordenaciones o filtros, y los cambios en los sinónimos requieren un reíndice.

Para saber cuánto tiempo tarda cada tipo de cambio, vea [Indexación](indexing.md).

**Resolución:** Para omitir la caché mientras realiza la prueba, realice una de las siguientes acciones:

- En el administrador [!DNL Live Search], utilice el panel **[!UICONTROL Test your rule]** cuando agregue una regla.
- Pase el encabezado HTTP `Magento-Is-Preview: true`.

## Límites de comercialización y sinónimos {#limits}

[!DNL Live Search] limita el número de reglas, sinónimos y atributos que puede configurar.

### Ha alcanzado un límite de comercialización, sinónimo o atributo {#limit-reached}

**Causa:** [!DNL Live Search] aplica límites predeterminados para proteger el rendimiento a escala; por ejemplo, 50 reglas de comercialización de búsqueda y 200 sinónimos por vista de tienda. Otros límites se aplican a los eventos de clasificación manuales por regla, a los atributos que se pueden ordenar, filtrar y buscar, y a los valores de faceta.

**Resolución:** Si el tamaño del catálogo o el caso de uso requieren un límite más alto, abra un ticket de asistencia que describa el catálogo y la configuración. Adobe evalúa los incrementos caso por caso. Consulte [Límites y límites](boundaries-limits.md).

## Preguntas más frecuentes {#faq}

+++¿Puedo combinar una estrategia de clasificación inteligente, como la Más comprada, con una opción de ordenación manual?

No. Las estrategias de clasificación inteligentes no se pueden combinar con las opciones de ordenación regulares.

+++

+++¿Puedo crear un orden manual de un atributo como, por ejemplo, para mostrar primero las marcas principales en lugar de alfabéticamente?

No. Actualmente no se admite el orden manual de un atributo.

+++

+++¿Puedo deshabilitar [!DNL Live Search] en páginas de categoría y utilizarlo solamente para la página de búsqueda?

No. [!DNL Live Search] aplica la comercialización de categorías de forma predeterminada dondequiera que esté habilitada. Consulte [Comercialización por categorías](category-merch.md).

+++

+++¿Admite [!DNL Live Search] inventario de varios orígenes?

Sí. [!DNL Live Search] 4.0.0 y versiones posteriores admiten Inventory management (anteriormente conocido como Multi-Source Inventory o MSI) cuando `commerce-data-export` es la versión 102.2.0 o posterior. Ver [Notas de la versión](release-notes.md).

+++

+++¿El widget PLP y la ventana emergente utilizan la misma fuente de datos?

No. La ventana emergente utiliza el servicio de búsqueda directamente. El widget PLP utiliza el servicio Catalog Storefront, que proporciona más datos, como nombres de categorías e información de variantes, a costa de una latencia ligeramente mayor. Ver [widgets de tienda](storefront-widgets.md).

+++

+++¿Cuánto tiempo tarda la clasificación inteligente en reflejar el nuevo comportamiento del comprador?

Las señales de clasificación inteligentes, como *Más comprados* y *Más visitados*, dependen de la actividad del comprador que se recopila mediante eventos y se procesa varias veces al día. Permita entre varios días y semanas de tráfico representativo antes de evaluar el impacto.

+++

## Más ayuda {#more-help}

Para obtener más información sobre la solución de problemas, consulte los siguientes artículos de la base de conocimientos:

- [El catálogo [!DNL Live Search] no está sincronizado](https://experienceleague.adobe.com/en/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-catalog-data-sync)
- [El panel [!DNL Live Search] y la clasificación de resultados de búsqueda son incorrectos](https://experienceleague.adobe.com/en/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-dashboard-ranking-incorrect)
- [Las facetas [!DNL Live Search] no están ordenadas alfabéticamente](https://experienceleague.adobe.com/en/docs/commerce-knowledge-base/kb/troubleshooting/miscellaneous/live-search-facets-not-sorted)

Si necesita más ayuda, comuníquese con [Soporte técnico de Adobe Commerce](https://experienceleague.adobe.com/en/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide).

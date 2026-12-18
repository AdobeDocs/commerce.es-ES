---
title: Notas de la versión de AEM Assets Integration
description: Revise las notas de la versión para obtener información acerca de todas las versiones de integración de AEM Assets.
feature: CMS, Media, Release Notes
exl-id: 0d639565-812f-481a-afd6-6e6fa54ed70e
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
feature_v2:
  - id: ddbd0f6e-b569-5a04-8a70-55058777c373
    internal-label: CMS
  - id: 4ca54350-01cb-5b22-8966-5f2873dc6d90
    internal-label: Media
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 9c8173bb695ca408e0a128ab7315b837cf026fa5
workflow-type: tm+mt
source-wordcount: '2059'
ht-degree: 0%
---
# Notas de la versión de AEM Assets Integration

Estas notas de la versión describen todas las versiones de para la integración de AEM Assets e incluyen:

![Nuevas](../assets/new.svg) nuevas características
![Se corrigió el problema](../assets/fix.svg) Correcciones y mejoras
![Problema conocido](../assets/bug.svg) Problemas conocidos

Para ver los cambios y correcciones de características publicados fuera de la versión normal de la funcionalidad, consulte las secciones _Actualizaciones de servicios alojados_.

Obtenga más información acerca de las próximas versiones, la compatibilidad del producto y las versiones de Adobe Commerce que admiten la extensión de integración de AEM Assets. Consulte los temas [Programación de versiones](https://experienceleague.adobe.com/es/docs/commerce-operations/release/planning/schedule) y [Disponibilidad del producto](https://experienceleague.adobe.com/es/docs/commerce-operations/release/product-availability) de Adobe Commerce.

## Actualizaciones de servicios alojados

Estas notas de la versión describen los cambios y correcciones de características que se produjeron y que se lanzaron fuera de las versiones de funciones normales para el servicio alojado.

+++Actualizaciones de servicios alojados

_11 de septiembre de 2025_

![Nuevo problema](../assets/new.svg) actualizó los extremos [coincidencia automática personalizada](https://experienceleague.adobe.com/es/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank} con un nuevo atributo `asset_matches`.

_11 de febrero de 2025_

![Nuevo problema](../assets/new.svg) Ahora, los comerciantes pueden sincronizar imágenes para productos y categorías.

+++

## Versión 1.4.13

_14 de diciembre de 2026_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.6 y versiones posteriores.

![Se corrigió un problema](../assets/fix.svg)<!-- Issue ACAP-1368 --> Se corrigió un problema en el cual al eliminar una imagen de [!DNL AEM Assets] no se quitaba de [!DNL Catalog Service] si la imagen no tenía un rol de imagen asignado. Estas eliminaciones ahora se sincronizan con [!DNL Catalog Service], por lo que la imagen ya no aparece en la tienda.

## Versión 1.4.12

_28 de octubre de 2026_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.6 y versiones posteriores.

![Se corrigió un problema](../assets/fix.svg)<!-- Issue ACAP-1335 --> Se corrigió la administración de imágenes de categoría al cambiar la propiedad de la visualización entre Adobe Commerce y los AEM Assets. Las selecciones de recursos de AEM ahora se almacenan en un atributo `asset_role_image` específico, lo que las preserva cuando cambia la propiedad. Las lecturas y exportaciones de imágenes de categoría utilizan el valor de función de recurso de AEM cuando el AEM Assets posee la visualización, incluidos los valores específicos de la vista de tienda durante la exportación. Las direcciones URL de entrega de recursos HTTP/HTTPS existentes de AEM en el atributo category `image` se migran al nuevo atributo sin sobrescribir los valores de funciones de recursos existentes.

![Se ha corregido un problema](../assets/fix.svg)<!-- Issue ACAP-2180 --> que corregía el campo de categoría GraphQL `asset_role_image` para que devolviera `null` cuando Adobe Commerce posee la visualización y el valor de función de recurso de categoría cuando el AEM Assets posee la visualización.

![Se ha corregido un problema](../assets/fix.svg)<!-- Issue ACAP-2180 --> que impedía que las funciones de recurso de AEM se exportaran correctamente en la fuente del producto. Ahora, las funciones de recurso de AEM se exportan correctamente.

![Se ha corregido un problema](../assets/fix.svg)<!-- Issue ACAP-1338 --> Se han actualizado las dependencias del paquete, incluida la restauración de los requisitos explícitos para los paquetes de ID de Adobe IMS, eventos de Commerce y Servicios, y la eliminación del requisito explícito `magento/framework`.

## Versión 1.4.9

_7 de octubre de 2026_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Se ha corregido un problema](../assets/fix.svg)<!-- Issue CCSAAS-5562 --> Se ha corregido un problema intermitente por el cual al crear una categoría en el administrador se mostraba un error de `Deprecated Functionality` porque `null` se usaba como un desplazamiento de matriz. Ahora, el formulario **Nueva categoría** se carga sin el aviso de obsolescencia y las categorías se pueden crear correctamente.

## Versión 1.4.8

_5 de octubre de 2026_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Se ha corregido un problema](../assets/fix.svg)<!-- Issue ACAP-1339 --> que causaba que las imágenes de categoría de los AEM Assets no se exportaran al catálogo ni se devolvieran en las respuestas de GraphQL cuando AEM Assets era el propietario de la visualización. Para exportar la imagen, reasigne el recurso de AEM a la categoría después de aplicar la corrección.

## Versión 1.4.7

_18 de septiembre de 2026_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Se ha corregido un problema](../assets/fix.svg)<!-- Issue ACAP-1317 --> que causaba que al guardar la configuración de **[!UICONTROL AEM Assets Integration]**, incluida su carga de `workspace.json` con `Commerce Async Config Save` (introducido en Adobe Commerce 2.4.7) habilitado, no se pudiera registrar ni actualizar el inquilino con ARES. La configuración parecía guardarse correctamente, pero los valores de OAuth de App Builder permanecían sin cambios. El consumidor asincrónico ahora procesa correctamente las credenciales cargadas.

>[!IMPORTANT]
>
>Si usa un elemento de coincidencia personalizado con Guardar configuración asincrónica habilitada, vuelva a cargar el archivo `workspace.json` después de la actualización. Para obtener instrucciones, consulte [Guardar configuración asincrónica](synchronize/custom-match.md#async-config-save).

## Versión 1.4.6

_8 de septiembre de 2026_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Nuevo problema](../assets/new.svg)<!-- Issue ACAP-1272 --> Las funciones de imagen de AEM personalizadas ahora se conservan durante la sincronización. Los valores personalizados del campo de metadatos AEM `commerce:roles` se incorporan y asignan a los datos de la galería de medios del producto Commerce, además de las cuatro funciones estándar (`image`, `small_image`, `thumbnail` y `swatch_image`). Para obtener más información, consulte [Coincidencia automática personalizada](synchronize/custom-match.md).

![Nuevo problema](../assets/new.svg)<!-- Issue ACAP-1272 --> Adobe Commerce ahora puede buscar actualizaciones de la extensión de integración de AEM Assets de forma asíncrona y notificar a los administradores del administrador cuando haya una nueva versión disponible. Los administradores también pueden ejecutar una comprobación manual mediante `bin/magento aem:assets:check-update`. Para obtener más información, consulte [Buscar actualizaciones de la extensión](get-started/check-for-updates.md).

## Versión 1.4.5

_3 de agosto de 2026_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Se ha corregido un problema](../assets/fix.svg)<!-- Issue ACAP-1321 --> que provocaba un problema de compatibilidad con versiones anteriores y visibilidad de recursos en la vista de tienda. Las solicitudes de sincronización de recursos existentes que no especifican vistas de tiendas ocultas siguen funcionando sin cambios.

## Versión 1.4.4

_30 de julio de 2026_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Nuevo problema](../assets/new.svg) Ahora, los comerciantes pueden ocultar vistas específicas de tiendas para un recurso de AEM. Cuando los AEM Assets marcan una imagen como oculta para una o varias vistas de tiendas, Commerce excluye esa imagen de la tienda en esas vistas de tiendas. La galería multimedia de productos de administración ahora incluye un campo **[!UICONTROL Store View Visibility]** que muestra qué vistas de tienda ocultan la imagen. <!-- Issue ACAP-1308 -->

![Se ha corregido un problema](../assets/fix.svg) que hacía que el paquete de integración de Page Builder necesitara incorrectamente el paquete `magento/module-page-builder`, lo que impedía que el paquete se instalara de forma independiente.

## Versión 1.4.2

_10 de julio de 2026_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Se ha corregido un problema](../assets/fix.svg) por el que los atributos de función de recursos (imagen, imagen pequeña, miniatura e imagen de muestra) podían acumular valores vacíos en el nivel de vista de tienda, lo que provocaba que las imágenes aparecieran sin aparecer en las vistas de tienda no predeterminadas. Ahora, estos atributos son de ámbito global y las filas vacías existentes de la vista de tienda se eliminan para que las imágenes hereden correctamente de la vista de tienda predeterminada. <!-- Issue ACCS-1401 -->

## Versión 1.4.1

_15 de junio de 2026_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Se ha corregido un problema](../assets/fix.svg) en el que el encabezado de sección **[!UICONTROL OBSERVABILITY]** no aparecía en el menú Administrador **[!UICONTROL System]** cuando la integración de AEM Assets estaba habilitada, lo que dejaba el vínculo **[!UICONTROL Subscription List]** sin encabezado. <!-- Issue ACAP-1302 -->

![Se ha corregido un problema](../assets/fix.svg) que causaba que al guardar la configuración de la integración de AEM Assets se mostrara una advertencia de PHP sin procesar en lugar de un mensaje claro en las instancias en las que la API de apertura de Dynamic Media no estaba habilitada. Ahora aparece un mensaje de error claro y genérico. <!-- ACAP-1298 -->

## Versión 1.4.0

_12 de junio de 2026_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Nuevo problema](../assets/new.svg)<!-- Issue ACAP-1101 -->: se mejoró la estabilidad general y el rendimiento del procesamiento de eventos mediante llamadas de actualización de recursos por lotes.

## Versión 1.3.7

_2 de junio de 2026_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Nuevo problema](../assets/new.svg)<!-- Issue ACAP-1246 -->: el administrador de Commerce incluye una lista [!UICONTROL Sync Status] centrada en los recursos para buscar, filtrar, ordenar y revisar los AEM Assets sincronizados por atributos de recursos en lugar de por asociaciones de productos. Ver [Ver estado de sincronización de AEM Assets](get-started/sync-status.md){target=_blank}.

## Versión 1.3.6

_14 de mayo de 2026_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Nuevo problema](../assets/new.svg)<!-- Issue ACAP-1268 -->: ahora, cuando las imágenes o los recursos se importan desde AEM a una galería multimedia de productos de Commerce, el texto alternativo se transfiere como parte de la sincronización. Se puede definir texto alternativo por vista de tienda en los AEM Assets. Ver [texto alternativo localizado en los metadatos de los AEM Assets](metadata.md#localized-alt-text-in-aem-assets-metadata){target=_blank}.

## Versión 1.3.5

_1 de abril de 2026_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Se ha corregido un problema](../assets/fix.svg)<!-- Issue ACAP-1223 -->. Se ha corregido un problema por el que aparecían conjuntos duplicados de funciones de imagen de producto en el Administrador de productos configurables.

![Se ha corregido un problema](../assets/fix.svg)<!-- Issue CCSAAS-4769 --> que causaba una infracción de restricción de integridad en `UpdateAssetImageRolesDataPatch` durante las actualizaciones o los parches de datos.

## Versión 1.3.4

_11 de marzo de 2026_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Nuevo problema](../assets/new.svg)<!-- Issue PAY-1041 --> agregó compatibilidad con Adobe Commerce 2.4.9-beta1 y PHP 8.5.

![Nuevo problema](../assets/new.svg)<!-- Issue ACCS-169 --> Los campos **[!UICONTROL Program ID]**, **[!UICONTROL Environment ID]** y [**[!UICONTROL Domain mapping]**](https://experienceleague.adobe.com/es/docs/experience-manager-cloud-service/content/implementing/using-cloud-manager/domain-mappings/add-domain-mapping){target=_blank} ahora se rellenan automáticamente como desplegables según la [sesión de IMS del usuario](https://experienceleague.adobe.com/es/docs/commerce/aem-assets-integration/get-started/permissions#user-permissions-and-ims){target=_blank}.

## Versión 1.2.14

_13 de febrero de 2026_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Se ha corregido un problema](../assets/fix.svg)<!-- Issue ACCS-171 -->. Se ha corregido un problema [coincidente personalizado](https://experienceleague.adobe.com/es/docs/commerce/aem-assets-integration/synchronize/custom-match) por el que el menú desplegable de acciones de tiempo de ejecución mostraba datos de espacio de trabajo sin guardar tras la recarga de la página.

## Versión 1.2.13

_10 de febrero de 2026_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Nuevo problema](../assets/new.svg)<!-- Issue ACCS-171 --> agregó un campo **[!UICONTROL Adobe I/O Workspace Configuration]** que simplifica la configuración de [coincidencia personalizada](https://experienceleague.adobe.com/es/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank}. Los comerciantes ahora pueden cargar su archivo App Builder `workspace.json` para rellenar automáticamente las credenciales de OAuth y los extremos de las acciones de tiempo de ejecución.

## Versión 1.2.12

_29 de enero de 2026_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Se ha corregido un problema](../assets/fix.svg)<!-- Issue ACAP-1206 --> por el que los valores de `no_selection` obsoletos en los atributos personalizados para los roles de recurso no se eliminaban durante la sincronización de recursos, lo que provocaba que algunas imágenes no se mostraran correctamente en Edge Delivery Services.

## Versión 1.2.11

_15 de enero de 2026_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Se ha corregido un problema](../assets/fix.svg)<!-- Issue ACAP-1180 --> que mejoraba la página de edición del producto al ocultar el tamaño de archivo y las dimensiones de los recursos de AEM, ya que CDN los optimiza dinámicamente. Ahora, las páginas se preprocesan correctamente cuando la integración de AEM Assets está habilitada.

## Versión 1.2.10

_12 de enero de 2026_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Se ha corregido un problema](../assets/fix.svg)<!-- Issue ACAP-1178 --> que impedía actualizar los atributos personalizados del producto mediante la API de REST cuando el producto tenía una imagen y la integración de AEM Assets estaba habilitada. Ahora, los atributos personalizados del producto se actualizan correctamente mediante la API de REST.

![Se ha corregido un problema](../assets/fix.svg)<!-- Issue ACAP-1172 --> que impedía que las imágenes ocultas de los productos se mostraran como ocultas en la interfaz de usuario de administración de la página de edición del producto. Ahora, el estado de visibilidad de la imagen se muestra correctamente.

![Se ha corregido un problema](../assets/fix.svg)<!-- Issue ACAP-1170 --> que impedía sincronizar las imágenes de productos de los AEM Assets con Adobe Commerce debido a un error de deserialización. Ahora, todos los atributos de imagen (`image`, `small_image` y `swatch_image`) se sincronizan correctamente.

## Versión 1.2.7

_6 de noviembre de 2025_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Se ha corregido un problema](../assets/fix.svg)<!-- Issue ACAP-1169 --> que causaba que las imágenes en miniatura del producto se mostraran de forma incoherente tras habilitar la integración de AEM Assets en las páginas **Minicarrito**, **Carro** y **Cierre de compra**. Ahora, las imágenes de producto se representan de forma coherente en todas las páginas, incluso después de actualizar la página.

## Versión 1.2.6

_24 de octubre de 2025_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Se ha solucionado un problema](../assets/fix.svg)<!-- Issue ACAP-1163 --> que resolvía un problema por el que las solicitudes consecutivas de actualización masiva de productos podían dejar atascado el indicador de seguimiento de estado, lo que impedía que las actualizaciones posteriores se procesaran correctamente. Ahora, el estado se restablece incluso si se produce un error.

## Versión 1.2.5

_22 de octubre de 2025_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Se ha corregido un problema](../assets/fix.svg)<!-- Issue ACAP-1161 --> que causaba que al actualizar la posición de una asignación de imagen existente en el administrador de Adobe Commerce se produjera un error de tipo PHP.

## Versión 1.2.4

_17 de octubre de 2025_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Se ha corregido un problema](../assets/fix.svg)<!-- Issue ACAP-1155 --> que mejoraba la estabilidad general de los atributos personalizados. Los atributos personalizados ahora se actualizan correctamente al utilizar API asincrónicas.

![Se ha corregido un problema](../assets/fix.svg)<!-- Issue ACAP-1074 --> Ahora, la [sincronización de productos y recursos](https://experienceleague.adobe.com/es/docs/commerce-admin/stores-sales/site-store/store-urls#configure-the-base-url){target=_blank} no falla cuando se define una dirección URL de vínculo base.

## Versión 1.2.3

_2 de octubre de 2025_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Se ha corregido un problema](../assets/fix.svg)<!-- Issue ACAP-1135 --> que provocaba que se actualizaran los atributos del producto. Los atributos del producto ahora se actualizan según lo esperado y, cuando falla la actualización, se devuelve un error correspondiente en lugar de una respuesta 200.

## Versión 1.2.2

_18 de septiembre de 2025_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Se corrigió un problema](../assets/fix.svg)<!-- Issue ACAP-1110 -->: se mejoró la estabilidad general de la imagen en las páginas de minicarrito, carrito y cierre de compra. Las imágenes de estas páginas ahora se cargan correctamente.

## Versión 1.2.0

_7 de agosto de 2025_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Nuevo problema](../assets/new.svg)<!-- Issue ACAP-1018 --> Ahora, los comerciantes pueden elegir el origen de los recursos de medios e imágenes seleccionando un [Propietario de visualización](https://experienceleague.adobe.com/es/docs/commerce/aem-assets-integration/get-started/setup-synchronization){target=_blank} al configurar la integración de Assets desde el Administrador.

![Nuevo problema](../assets/new.svg)<!-- Issue ACAP-1078 --> actualizó los extremos [coincidencia automática personalizada](https://experienceleague.adobe.com/es/docs/commerce/aem-assets-integration/synchronize/custom-match){target=_blank} con un nuevo atributo `asset_matches`. Este cambio le permite implementar su propia lógica de coincidencia para devolver todos los recursos asociados con un `productSku` específico.

## Versión 1.1.2

_11 de junio de 2025_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Nuevo problema](../assets/new.svg)<!-- Issue ACAP-1041 --> agregó compatibilidad con Adobe Commerce 2.4.8 y PHP 8.4.

## Versión 1.1.0

_23 de abril de 2025_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Nuevo problema](../assets/new.svg)<!-- Issue ACAP-955 --> Ahora se puede usar una [URL de dominio personalizado](https://experienceleague.adobe.com/es/docs/commerce/aem-assets-integration/get-started/setup-synchronization#optional-configure-the-custom-domain-url) en lugar de la URL de envío de AEM. Si un comerciante establece un **nombre de dominio personalizado** en su panel de AEM, es necesario agregar esta **URL de dominio personalizado** en Commerce.

![Se corrigió un problema](../assets/fix.svg)<!-- Issue ACAP-987 --> Se mejoraron los registros generales de los procesos de sincronización de AEM Assets.

## Versión 1.0.22

_12 de marzo de 2025_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Nuevo problema](../assets/new.svg)<!-- Issue ACAP-xx --> Ahora, el selector de Assets requiere el [ID de cliente IMS del selector de Assets](https://experienceleague.adobe.com/es/docs/commerce/aem-assets-integration/get-started/setup-synchronization) para habilitar la asignación de imágenes de AEM Assets con categorías de productos y contenido generado por Page Builder.

## Versión 1.0.20

_11 de febrero de 2025_

[!BADGE Compatible]{type=Informative tooltip="Admitido"} con Adobe Commerce versión 2.4.5 y versiones posteriores.

![Nuevo](../assets/new.svg)<!-- Issue ACAP-xx --> lanzamiento de disponibilidad general.

---
title: '[!DNL Adobe Commerce as a Cloud Service] notas de la versión'
description: Obtenga información sobre las últimas funciones y mejoras de [!DNL Adobe Commerce as a Cloud Service].
feature-set: Commerce
feature: App Builder, GraphQL, Integration, Saas
role: Admin, Developer, User, Leader
level: Beginner
badgeSaas: label="Solo SaaS" type="Positive" url="https://experienceleague.adobe.com/es/docs/commerce/user-guides/product-solutions" tooltip="Solo se aplica a los proyectos de Adobe Commerce as a Cloud Service y Adobe Commerce Optimizer (infraestructura de SaaS administrada por Adobe)."
exl-id: cf06dec6-8d6b-413e-9977-df88373c188e
nudge: true
autotag-review: '2026-06-18T16:04:15.842Z'
last-update: 2026-08-07T00:00:00.000Z
TQID: 'https://experienceleague.adobe.com/MmwdYWe5Et9m0BvtrVYNK2jiJ3fZBnUe2K6xMdIbMUk'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: c1256247-af4b-46d8-9dca-0c654ecfa157
    internal-label: Order Management System
  - id: d1e21356-0064-4f48-9089-16e3f0dbd2a6
    internal-label: Storefront
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: cc04bd17-78d5-5120-8c3d-1b8a57e49280
    internal-label: Integration
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
  - id: cc250cf1-34eb-4863-80d0-d170d45ea067
    internal-label: Developer tools
  - id: c32adafa-ed01-4b31-997e-2413013911b0
    internal-label: Integrations
subfeature_v2:
  - id: adedf3b3-e153-47a3-ae73-b5d65067b544
    internal-label: Build system
  - id: a743e5dc-8f37-4b5d-a848-03c32ca30598
    internal-label: App Builder
  - id: e396cff5-f586-484c-89f0-7f1da3308f92
    internal-label: GraphQL
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
  - id: eb30f47f-d87a-400f-8f78-63ce7979ff56
    internal-label: Machine learning
source-git-commit: b0a506bd392994328eb77988beb49add93df482c
workflow-type: tm+mt
source-wordcount: '12686'
ht-degree: 0%
---
# Notas de la versión

Las siguientes notas de la versión contienen actualizaciones de [!DNL Adobe Commerce as a Cloud Service].

>[!NOTE]
>
>Si utiliza Adobe Commerce local o Adobe Commerce en infraestructura en la nube, consulte las [notas de la versión de Adobe Commerce](https://experienceleague.adobe.com/es/docs/commerce-operations/release/notes/overview).

## Cambios en la IU de administración

El administrador de [!DNL Adobe Commerce as a Cloud Service] ahora funciona como los demás productos de Adobe que ya utiliza, con la misma navegación superior, conmutador de productos y conmutador de organización. Inicie sesión una vez para moverse sin problemas entre los productos y las instancias de Commerce, sin inicios de sesión independientes para Commerce Cloud Manager y cada una de ellas. Un cambiador de instancias y la navegación de Commerce en la que se pueden realizar búsquedas le ayudan a llegar a donde necesita ir más rápido.

Cada experiencia de administrador tiene su propia URL. Los vínculos de instancia en Commerce Cloud Manager abren la nueva experiencia de administración de Commerce de forma predeterminada con **[!UICONTROL Admin URL (Unified Shell UI)]**. La IU clásica sigue siendo compatible, por lo que puede seguir utilizando flujos de trabajo familiares mientras se adapta a la nueva experiencia. Para usar la IU clásica, abra el panel de detalles de la instancia y seleccione **[!UICONTROL Admin URL (Classic UI)]**. Las URL de administrador y los marcadores existentes siguen abriendo la IU clásica.

Obtenga más información en [Administrador de Commerce en la experiencia unificada de Adobe](https://experienceleague.adobe.com/es/docs/commerce-admin/start/admin/admin-unified-experience).

## Enero de 2027: #1 de la versión {#latest}

[!BADGE espacio aislado]{type=Caution tooltip="Actualmente, los elementos enumerados solo están disponibles en entornos de espacio aislado. Adobe hace que las nuevas versiones estén disponibles primero en entornos limitados para proporcionar tiempo a las pruebas de los próximos cambios antes de que el lanzamiento esté disponible en los entornos de producción."}

<!-- [!BADGE Production]{type=Neutral tooltip="The items listed are currently available in Production environments."} -->

Los siguientes elementos se lanzaron a los entornos de espacio aislado el 5 de enero de 2027.

>[!BEGINSHADEBOX]


### Añada sus propias claves públicas para las vistas de catálogo privado

La nueva página **[!UICONTROL Public Access Keys]** le permite agregar su propia clave pública y asignarla a una vista de catálogo, de modo que puede utilizar un par de claves RSA que genere y administre fuera de Commerce para acceder a [vistas de catálogo privado](https://experienceleague.adobe.com/es/docs/commerce/optimizer/setup/restricted-access-keys). <!-- COMOPT-2946 -->

### Permitir productos sin existencias en listas de deseos

La nueva configuración de **[!UICONTROL Allow Out-of-Stock Products in Wish Lists]** permite que los compradores guarden los productos sin existencias en sus listas de deseos sin mostrar los productos sin existencias en ninguna otra parte de la tienda. <!-- ACCS-2409 -->

Para habilitar esta configuración, vaya a [!UICONTROL Stores] > [!UICONTROL Settings] > [!UICONTROL Configuration] > [!UICONTROL Customers] > [!UICONTROL Wish List] > [!UICONTROL General Options] y establezca **[!UICONTROL Allow Out-of-Stock Products in Wish Lists]** en **Sí**.

### Cancelar los elementos de pedido seleccionados de la tienda

La nueva mutación de GraphQL `cancelOrderItems` permite que los clientes que iniciaron sesión cancelen los elementos seleccionados en sus propios pedidos: <!-- ACCS-2447 -->

Esta mutación requiere que habilites [la cancelación del pedido](https://experienceleague.adobe.com/es/docs/commerce-admin/stores-sales/shopper-tools/cancel-allow) para la tienda.

### Crear facturas sin pagar y registrar pagos externos

Ahora puede crear una factura con el estado **Pendiente** sin capturar el pago y, a continuación, registrar el pago después de cobrarlo fuera de Commerce. <!-- ACCS-2227 -->

* Para crear una factura sin pagar, establezca `deferred_payment` en `true` en una solicitud `POST /V1/order/:orderId/invoice`. Esta configuración anula `capture: true`.

  ```json
  {
    "capture": true,
    "arguments": {
      "extension_attributes": {
        "deferred_payment": true
      }
    }
  }
  ```

* Una vez cobrado el pago, envíe una solicitud de `POST /V1/invoices/:invoiceId/capture` sin un importe. Commerce registra el pago del importe total de la factura y actualiza la factura, el pedido y los totales de pago sin ponerse en contacto con un proveedor de pagos.

### Identificación del usuario administrador en eventos de pedido

Las suscripciones a eventos ahora pueden incluir el nombre de usuario y el correo electrónico del usuario administrador que realizó un cambio. Use `context_admin_user.get_username` y `context_admin_user.get_email` como [orígenes de campo de contexto](https://developer.adobe.com/commerce/extensibility/events/context-fields), por ejemplo, en `observer.sales_order_save_after` y `observer.sales_order_status_history_save_after` suscripciones. <!-- ACCS-1889 -->

### Recuperar cadenas de edición de pedidos a través de GraphQL

La consulta de GraphQL `customer.order_chains` devuelve las cadenas de edición de pedidos de un cliente. Una cadena es un pedido original y cada pedido editado a partir de él. <!-- ACCS-2226 -->

`OrderChain` contiene lo siguiente:

* `anchor_number`, `order_count` y `order_numbers` identifican el pedido original y enumeran los pedidos de la cadena.
* `items` consolida los artículos de línea en todos los pedidos de la cadena, con las cantidades solicitadas, facturadas, enviadas y reembolsadas. <!-- ACCS-2248 -->
* `current_order_number` y `current_order` devuelven el pedido más reciente de la cadena, `original_order` devuelve el pedido original y `orders` devuelve todos los pedidos de la cadena, primero los más antiguos. <!-- ACCS-2318 -->
* `totals` devuelve los totales de ventas agregados en todos los pedidos de la cadena. <!-- ACCS-2226 -->

Para los usuarios de la empresa B2B, `order_chains` y `chain_totals` siguen las mismas reglas de visibilidad de pedidos de la empresa que la consulta `customer.orders`. <!-- ACCS-2318, ACCS-2362 -->

>[!IMPORTANT]
>
>Esta función está desactivada de forma predeterminada. Para habilitarlo, póngase en contacto con el administrador de satisfacción del cliente de Adobe Commerce o cree un ticket de asistencia.

### Guardar el otro motivo de retorno mediante REST

Los extremos REST `POST /V1/returns` y `PUT /V1/returns/:id` ahora aceptan y devuelven `reason_other` en los elementos devueltos. Este campo almacena el texto que explica la devolución cuando el motivo del elemento es **Otro**. <!-- ACCS-2348 -->

### Envíe a los compradores a la página de inicio de sesión correcta desde los agentes de IA

Ahora, [!DNL Commerce Shopper MCP Server] recibe la dirección URL de inicio de sesión de todas las vistas de tiendas, por lo que los agentes de IA envían a los compradores a la página de inicio de sesión del sitio web donde exista su cuenta. Ver [Configurar la configuración de la tienda](/help/shopper-mcp/authentication.md#storefront-settings). <!-- AGENTCOM-2780 -->

### Definir cantidades definidas por el usuario para las opciones de casilla de verificación y paquete multiselección

En [!DNL Commerce Admin], ahora puede seleccionar **[!UICONTROL User Defined]** para las selecciones en **[!UICONTROL Checkbox]** y **[!UICONTROL Multiple Select]** opciones de paquete. Los compradores pueden establecer la cantidad de cada producto seleccionado cuando agreguen el paquete al carro de compras con la mutación de GraphQL `addProductsToCart`. <!-- ACCS-2500 -->

>[!IMPORTANT]
>
>Esta función está desactivada de forma predeterminada. Para habilitarlo, póngase en contacto con el administrador de satisfacción del cliente de Adobe Commerce o cree un ticket de asistencia.

### Mostrar atributos personalizados de nota de crédito en las cuadrículas de administración

las aplicaciones de [!DNL Admin UI SDK] ahora pueden usar [columnas de cuadrícula de atributos personalizados de nota de crédito](https://developer.adobe.com/commerce/extensibility/admin-ui-sdk/extension-points/v2/credit-memo/custom-attribute-grid-columns) para mostrar atributos personalizados de nota de crédito en la cuadrícula de nota de crédito. <!-- ACCS-2157 -->

El filtrado de estas columnas requiere un filtro de atributos personalizado de nota de crédito, que está desactivado de forma predeterminada. Para habilitarlo, póngase en contacto con el administrador de satisfacción del cliente de Adobe Commerce o cree un ticket de asistencia.

### Suscribirse a los eventos de suscripción al boletín informativo

Ahora puede suscribirse al evento `observer.newsletter_subscriber_save_after` para recibir los cambios del suscriptor del boletín informativo. La carga útil de evento incluye `subscriber_id`, `store_id`, `customer_id`, `subscriber_email`, `subscriber_status` y `change_status_at`. <!-- ACCS-2186 -->

Los valores confidenciales en cargas útiles de eventos, como contraseñas y tokens, están [enmascarados](https://developer.adobe.com/commerce/extensibility/events/module-development#mask-sensitive-data-in-event-payloads) de la misma manera que en [!DNL Adobe Commerce] en la infraestructura en la nube y en línea.

### Cambiar la divisa del carro de compras para pedidos de administradores

El nuevo extremo REST de administrador `PUT /V1/carts/:cartId/currency` cambia un carro a otra moneda permitida para su almacén, como el selector de moneda de la página Administrador **[!UICONTROL Create New Order]**. <!-- ACCS-2316 -->

```json
{
  "currencyCode": "EUR"
}
```

### Actualizar atributos personalizados de elemento de pedido

El nuevo extremo REST `POST /V1/orders/items/:itemId/customAttributes` agrega, actualiza o quita atributos personalizados en un elemento de pedido existente. <!-- ACCS-2304 -->

* Envíe los atributos en una matriz `customAttributes`. Los atributos coinciden con `attribute_code`, y se conservan los atributos que no están en la solicitud.
* Envíe un valor vacío para eliminar un atributo.

### Mejoras y correcciones de errores

En esta versión se incluyen las siguientes mejoras, optimizaciones y correcciones de errores seleccionadas:

* El tipo de GraphQL `ProductReview` ahora incluye `product_sku`, `product_name` y `product_url_key`. <!-- ACCS-2291 -->

* Las mutaciones de GraphQL `subscribeProductAlertStock` y `subscribeProductAlertPrice` ahora devuelven un error cuando se deshabilitan las alertas de precio o de volver a estar en stock para la tienda. <!-- ACCS-2450 -->

* Se mejoró el rendimiento de las consultas de pedidos de GraphQL, como `customer.orders` y `guestOrder`, que devuelven muchos pedidos o elementos. <!-- ACCS-2531 -->

* Se ha corregido un problema con el guardado de nombres de sitios web, tiendas y vistas de tiendas que contenían caracteres especiales. <!-- ACCS-2558 -->

* La adición de un producto a un carro de compras a través de la API de REST ahora falla cuando el producto no está asignado a ningún sitio web.

* Se ha corregido un problema por el cual al cambiar la categoría raíz de una tienda se producía un error. <!-- PR #2196 (no ticket) -->

* Se ha corregido un problema en el cual se producía un error al guardar un paquete de productos con muchas opciones y selecciones. <!-- ACCS-2553 -->

* Se ha corregido un problema en el cual al eliminar un producto configurable, los carros de compras podían quedar con elementos ocultos y cantidades y totales incorrectos, lo que bloqueaba el cierre de compra. <!-- ACCS-2585, AC-20513 -->

* Se ha mejorado la eliminación de un producto que está en comillas negociables. <!-- ACCS-2585, AC-20514 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Diciembre de 2026: #2 de la versión

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Producción]{type=Neutral tooltip="Los elementos enumerados están disponibles actualmente en entornos de producción."}

Los siguientes elementos se lanzaron a los entornos de producción el 8 de diciembre de 2026.

>[!BEGINSHADEBOX]

### Adjuntar archivos PDF a correos electrónicos personalizados

El extremo REST [`POST /V1/custom-email/send`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email#attach-files-to-an-email) ahora acepta una matriz `attachments` opcional, que le permite enviar archivos, como una etiqueta de retorno, con un correo electrónico. <!-- ACCS-2224 -->

1. Cargue el archivo con los [extremos de carga prefirmados](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads), estableciendo `mediaResourceType` en `CUSTOM_EMAIL_ATTACHMENT`.
1. Envíe el `key` devuelto por la carga en la matriz `attachments`, con un `filename` opcional para mostrar al destinatario.

### Cancelar los elementos de pedido seleccionados

El nuevo extremo REST [`POST /V1/orders/:orderId/cancel-items`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management#cancel-selected-order-items) cancela los elementos de pedido seleccionados sin afectar al resto del pedido. <!-- ACCS-2379, ACCS-2380 -->

La cancelación de los artículos seleccionados no anula los pagos ni los déclencheur de los webhooks de cancelación de pedidos completos.

### Identificar elementos de carro de compras no guardados en webhooks

Los webhooks [recopiladores de totales](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/totals-collector-development-considerations#identify-cart-items) y [recaudaciones de impuestos](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/tax-use-cases#identify-cart-items) que están fuera de proceso ahora usan las claves de la línea de carrito agregadas en [Webhooks de Adobe Commerce 1.23.0](https://developer.adobe.com/commerce/extensibility/webhooks/release-notes), para que las aplicaciones puedan trabajar con los elementos del carrito antes de guardarlos:

* Las cargas totales del webhook de coleccionista (descuentos, tarifas personalizadas y precios de artículos) incluyen `line_key` y `parent_line_key` de cada artículo del carro de compras.
* Las líneas de producto en `oopQuote.items` de la carga útil del gancho web de recaudación de impuestos incluyen `line_key` del elemento de carro de compras coincidente. <!-- CEXT-7102, ACCS-2275 -->
* En las respuestas de precio de artículo y descuento, haga referencia a un artículo sin guardar por su `line_key`. Use `line_key` en lugar de `item_id` en una entrada de `price_updates` o claves de línea de lista en `discount_item_id_array`.
* Los elementos del carro de compras en las cargas del gancho web de recopilador de totales fuera de proceso ahora incluyen `is_virtual`, lo que incluye elementos que no se guardan. <!-- ACCS-2383 -->

### Marcar tarifas de envío como no disponibles

Una respuesta de gancho web `plugin.magento.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` ahora puede incluir `error_message` para una tarifa. La tienda muestra el transportista con el mensaje y `available: false`. Las demás tarifas del transportista siguen estando disponibles. Para ocultar una tarifa sin mensaje, siga usando `remove: true`. <!-- ACCS-2359 -->

### Reembolso de pagos fuera de proceso en línea

Los métodos de pago fuera de proceso ahora pueden mostrar el botón **[!UICONTROL Refund Online]** al crear una nota de abono a partir de una factura. Para mostrarlo para un método de pago, agregue `{"key": "allow_online_refunds", "value": "true"}` al `custom_config` del método de pago. <!-- ACCS-2200 -->

El nuevo enlace web sincrónico `plugin.magento.out_of_process_payment_methods.api.refund_request.execute` envía los detalles del reembolso a su aplicación de pago antes de que Commerce guarde la nota de crédito, incluso si el reembolso está en línea o sin conexión. Su aplicación puede rechazar el reembolso o devolver un `comment` que Commerce agregue al abono como comentario interno. Ver [reembolsos de pagos fuera de proceso](https://developer.adobe.com/commerce/extensibility/webhooks/use-cases/oope-refunds).

### Recuperar productos comparados para la creación de pedidos de administración

Los nuevos [extremos REST de administrador](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/customer-compare-lists) devuelven los productos comparados de un cliente, por lo que una página Crear pedido personalizada creada con [!DNL Admin UI SDK] puede agregarlos al carro de compras.

* `GET /V1/customers/:customerId/compare-list/items` devuelve los productos de la lista de comparación del cliente. <!-- ACCS-2331 -->

* `GET /V1/customers/:customerId/recently-compared/items` devuelve los productos comparados recientemente por el cliente. <!-- ACCS-2332 -->

Las mutaciones de GraphQL `createCompareList`, `addProductsToCompareList` y `assignCompareListToCustomer` ahora registran productos comparados recientemente para clientes que iniciaron sesión, por lo que estos productos también aparecen en Orden de creación de administración. <!-- ACCS-2333 -->

Esta característica requiere que [habilite informes](https://experienceleague.adobe.com/es/docs/commerce-admin/config/general/reports). Vaya a [!UICONTROL Stores] > [!UICONTROL Configuration] > [!UICONTROL General] > [!UICONTROL Reports] > [!UICONTROL General Options] y compruebe la siguiente configuración:

* Establecer **[!UICONTROL Enable Reports]** en **[!UICONTROL Yes]**
* Establecer **[!UICONTROL Enable "Add Product To Compare List" Report]** en **[!UICONTROL Yes]**

### Establecer fechas de caducidad para cupones individuales

Las reglas de precios del carro de compras que usan un cupón específico ahora pueden establecer una [fecha de caducidad para cada código de cupón](https://experienceleague.adobe.com/es/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-coupon#coupon-expiration-dates). <!-- CCSAAS-5883 -->

Para usar fechas de caducidad de cupones, active **[!UICONTROL Use individual coupon expiration dates]** en la regla de precios del carro de compras. Esta opción está disponible para [!UICONTROL Specific Coupon] reglas que no generan automáticamente códigos de cupones.

### Mejoras y correcciones de errores

En esta versión se incluyen las siguientes mejoras, optimizaciones y correcciones de errores seleccionadas:

* La API de REST Dirección de la compañía ahora devuelve `is_default` en `GET` respuestas y lo acepta cuando crea o actualiza una dirección. <!-- USF-4552 -->

* La mutación de GraphQL `addProductsToRequisitionList` ahora confirma que la lista de solicitudes pertenece al cliente antes de agregar productos. <!-- CCSAAS-5854 -->

* Se ha corregido un problema en el cual la API de REST de la empresa B2B truncaba los nombres de las empresas y las direcciones de las calles al devolver una respuesta correcta. Los nombres de empresa ahora admiten hasta 255 caracteres. <!-- CCSAAS-5581 -->

* Se ha corregido un problema por el cual al mover una categoría a través de la API de REST se devolvía correcto, pero no colocaba la categoría en la posición correcta. <!-- ACCS-2203 -->

* Se ha corregido un problema por el cual los errores de validación de direcciones, incluidos los errores devueltos por los webhooks de validación de direcciones, se sustituían por un mensaje genérico &quot;La dirección no se ha podido guardar&quot;. <!-- CEXT-7068 -->

* Se ha corregido un problema en el cual `company.addresses.items.custom_attributes` devolvía una matriz vacía en las respuestas de GraphQL. <!-- USF-4541 -->

* Se ha corregido un problema en el cual la función Usuario predeterminado para compañías recién creadas no incluía permiso para ver las direcciones de las compañías. <!-- USF-4556 -->

* Se ha corregido un problema por el cual los clientes no podían iniciar sesión después de que un usuario administrador finalizara una sesión de compra asistida por el vendedor. <!-- USF-4160 -->

* Se corrigió un problema en el cual los vínculos de producto en los correos electrónicos de alerta de precio y back-in-stock podían usar la dirección URL incorrecta. <!-- ACCS-2347 -->

* Se corrigió un problema en el cual la edición o eliminación de un webhook en [!DNL Commerce Admin] podría fallar. <!-- CEXT-6965 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Diciembre de 2026: #1 de la versión

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Producción]{type=Neutral tooltip="Los elementos enumerados están disponibles actualmente en entornos de producción."}

Los siguientes elementos se lanzaron a los entornos de producción el 2 de diciembre de 2026.

>[!BEGINSHADEBOX]

### Envío de copias de correos electrónicos personalizados

El extremo REST [`POST /V1/custom-email/send`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) ahora acepta matrices `ccEmails` y `bccEmails` opcionales para enviar copias de un correo electrónico a destinatarios adicionales. <!-- ACCS-2225 -->

### Nominar orígenes de inventario mediante REST

Los siguientes nuevos extremos REST de administrador proporcionan [nominación de origen](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/inventory-source-nomination) y características de disponibilidad: <!-- ACCS-1884 -->

* `GET /V1/carts/:cartId/nominated-sources` y `PUT /V1/carts/:cartId/nominated-sources` leen y establecen el origen de inventario designado para cada elemento del carro de compras.
* `GET /V1/inventory/source-availability` devuelve la disponibilidad por origen de una tienda.
* `GET /V1/inventory/stock-availability` devuelve la cantidad vendible en el nivel de stock de una tienda.

### Restablecer precios de artículos del carrito personalizado

Ahora puedes quitar un [precio personalizado](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/cart-custom-price) de un artículo del carro de compras sin eliminar ni volver a agregar el artículo. Establezca el atributo de extensión `reset_custom_price` en `true` en una solicitud `PUT /V1/carts/:cartId/items/:itemId`. <!-- ACCS-2189 -->

```json
{
  "cartItem": {
    "item_id": 8,
    "quote_id": "17",
    "sku": "hat",
    "qty": 1,
    "extension_attributes": { "reset_custom_price": true }
  }
}
```

### Excluir artículos del carro de compras de descuentos

Ahora puede excluir elementos individuales del carro de compras de los descuentos de la regla de precios del carro de compras estableciendo el atributo de extensión `apply_discounts` en `false` en `POST /V1/carts/:quoteId/items` y `PUT /V1/carts/:cartId/items/:itemId` solicitudes. <!-- ACCS-2190 -->

### Recuperar listas de deseos del cliente

Los siguientes nuevos extremos REST le permiten recuperar [listas de deseos del cliente](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/customer-wishlists): <!-- ACCS-2330 -->

* `GET /V1/customers/:customerId/wishlists` devuelve las listas de deseos del cliente.
* `GET /V1/customers/:customerId/wishlists/:wishlistId/items` devuelve los elementos en una lista de artículos deseados con las opciones de productos guardadas.

### Tasas de impuestos

Las tarifas personalizadas devueltas por el webhook `plugin.magento.out_of_process_totals_collector.api.get_total_modifications.custom_fees` ahora se envían al webhook `plugin.magento.out_of_process_tax_management.api.oop_tax_collection.collect_taxes` como elementos con el código `oope_custom_fee_<fee code>`, con fines fiscales. <!-- ACCS-2274 -->

### Buscar eventos y webhooks en Admin

Las páginas **[!UICONTROL Events List]** ([!UICONTROL System] > [!UICONTROL Events] > [!UICONTROL Events List]) y **[!UICONTROL Webhooks List]** ([!UICONTROL System] > [!UICONTROL Webhooks] > [!UICONTROL Webhooks List]) de [!DNL Commerce Admin] tienen un diseño rediseñado en el que se pueden realizar búsquedas. Puede buscar por nombre de módulo, evento o webhook, seleccionar un elemento para ver su esquema de carga útil (nombres de campo y tipos) en un panel junto a la lista y copiar el esquema como JSON. <!-- CEXT-6999 -->

### Aplicar la configuración de la libreta de direcciones de la empresa durante el registro en tienda

La mutación de GraphQL [`createCompany` &#x200B;](https://developer.adobe.com/commerce/webapi/graphql/schema/b2b/company/mutations/create#create-a-company-with-address-book-settings) ahora acepta una entrada `config` opcional que aplica la configuración de la libreta de direcciones de la compañía (`address_book_enabled` y `custom_shipping_address_enabled`) cuando se crea la compañía. <!-- USF-4527 -->

Esta opción está desactivada de forma predeterminada. Para habilitarlo, vaya a [!UICONTROL Stores] > [!UICONTROL Settings] > [!UICONTROL Configuration] > [!UICONTROL Customers] > [!UICONTROL Company Configuration] > [!UICONTROL General] y establezca **[!UICONTROL Allow Company Configuration on Storefront Registration]** en **Sí**. Este campo solo aparece cuando **[!UICONTROL Allow Company Registration from the Storefront]** está establecido en **Sí**.

### Mejoras y correcciones de errores

En esta versión se incluyen las siguientes mejoras, optimizaciones y correcciones de errores seleccionadas:

* Hay disponible una configuración opcional para reducir las llamadas repetidas al gancho web `collect_taxes`. Póngase en contacto con el administrador de satisfacción del cliente de Adobe Commerce para habilitarlo.

* La carga del gancho web `collect_taxes` ahora incluye `is_virtual` para cada artículo y `parent_code` para artículos secundarios de paquetes de precio dinámico. <!-- CEXT-7035, CEXT-7049 -->

* Se ha corregido un problema en el cual la mutación de GraphQL `addProductsToCart` podía devolver el precio original de los nuevos artículos en lugar de los precios de los artículos devueltos por el webhook. <!-- CEXT-7019 -->

* Se ha corregido un problema en el cual el webhook `plugin.magento.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` no eliminaba las tarifas proporcionadas por los transportistas de envío fuera de proceso. <!-- ACCS-2251 -->

* Se corrigió un problema en el cual los cambios realizados en el gancho web `observer.rma_save_before` no se guardaban a través de REST al utilizar atributos personalizados. <!-- CCSAAS-5728 -->

* Se ha corregido un problema en el cual el administrador devolvía un error 404 después de crear una cotización negociable. <!-- CCSAAS-5864 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Noviembre de 2026: #2 de la versión

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Producción]{type=Neutral tooltip="Los elementos enumerados están disponibles actualmente en entornos de producción."}

Los siguientes elementos se lanzaron a los entornos de producción el 18 de noviembre de 2026.

>[!BEGINSHADEBOX]

### Revisiones de productos

[Críticas de productos](https://experienceleague.adobe.com/es/docs/commerce-admin/marketing/merchandising/product-reviews/product-reviews) ya están disponibles para [!DNL Adobe Commerce as a Cloud Service]. <!-- ACCS-2277, ACCS-432 -->

Las revisiones de producto están deshabilitadas de forma predeterminada. Para habilitar las revisiones, vaya a [!UICONTROL Stores] > [!UICONTROL Configuration] > [!UICONTROL Catalog] > [!UICONTROL Catalog] > [!UICONTROL Product Reviews], desactive la casilla de verificación [!UICONTROL Use System Value] y establezca [!UICONTROL Enabled] en **Sí**.

Use la consulta de GraphQL [`reviews`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/reviews) para recuperar revisiones y la mutación [`createProductReview`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/mutations/create-review) para crear revisiones.

### Atributos personalizados

Esta versión presenta varias funciones nuevas de REST y GraphQL para administrar atributos personalizados:

* **Notas de crédito**
  * El extremo REST `GET /V1/creditmemos` ahora puede filtrar notas de crédito por valores de atributo personalizados. Utilice el nombre de campo `custom_attributes.<code>` en los criterios de búsqueda, como `searchCriteria[filter_groups][0][filters][0][field]=custom_attributes.is_appeasement`. <!-- ACCS-2158, ACCS-1915, ACCS-2159, ACCS-2221 -->

  >[!IMPORTANT]
  >
  >Esta función está desactivada de forma predeterminada. Para habilitarlo, póngase en contacto con el administrador de satisfacción del cliente de Adobe Commerce o cree un ticket de asistencia.

* **Pedidos**
  * El nuevo extremo REST `POST /V1/orders/:orderId/customAttributes` agrega o actualiza atributos personalizados en un orden existente. <!-- ACCS-2137 -->
* **Devuelve**
  * Las Autorizaciones de Devolución de Mercancías (RMA) ahora admiten atributos personalizados en la propia devolución, además de artículos devueltos. <!-- CEXT-6925 -->
    * Los extremos REST `/V1/returns` guardan y devuelven `custom_attributes` en el retorno.
    * El tipo de GraphQL `Return` incluye un campo `custom_attributes`.
  * Cuando una devolución tiene un atributo personalizado `return_address`, Commerce usa esa dirección en lugar de la dirección de devolución configurada. Puede establecer este atributo a través de los extremos REST `/V1/returns` o el webhook `observer.rma_save_before`. <!-- ACCS-2184 -->

### Mejoras y correcciones de errores

En esta versión se incluyen las siguientes mejoras, optimizaciones y correcciones de errores seleccionadas:

* Se corrigió un problema en el cual al guardar la configuración de la integración de [!DNL AEM Assets] a través del extremo REST `PUT /V1/system/config` no se sincronizaban las imágenes de producto. <!-- ACCS-2282 -->

* Se ha corregido un problema en el cual el selector de SKU de regalo en una regla de precio de carro de regalo gratuito no se abría cuando se habilitaban varios orígenes de inventario. <!-- ACCS-2208 -->

* Se ha corregido un problema en el cual los compradores B2B no podían devolver artículos enviados en la tienda cuando los productos se eliminaban del catálogo compartido de la empresa. <!-- ACCS-2283, AC-19727 -->

* Se ha corregido un problema en el cual los clientes recibían un correo electrónico adicional &quot;Se le ha vinculado a una compañía&quot;. <!-- ACCS-2292, ACCS-856 -->

* Las ofertas negociables y las plantillas de ofertas ahora incluyen un campo de GraphQL `created_by` que incluye el nombre del vendedor y el del comprador. <!-- USF-4511 -->

* Se ha corregido un problema en el cual el extremo REST `POST /V1/customers` devolvía un error 400. <!-- CCSAAS-5786 -->

* Al guardar un cliente, ya no se guardan las direcciones sin cambiar. <!-- CCSAAS-5599 -->

* Se corrigió un problema en el cual podían fallar los pedidos simultáneos del mismo producto con [!UICONTROL Manage Stock] desactivado. <!-- CCSAAS-5778, ACP2E-5457 -->

* Se ha corregido un problema en el cual el extremo REST `POST /V1/invoice/:invoiceId/refund` devolvía un error al reembolsar la cantidad facturada restante completa. <!-- CCSAAS-5794, AC-16056 -->

* Se mejoró el rendimiento del extremo REST `GET /V1/products`. <!-- CCSAAS-4664 -->

* Las importaciones de CSV de productos ahora admiten direcciones URL de imagen que no terminan con una extensión de nombre de archivo. <!-- CCSAAS-5605 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Noviembre de 2026: #1 de la versión

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Producción]{type=Neutral tooltip="Los elementos enumerados están disponibles actualmente en entornos de producción."}

Los siguientes elementos se lanzaron a los entornos de producción el 10 de noviembre de 2026.

>[!BEGINSHADEBOX]

### Aplicar atributos personalizados al agregar productos al carro de compras

Ahora puede aplicar atributos personalizados a los elementos del carro de compras con la mutación [`addProductsToCart`](https://developer.adobe.com/commerce/webapi/graphql/schema/cart/mutations/add-products) especificando una matriz de pares clave/valor en el campo `CartItemInput.custom_attributes`. <!-- ACCS-1980 -->

### Cambiar atributos de artículos de devolución

El nuevo `observer.rma_save_before` [webhook](https://developer.adobe.com/commerce/extensibility/webhooks/) le permite leer un resultado y sus elementos antes de guardar el resultado y, a continuación, modificar los valores de atributo. <!-- ACCS-2062 -->

* La carga útil incluye elementos devueltos cuando al guardar se crean o editan elementos, como cuando se crea una devolución en [!DNL Commerce Admin], a través de REST o a través de la mutación de GraphQL `requestReturn`.
* El webhook se ejecuta como parte del proceso de guardar la devolución. Si falla un webhook requerido, la devolución no se guarda.

### Excluir artículos de los envíos

El nuevo `plugin.magento.out_of_process_shipping_methods.api.shipment_item_filter.filter` [gancho web](https://developer.adobe.com/commerce/extensibility/webhooks/) le permite excluir artículos de pedidos de nuevos envíos, como los artículos que cumple un tercero. <!-- ACCS-2088 -->

### Incluir direcciones de envío

Los nuevos pedidos no virtuales creados a través de los extremos REST `POST /V1/orders` y `PUT /V1/orders/create` ahora requieren una [dirección de envío](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management#shipping-address-requirement-for-new-orders). Las solicitudes sin dirección de envío devuelven un error HTTP 400. Este cambio evita que los pedidos sin información de envío provoquen errores en el correo electrónico del pedido. <!-- CCSAAS-5351 -->

Para crear un pedido sin dirección de envío:

* Establezca `is_virtual` en `1` cuando el pedido contenga únicamente productos digitales.
* Realizar el pedido desde un carro de compras utilizando el extremo `PUT /V1/carts/:cartId/order`.

### Recuperar [!DNL AEM Assets] imágenes de categoría

Los tipos de GraphQL `CategoryInterface` y `CategoryTree` ahora incluyen un campo [`asset_role_image`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/interfaces/category#aem-assets-category-images) que devuelve la imagen de categoría asignada desde [!DNL AEM Assets]. <!-- ACCS-2180 -->

### Recuperar saldos acreedores del almacén de clientes

El nuevo extremo REST [`GET /V1/customers/:customerId/balance`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/store-credit#retrieve-a-customers-store-credit-balance) devuelve el saldo de crédito de tienda de un cliente. Este extremo requiere el permiso [!UICONTROL Manage Store Credit Balances]. <!-- CCSAAS-5274 -->

### Recuperar totales de filas de artículos de factura

El tipo de GraphQL [`InvoiceItemInterface`](https://developer.adobe.com/commerce/webapi/graphql/schema/orders/interfaces/invoice-item#invoice-item-row-totals) ahora incluye un campo `row_total` que devuelve el subtotal de fila almacenado para un elemento de factura. <!-- USF-4460 -->

### Mejoras y correcciones de errores

En esta versión se incluyen las siguientes mejoras, optimizaciones y correcciones de errores seleccionadas:

* Se corrigió un problema en el cual se devolvían [!DNL AEM Assets] imágenes de producto sin funciones de imagen en las consultas de productos de GraphQL. Para restaurar los roles de imagen de los productos que se exportaron antes de esta corrección, [vuelva a sincronizar la fuente de datos del producto](https://experienceleague.adobe.com/es/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status#manage-failed-exports). <!-- ACCS-2180 -->

* Se corrigió un problema en el cual las opciones de productos configurables, como el color o el tamaño, faltaban en `selected_options` en las respuestas de pedidos de GraphQL cuando el elemento de pedido también tenía opciones personalizadas. <!-- CCSAAS-5722 -->

* Se ha corregido un problema por el que las reglas de la Libreta de direcciones de la compañía se aplicaban a los usuarios de la compañía en sitios web donde las compañías estaban deshabilitadas. <!-- ACCS-2138 -->

* Se ha corregido un problema en el cual el extremo REST `POST /V1/orders/:orderId/edit/start` devolvía un error 404 al editar un pedido con una dirección de envío modificada. <!-- ACCS-2220 -->

* Se corrigió un problema en el cual la mutación de GraphQL `requestReturn` fallaba cuando se enviaba un atributo personalizado de elemento de retorno opcional con un valor vacío. <!-- CCSAAS-5628 -->

* Se ha corregido un problema en el cual el procesamiento de inventario se podía detener cuando los productos se eliminaban después de una acción masiva de [!UICONTROL Update attributes]. <!-- CCSAAS-5713 -->

* Se ha corregido un problema en el cual los correos electrónicos de recordatorio de carrito abandonados podían enviar correos electrónicos de recordatorio adicionales. <!-- CCSAAS-5707 -->

* Se ha corregido un problema por el cual no se enviaban correos electrónicos de alerta de precios y de disponibilidad. <!-- ACCS-2268 -->

* Se ha corregido un problema en el cual el webhook `plugin.magento.out_of_process_tax_management.api.oop_tax_collection.collect_taxes` podía omitir `custom_attributes`. <!-- CEXT-6870, CEXT-6959 -->

* Se ha corregido un problema en el cual la mutación de GraphQL `addProductsToCart` podía devolver un error al usar el recopilador de totales fuera de proceso. <!-- ACCS-2263, CEXT-6986 -->

* Se corrigió un problema en el cual las consultas y mutaciones del carro de compras de GraphQL podían devolver un error después de que se eliminara un producto configurable de un carro de compras.<!-- CCSAAS-5721 -->

* Se ha corregido un problema en el cual se podía agotar el tiempo de espera al guardar o recuperar un cliente con muchas direcciones guardadas. <!-- CCSAAS-5599 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Octubre de 2026: #3 de la versión

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Producción]{type=Neutral tooltip="Los elementos enumerados están disponibles actualmente en entornos de producción."}

Los siguientes elementos se lanzaron a los entornos de producción el 28 de octubre de 2026.

>[!BEGINSHADEBOX]

### Adición de variables personalizadas para ordenar correos electrónicos de comentarios

El `observer.email_order_comment_set_template_vars_before` [gancho web](https://developer.adobe.com/commerce/extensibility/webhooks/) ya está disponible. Utilícelo para añadir o cambiar variables de plantilla en el correo electrónico de comentarios del pedido antes de que se represente el correo electrónico. <!-- ACCS-2087 -->

### Devolución de crédito de tienda

El extremo REST [`POST /V1/creditmemo/refund`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/store-credit) ahora acepta un campo `extension_attributes.refund_to_store_credit_amount` opcional que devuelve todo o parte de un abono al crédito de tienda del cliente.<!-- ACCS-2068 -->

Dos [nuevos permisos de función de administrador](https://experienceleague.adobe.com/es/docs/commerce-admin/customers/customer-accounts/store-credit/store-credit-using#store-credit-role-resources) controlan el acceso al crédito del almacén: <!-- ACCS-1961 -->

* [!UICONTROL Customers] > [!UICONTROL All Customers] > [!UICONTROL Manage Store Credit Balances]
* [!UICONTROL Sales] > [!UICONTROL Operations] > [!UICONTROL Orders] > [!UICONTROL Actions] > [!UICONTROL Create] > [!UICONTROL Can Spend Store Credit]

### Envío de correos electrónicos transaccionales

Ahora puede suscribirse a los siguientes eventos en [!DNL Adobe I/O Events] y utilizar [!DNL App Builder] para enviar correos electrónicos transaccionales desde una plataforma de correo electrónico de terceros: <!-- ACCS-1929 -->

* `observer.company_customer_assign_email_send_after`: se envía a un cliente el correo electrónico de asignación de la compañía. La carga útil incluye detalles de la empresa y el cliente.
* `plugin.inventory_in_store_pickup_sales_api.api.notify_orders_are_ready_for_pickup.execute`: los pedidos se han marcado como listos para la recogida en la tienda.
* `plugin.purchase_order.api.purchase_order_management.reject_purchase_order` - Se rechazó un pedido de compra.

<!-- Not including AGENTCOM-2023 (epic incomplete)  -->

### Mejoras y correcciones de errores

En esta versión se incluyen las siguientes mejoras, optimizaciones y correcciones de errores seleccionadas:

* Se corrigió un problema en el cual los nuevos pedidos, facturas y envíos podrían tardar más en aparecer en las cuadrículas de ventas de [!DNL Commerce Admin]. <!-- ACCS-2122 -->

* Se corrigió un problema en el cual al guardar un producto se podía establecer la cantidad comercializable de sus productos relacionados en 0. <!-- ACCS-2139 -->

* Se ha corregido un problema en el cual los productos sin una asignación de categoría se podían agregar al carro de compras mediante GraphQL sin los permisos de categoría adecuados. <!-- CCSAAS-5560 -->

* Se ha corregido un problema en el cual al mover una categoría se podía crear una categoría duplicada. <!-- MDEE-1473 -->

* Se corrigió un problema en el cual los extremos REST `/V1/products/external-media` fallaban. <!-- ACCS-1776 -->

* Se ha corregido un problema en el cual el extremo REST `PUT /V1/companyCredits/:id` devolvía un error 400 cuando el campo `credit_comment` no estaba vacío. El comentario se ha guardado. <!-- ACCS-2141 -->

* Las desaprobaciones, avisos y advertencias de PHP ya no hacen que las solicitudes fallen. Estos mensajes se registran y la solicitud se completa. <!-- CCSAAS-5602 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Octubre de 2026: #2 de la versión

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Producción]{type=Neutral tooltip="Los elementos enumerados están disponibles actualmente en entornos de producción."}

Los siguientes elementos se lanzaron a los entornos de producción el 20 de octubre de 2026.

>[!BEGINSHADEBOX]

<!-- CCSAAS-5510, ACCS-1756, ACCS-432, MDEE-1415, PAY-6085 not included due to pending epics and other dependencies -->

### Administrar regiones de país personalizadas

Los nuevos [extremos de API REST](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-regions) permiten que las integraciones administren regiones personalizadas, como estados o provincias, para países que no están cubiertos por los datos de región predeterminados.

Las regiones predeterminadas (del sistema) no se pueden cambiar ni eliminar. Estos extremos requieren el permiso [!UICONTROL Manage Country Regions]. <!-- ACCS-1937 -->

* `GET /V1/directory/countries/:countryId/regions`: enumera y busca las regiones de un país.
* `POST /V1/directory/countries/:countryId/regions` - Crear hasta 500 regiones personalizadas en una sola solicitud. Si alguna región falla en la validación, no se crea ninguna región.
* `PUT /V1/directory/countries/:countryId/regions/:regionId` - Actualizar una región personalizada.
* `DELETE /V1/directory/countries/:countryId/regions/:regionId` - Eliminar una región personalizada.

### Suscribirse a eventos de direcciones de clientes

Las integraciones ahora pueden suscribirse a los siguientes eventos a través de [!DNL Adobe I/O Events] para sincronizar cambios en las libretas de direcciones de clientes registradas. Las direcciones de cierre de compra de los invitados no almacenan en déclencheur estos eventos. <!-- ACCS-2095 -->

* `observer.customer_address_delete_commit_after` - Se ha eliminado una dirección de cliente.
* `observer.customer_address_save_commit_after` - Se ha creado o actualizado una dirección de cliente.

### Validar archivos cargados e importados

Ahora puede proporcionar una suma de comprobación SHA-256 opcional cuando solicite una URL de carga prefirmada. Envíe el mismo valor en el encabezado `x-amz-checksum-sha256` cuando cargue el archivo. <!-- ACCS-1464 -->

* GraphQL: especifique el campo `checksum_sha256` como entrada para la mutación [`initiateUpload`](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload#checksum-validation).
* REST: utilice el nuevo extremo [`POST /V1/media/initiate-upload-with-checksum`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads#initiate-the-upload-with-a-checksum) con el campo `checksumSha256`.

### Ver totales de pedidos en una cadena de edición de pedidos

El tipo de GraphQL `Customer` ahora incluye un campo `chain_totals(filter: CustomerChainTotalsFilterInput)` que devuelve totales agregados en todos los pedidos de una cadena de edición de pedidos. Filtre por cualquier número de pedido de la cadena con `original_number`. Solo se admite la condición `eq`. Este campo utiliza el mismo indicador de características que el filtro de pedido `original_number`, que está deshabilitado de forma predeterminada. <!-- ACCS-1443 -->

[!DNL Commerce Admin] también puede mostrar totales consolidados en una cadena de edición de pedidos en la cuadrícula [!UICONTROL Order Chains] ([!UICONTROL Sales] > [!UICONTROL Operations] > [!UICONTROL Order Chains]) y en un resumen de [!UICONTROL Order Chain Totals] en la vista de detalles de la cadena de pedidos.

Para habilitar estos campos, póngase en contacto con el administrador de satisfacción del cliente de Adobe Commerce o cree un ticket de asistencia.

### Comprobar disponibilidad a nivel de stock

La nueva consulta de GraphQL [`stockAvailability(skus: [String!]!)`](https://developer.adobe.com/commerce/webapi/graphql/schema/inventory-sources/queries/stock-availability) devuelve la disponibilidad a nivel de stock para un máximo de 100 SKU. <!-- ACCS-2079 -->

>[!IMPORTANT]
>
>Esta versión incluye cambios en la consulta de GraphQL [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/inventory-sources/queries/source-availability).
>
>* Los campos `is_saleable` y `backorder_message` se han eliminado de `sourceAvailability`. En su lugar, solicítelos en la consulta `stockAvailability`.

### Inventario y cantidad de fuentes de productos

Las fuentes de productos ahora exportan la configuración de cantidad de inventario y de carro de compras a través del atributo de producto personalizado `ac_inventory`, y la clase de impuesto y el atributo establecidos a través de los atributos de producto personalizados `ac_tax_class` y `ac_attribute_set`. <!-- ACCS-1981, MDEE-1129 -->

<!-- needs link pending COMDOX-1862 -->

Dado que estos extremos externos han cambiado, debe [volver a sincronizar la fuente de datos manualmente](https://experienceleague.adobe.com/es/docs/commerce-admin/systems/data-transfer/data-sync/data-feed-sync-status#manage-failed-exports).


### Mejoras y correcciones de errores

En esta versión se incluyen las siguientes mejoras, optimizaciones y correcciones de errores seleccionadas:

* Se corrigió un problema en el cual las imágenes de categoría no se devolvían en GraphQL cuando [!DNL AEM Assets] era el propietario de la visualización. <!-- ACCS-1943 -->

* Se ha corregido un problema en el cual al crear una categoría se podía devolver un error al usar [!DNL AEM Assets]. <!-- CCSAAS-5562 -->

* Se ha corregido un problema por el cual los correos electrónicos para compartir el registro de regalos no se enviaban. <!-- CCSAAS-5312 -->

* Se ha corregido un problema en el cual la mutación de GraphQL `placeOrder` podía devolver un error al solicitar títulos de impuestos de envío. <!-- CCSAAS-5569 -->

* Se ha corregido un problema en el cual la sincronización de fuentes de productos se podía detener cuando las opciones de atributos tenían etiquetas para tiendas eliminadas o no tenían etiquetas. <!-- ACCS-2097 -->

* Se corrigió un problema en el cual al realizar un pedido desde un carro de compras creado a través de `PUT /V1/carts/:cartId/order` se podía producir un error después de la autorización de pago. <!-- ACCS-2091, PAY-6857 -->

* Se corrigió un problema en el cual al crear un pedido a partir del carro de compras de un cliente en [!DNL Commerce Admin] se podía cambiar el total de autorización de pago y eliminar las direcciones del carro de compras del cliente. <!-- ACCS-2100 -->

* La aplicación o eliminación de un descuento en el envío a través de la API de REST mientras se realiza un pedido desde el mismo carro de compras ahora devuelve un error que se puede volver a intentar. <!-- ACCS-2077 -->

* Los eventos de guardado de productos (`observer.catalog_product_save_commit_after` y `observer.catalog_product_save_after`) ahora incluyen productos relacionados, de ampliación de venta y de venta cruzada actuales cuando se agregan, actualizan o eliminan vínculos de productos. <!-- ACCS-2049 -->

* Los extremos REST `/V1/returns` ahora guardan y devuelven atributos personalizados. <!-- CCSAAS-5588 -->

* Se ha corregido un problema en el cual el campo `telephone` era obligatorio en la entrada de GraphQL `CartAddressInput`, lo que podía impedir que los métodos de envío se mostraran al cerrar la compra. <!-- ACCS-1944 -->

* Se ha corregido un problema por el cual los precios especiales con un intervalo de fecha se exportaban utilizando la zona horaria predeterminada en lugar de la zona horaria del sitio web. <!-- ACCS-2101 -->

* Se corrigió un problema en el cual los costos de envío y los impuestos no interactuaban correctamente con los pedidos realizados a través de GraphQL. <!-- ACCS-1995 -->

* Se corrigió un problema en el cual se producía un error al habilitar [!UICONTROL Company] y [!UICONTROL Shared Catalog] en el ámbito del sitio web. <!-- ACCS-1999 -->

* Se ha corregido un problema en el cual algunos productos configurables dejaban de sincronizarse con el catálogo cuando un producto secundario tenía un valor vacío para un atributo configurable. <!-- ACCS-2107 -->

* Se corrigió un problema en el cual [!UICONTROL New Return] correos electrónicos se podían enviar sin los elementos devueltos enumerados cuando no se establecía la condición, la resolución o el motivo de un elemento. <!-- CCSAAS-5585 -->

* Se corrigió un problema en el cual la página [!UICONTROL Catalog] > [!UICONTROL Categories] en [!DNL Commerce Admin] no se podía cargar para tiendas con atributos de categoría que no tienen tipo de entrada. <!-- CCSAAS-5582 -->

* Se ha corregido un problema en el cual el ámbito [!UICONTROL Global] no se podía abrir en [!UICONTROL Content] > [!UICONTROL Design] > [!UICONTROL Configuration]. <!-- CCSAAS-5583 -->

* Se ha corregido un problema en el cual los usuarios administradores sin permiso para editar el precio o el estado del producto no podían abrir la página [!UICONTROL Add Product]. <!-- CCSAAS-5584 -->

* Se ha corregido un problema por el que el formulario de tasa de impuestos no se abría en el modo de varias tiendas. <!-- ACCS-2102 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Octubre de 2026: #1 de la versión

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Producción]{type=Neutral tooltip="Los elementos enumerados están disponibles actualmente en entornos de producción."}

Los siguientes elementos se lanzaron a los entornos de producción el 7 de octubre de 2026.

>[!BEGINSHADEBOX]

### Acceder a los detalles de la empresa en el webhook de tarifas de envío

La carga del gancho web `plugin.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` ahora incluye los atributos personalizados de empresa y `company_id` del carro de compras, de modo que las integraciones de envío de [!DNL App Builder] pueden determinar la elegibilidad, como el envío gratuito, sin llamar a [!DNL Commerce]. Asigne los campos `rateRequest.company` en la configuración [!UICONTROL Hook Fields] del gancho web. <!-- CCSAAS-5485 -->

### Administrar las reglas de precios de catálogo en REST

Los nuevos [extremos de API REST](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/catalog-price-rules) permiten que las integraciones administren y busquen [reglas de precios de catálogo](https://experienceleague.adobe.com/es/docs/commerce-admin/marketing/promotions/catalog-rules/price-rules-catalog) mediante programación. <!-- ACCS-1621 -->

Los siguientes extremos están protegidos por el permiso `Magento_CatalogRule::promo_catalog`, que también protege la pantalla Regla de precio del catálogo de administración. Se requiere acceso de administrador o de nivel de integración para utilizar este punto de conexión.

* `GET /V1/catalogPriceRules/metadata`: descubra las acciones de descuento permitidas y los atributos de condición, con sus operadores y orígenes de valor.
* `GET /V1/catalogPriceRules/search`: lista y reglas de búsqueda con los criterios de búsqueda estándar (filtros, ordenación, paginación).
* `GET /V1/catalogPriceRules/:ruleId`: obtenga una regla, incluido el árbol de condiciones completo.
* `POST /V1/catalogPriceRules` - Crear una regla.
* `PUT /V1/catalogPriceRules/:ruleId` - Actualizar una regla. Envíe únicamente los campos que desee cambiar.
* `DELETE /V1/catalogPriceRules/:ruleId` - Eliminar una regla.

### Protección de las cargas prefirmadas con reCAPTCHA

Ahora puede requerir la validación de [!DNL Google reCAPTCHA] en la mutación de GraphQL [`initiateUpload`](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload) para proteger las cargas de archivos prefirmados. Para habilitar esta configuración en [!DNL Admin], vaya a [!UICONTROL **Habilitar carga con firma previa**] en [!UICONTROL **Tiendas**] > [!UICONTROL **Configuración**] > [!UICONTROL **Seguridad**] > [!UICONTROL **Tienda Google reCAPTCHA**]. <!-- CCSAAS-5490 -->

### Crear atributos personalizados para devoluciones con REST

Los extremos de la API REST `/V1/returns` aceptan atributos personalizados en elementos de devolución (RMA), de modo que las integraciones de back-end, como los sistemas de administración de pedidos, pueden sincronizar los campos de devolución sin utilizar la API de GraphQL de tienda.

Establezca valores de atributo de archivo e imagen con una clave del flujo `/V1/media/initiate-upload` y `finish-upload`. <!-- CCSAAS-5502 -->

### Restringir el registro de empresas invitadas

Una nueva opción de configuración le permite evitar que los clientes invitados no autenticados registren una compañía desde la tienda a través de la mutación de GraphQL `createCompany`.

Esta opción no está disponible en [!DNL Commerce Admin]. Para habilitarlo, establezca el indicador de configuración `btob/company/restrict_guest_company_registration` en `1` con el extremo de API REST [`PUT /V1/system/config`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/system-config):

```json
{
  "config": {
    "btob/company/restrict_guest_company_registration": "1"
  }
}
```

Cuando está habilitada, [!DNL Commerce] bloquea a los llamadores invitados tanto de la mutación `createCompany` como de la consulta `isCompanyEmailAvailable`. <!-- ACCS-1823 -->

### Auditoría de un pedido a través de GraphQL

El objeto de entrada de GraphQL `CustomerOrdersFilterInput` ahora admite un campo `original_number` que le permite filtrar cualquier número de pedido de una cadena de edición de pedidos. La respuesta devuelve el pedido original y todos los pedidos creados a partir de las ediciones posteriores como una sola cadena, que coinciden con el filtro `order_original_id` en REST. <!-- ACCS-1442 -->

Para habilitar esta función, póngase en contacto con el administrador de satisfacción del cliente de Adobe Commerce o cree un ticket de asistencia.

### Programar reglas de precios de catálogo por fecha y hora

Ahora puede establecer la hora del día para que una [regla de precio de catálogo](https://experienceleague.adobe.com/es/docs/commerce-admin/marketing/promotions/catalog-rules/price-rules-catalog) comience o termine en [!DNL Commerce Admin]. <!-- ACCS-1762 -->

### Aplicar descuentos de envío personalizados mediante la API de REST de administrador

Ahora puede aplicar un [descuento en el envío](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/shipping-discounts) arbitrario a un carro de compras a través de la API de REST de administrador en casos que no se ajusten a una regla de precio de carro de compras.

Use `POST /V1/carts/:cartId/shipping-discount` para establecer el descuento. Se requiere acceso de administrador o de nivel de integración para utilizar este punto de conexión. <!-- ACCS-1156 -->

### Agregar artículos al carro de compras a un precio personalizado

Ahora puede establecer un [precio personalizado en un elemento del carro de compras](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/cart-custom-price) agregando el atributo de extensión `custom_price` a los extremos REST de los elementos estándar del carro de compras o de adiciones (`POST /V1/carts/:cartId/items` y `PUT /V1/carts/:cartId/items/:itemId`). Debe proporcionar un token de administración o integración para establecer un precio personalizado. Se rechazan las solicitudes con un precio negativo o un tipo de producto no admitido, como un producto agrupado con precios dinámicos. <!-- ACCS-1155 -->

```json
{
  "cartItem": {
    "sku": "t-shirt",
    "qty": 1,
    "quote_id": 17,
    "extension_attributes": { "custom_price": 15.00 }
  }
}
```

Los extremos `GET /V1/carts/:cartId` y `GET /V1/carts/:cartId/items` también devuelven el valor `custom_price`.

### Aislar los carros de compras creados por el administrador de los carros de compras

Una función de inclusión, deshabilitada de forma predeterminada, aísla los carros de compras que los administradores y las integraciones pueden crear a través de la API de REST del carro de compras activo del cliente. Cuando está habilitado, `POST /V1/customers/:customerId/carts` siempre crea un nuevo carro de compras inactivo que el administrador y los llamadores de integración pueden administrar a través de los extremos REST del carro de compras sin cambiar el carro de la tienda del comprador. <!-- ACCS-1153 -->

Para habilitarlo, póngase en contacto con el administrador de satisfacción del cliente de Adobe Commerce o cree un ticket de asistencia.

### Envío de correos electrónicos transaccionales a través de plataformas de terceros

Los nuevos eventos le permiten enviar correos electrónicos transaccionales desde una plataforma de correo electrónico de terceros, como [!DNL Salesforce Marketing Cloud], a través de [!DNL App Builder]. Suscribirse a los siguientes eventos a través de [!DNL Adobe I/O Events]: <!-- ACCS-1929 -->

* `observer.customer_balance_save_after`: se ha guardado un saldo de crédito de tienda. Agregue una regla de suscripción en la que `notify_by_email` sea igual a `1` para recibir un evento por correo electrónico de notificación de crédito de tienda.
* `observer.giftcard_item_email_send_after` - Se envía un correo electrónico de tarjeta regalo por un artículo de pedido. La carga útil incluye todos los códigos de tarjeta regalo del artículo.
* `plugin.customer.api.account_management.activate`: un cliente confirma su cuenta.
* `plugin.negotiable_quote.api.negotiable_quote_management.decline` - Se ha rechazado un presupuesto negociable.

### Límites de API masivos

La [API en bloque](https://developer.adobe.com/commerce/webapi/rest/use-rest/bulk-endpoints) ahora aplica un número máximo de entidades por solicitud. Las solicitudes que exceden el límite devuelven un error. El campo [!UICONTROL Maximum Entities Per Bulk Request] no configurable en la [Referencia de configuración](https://experienceleague.adobe.com/es/docs/commerce-admin/config/general/bulk-api) muestra el límite. Para obtener más información, consulte [Seguridad de API](https://developer.adobe.com/commerce/webapi/get-started/api-security#input-limit-for-rest-endpoints). <!-- ACCS-703 -->

### Mejoras y correcciones de errores

En esta versión se incluyen las siguientes mejoras, optimizaciones y correcciones de errores seleccionadas:

* El [!DNL Commerce Admin] ahora muestra una advertencia cuando crea o edita un webhook que incluye el encabezado de Adobe I/O Runtime `X-OW-EXTRA-LOGGING` establecido en `on`. El encabezado está diseñado para la depuración y no se recomienda en producción. <!-- CCSAAS-5486 -->

* Los archivos cargados a través de URL de carga de S3 prefirmadas ahora tienen análisis adicionales de malware. <!-- ACCS-1463 -->

* Se ha corregido un problema por el cual la cantidad vendible podría informarse de manera insuficiente para los productos, lo que podría bloquear incorrectamente las comprobaciones de existencias de complementos al carro de compras, REST y GraphQL. <!-- ACCS-1908 -->

* Se corrigió un problema en el cual la cuadrícula del cliente [!DNL Commerce Admin] mostraba filas duplicadas para clientes B2B que pertenecían a una compañía. <!-- ACCS-1143 -->

* Se corrigió un problema en el cual al guardar la configuración de integración de [!DNL AEM Assets] no se registraba el inquilino. <!-- ACAP-1317 -->

* Se ha corregido un problema en el cual un precio especial podía durar más que su fecha de caducidad. <!-- CCSAAS-5499 -->

* Se corrigió un problema en el cual la cuadrícula [!UICONTROL Return Items] podría no cargarse para un retorno pendiente. <!-- CCSAAS-5514 -->

* Se ha corregido un problema en el cual al solicitar los precios o los totales del carro de compras se podía devolver un error cuando el carro contenía un artículo sin existencias. <!-- CEXT-6776 -->

* Se ha resuelto un problema en el cual el consumidor de inventario podía saturar la cola de mensajes al intentar encontrar un SKU que faltaba. <!-- ACCS-1976 -->

* La consulta de GraphQL `customerDownloadableProducts` ahora devuelve metadatos de archivo para productos descargables configurados con una dirección URL externa, de modo que las tiendas pueden determinar el tipo de archivo y si se debe abrir o descargar el recurso. <!-- ACCS-1735 -->

* La consulta de GraphQL `sourceAvailability` ahora aplica los permisos de categoría y catálogo compartido B2B, de modo que los compradores reciben existencias por origen solamente para los productos que pueden ver. <!-- ACCS-1888 -->

* Se ha corregido un problema en el cual los clientes no podían establecer una contraseña desde el vínculo de correo electrónico de bienvenida y los clientes recién creados no aparecían en la cuadrícula del cliente [!DNL Commerce Admin]. <!-- ACCS-1979 -->

* Se ha corregido un problema en el cual los pedidos editados mediante la API REST de edición de pedidos podían guardar elementos con el precio incorrecto. <!-- ACCS-1982 -->

* Se ha corregido un problema por el cual los productos eliminados del catálogo compartido de una empresa permanecían visibles en la tienda y se eliminaban del carro de compras de forma silenciosa. <!-- CCSAAS-5544 -->

* Se ha corregido un problema por el cual un producto de catálogo compartido de una categoría denegada al grupo de clientes aparecía en la tienda, pero no se podía agregar al carro de compras. Un permiso de denegación de categoría tiene ahora prioridad sobre la pertenencia a catálogos compartidos. <!-- CCSAAS-5549 -->

* Se ha corregido un problema en el cual al realizar un pedido a través de GraphQL se podía devolver un error cuando un elemento de impuestos de envío no tenía título. <!-- CCSAAS-5552 -->

* Se ha corregido un problema en el cual el extremo REST `GET /V1/customers/:customerId/companyRoles` devolvía permisos vacíos para un administrador de la empresa. <!-- ACCS-1998 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Septiembre de 2026: #2 de la versión

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Producción]{type=Neutral tooltip="Los elementos enumerados están disponibles actualmente en entornos de producción."}

Los siguientes elementos se agregaron a los entornos de producción el 22 de septiembre de 2026.

>[!BEGINSHADEBOX]

### Adjuntar archivos e imágenes a solicitudes de devolución

Los clientes ahora pueden cargar archivos e imágenes al enviar una solicitud de devolución a través de la mutación de GraphQL de la tienda [`requestReturn`](https://developer.adobe.com/commerce/webapi/graphql/schema/orders/mutations/request-return/#request-a-return-with-an-image-attachment). Use la mutación [`initiateUpload` &#x200B;](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/mutations/initiate-upload#recaptcha-validation) para cargar el archivo y, a continuación, asigne la clave devuelta a un atributo personalizado de elemento devuelto. <!-- CCSAAS-5410 -->

### Controlar la apariencia del origen del inventario

Cada origen de inventario ahora incluye una opción [!UICONTROL **Visible en tienda**] en la [página de edición de origen](https://experienceleague.adobe.com/es/docs/commerce-admin/inventory/sources/sources-add) en [!DNL Commerce Admin] ([!UICONTROL **Tiendas**] > [!UICONTROL **Inventario**] > [!UICONTROL **Fuentes**]). La consulta de GraphQL [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) devuelve información de existencias solamente para los orígenes que usted marca como visibles. Las fuentes están ocultas de forma predeterminada. <!-- ACCS-1645 -->

### Guía de envíos de varios orígenes

Cuando un pedido contiene artículos nominados a diferentes fuentes de inventario, la página [!DNL Commerce Admin] [!UICONTROL **Selección de Source**] ahora lo guía automáticamente a través de la selección del origen apropiado para cada artículo. <!-- ACCS-1832 -->

### Detalles de disponibilidad de la fuente de consulta para la tienda

La consulta de GraphQL [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) ahora devuelve información adicional para las tiendas:

* Cada origen incluye su `name` y una marca `is_pickup_location_active`, de modo que los escaparates pueden mostrar los nombres de origen e identificar las ubicaciones de recogida activas en la tienda. <!-- ACCS-1614 -->

* El tipo `SourceAvailability` ahora incluye `is_saleable` y `backorder_message` campos, de manera que las tiendas pueden bloquear [!UICONTROL Add to Cart] en una verdadera capacidad de venta en lugar de en existencias físicas. <!-- ACCS-1858 -->

### Recuperar permisos de cliente

Un nuevo extremo REST [!DNL Commerce] (`GET /V1/customers/:customerId/companyRoles`) devuelve todos los roles de compañía y los permisos asignados a un cliente. El tipo de GraphQL `CompanyBasicInfo` ahora también incluye `role_id`, `role_name` y datos de permisos, de modo que las integraciones pueden recuperar las asignaciones de funciones de compañía de un usuario en todas las cuentas asociadas en una sola solicitud. <!-- ACCS-1617 -->

### Suscribirse a un webhook de guardado de facturas

El webhook `observer.sales_order_invoice_save_after` le permite ejecutar la lógica después de guardar una factura. <!-- CEXT-6706 -->

### Ver información de origen nominada

Cuando un pedido contiene artículos con un origen de inventario nominado, [!DNL Commerce Admin] ahora etiqueta esos artículos en la página de vista de pedidos y en la pantalla de selección de origen de envío, de modo que los comerciantes puedan satisfacer pedidos desde el origen correcto. <!-- ACCS-941 -->

### Mejoras y correcciones de errores

En esta versión se incluyen las siguientes mejoras, optimizaciones y correcciones de errores seleccionadas:

* Se ha optimizado la carga de precios del nivel de carrito y cierre de compra para evitar problemas con un gran número de catálogos compartidos. <!-- ACCS-1150 -->

* Se ha corregido un problema en el cual no se respetaban los cambios de atributos de archivo. <!-- CCSAAS-5395 -->

* Se ha corregido un problema en el cual los datos de anulación del producto podían ser incoherentes. <!-- ACCS-1844 -->

* Se ha corregido un problema en el cual las solicitudes simultáneas de API de REST podían provocar de forma intermitente un error 401. <!-- CCSAAS-5417 -->

* Se ha corregido un problema en el cual la fecha de inicio o finalización de una regla de precio del carro de compras podía funcionar de forma inesperada cuando no se establecía una hora explícita. <!-- ACCS-1856 -->

* Se ha corregido un problema en el cual una regla de precio del carro de compras aceptaba fechas de inicio y finalización inexistentes. <!-- ACCS-1902 -->

* Se ha corregido un problema que impedía guardar la configuración de [!UICONTROL Catalog]. <!-- CCSAAS-5436 -->

* Se corrigió un problema que se podía producir al realizar solicitudes simultáneas a la API de importación (`POST /V1/import/json`). <!-- ACCS-1053 -->

* Se ha corregido un problema en el cual la cantidad vendible podía informar de una disponibilidad excesiva para los productos con un origen de inventario designado. <!-- ACCS-1103 -->

* Se corrigió un problema en el cual la API de comentarios de pedidos (`POST /V1/orders/{id}/comments`) no respetaba la insensibilidad de mayúsculas y minúsculas. <!-- ACCS-1752 -->

{{accs-release}}

>[!ENDSHADEBOX]

## Septiembre de 2026: #1 de la versión

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Producción]{type=Neutral tooltip="Los elementos enumerados están disponibles actualmente en entornos de producción."}

Los siguientes elementos se publicaron en el entorno de producción el 8 de septiembre de 2026.

>[!BEGINSHADEBOX]

### Adobe Commerce as a Cloud Service actualizado a 2.4.9

[!DNL Adobe Commerce as a Cloud Service] ahora contiene todos los cambios de [!DNL Adobe Commerce] versión 2.4.9.

Consulte las [notas de la versión de Adobe Commerce 2.4.9](https://experienceleague.adobe.com/es/docs/commerce-operations/release/notes/adobe-commerce/2-4-9) para obtener más información.

### Sincronizar configuraciones de zona protegida y producción mediante la API de REST

Los nuevos puntos de conexión de API REST [`GET` y `PUT /V1/system/config`](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/system-config) permiten que las integraciones lean y actualicen los valores de configuración del sistema de Commerce, lo que incluye:

* Almacenar información
* Configuración de envíos e impuestos
* Configuración de método de pago
* B2B y configuración de la empresa

Estos extremos permiten a los administradores sincronizar la configuración entre entornos mediante programación en lugar de volver a configurar [!DNL Commerce Admin] manualmente. Si ejecuta `GET /V1/system/config` en su entorno de espacio aislado y luego ejecuta `PUT /V1/system/config` con la configuración de espacio aislado previamente recuperada, podrá sincronizar los cambios de configuración de espacio aislado a producción. <!-- ACCS-607, CCSAAS-5346 -->

### Consulta de disponibilidad de inventario mediante GraphQL

Una nueva consulta de GraphQL [`sourceAvailability`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/source-availability) devuelve la disponibilidad de existencias por origen para uno o más SKU, de modo que las tiendas, como las páginas de productos y categorías, pueden mostrar información de existencias precisa para cada origen de inventario.

[Habilitar **disponibilidad por Source**](https://experienceleague.adobe.com/es/docs/commerce-admin/inventory/configuration/global-options). <!-- ACCS-933 -->

### Leer la configuración de uso compartido de cuentas y la lista de deseos persistentes a través de GraphQL

La consulta de GraphQL [`storeConfig`](https://developer.adobe.com/commerce/webapi/graphql/schema/store/queries/store-config/#query-a-stores-persistent-cart-and-account-sharing-configuration) ahora devuelve los valores de configuración `persistent_enabled`, `persistent_shopping_cart`, `persistent_options_wishlist` y `share_customer_accounts_scope`, de modo que los escaparates puedan acceder a la configuración de la lista de deseos y el carro de compras persistente del comerciante sin ponerse en contacto con el soporte técnico. <!-- USF-4051 -->

### Buscar pedidos de clientes por producto, SKU o ID de pedido

La entrada de GraphQL [`CustomerOrdersFilterInput`](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/queries/customer) ahora admite un campo `search` opcional que coincide con el número de pedido, el SKU de artículo o el nombre de artículo, combinado con cualquier otro filtro que proporcione. <!-- USF-4290 -->

### Actualizar y eliminar plantillas de correo electrónico personalizadas mediante la API

Los nuevos extremos de plantilla `PUT` y `DELETE` [correo electrónico personalizado](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) permiten que las integraciones actualicen y eliminen plantillas de correo electrónico personalizadas. <!-- CCSAAS-5091 -->

### Ver grupos de opciones e identificadores de productos a través de la API de REST

La llamada REST `GET /V1/products/:sku/options` devuelve ahora `group` y `option_uids` campos para cada opción, que coinciden con los identificadores ya disponibles a través de GraphQL. <!-- ACCS-1370 -->

### Nuevos eventos de catálogo compartido

Los siguientes eventos de catálogo compartido ya están disponibles para suscribirse a mediante [!DNL Adobe I/O Events]:<!-- ACCS-1532 -->

* Asignación de categoría (`observer.shared_catalog_assign_categories`)
* Cancelación de asignación de categoría (`observer.shared_catalog_unassign_categories`)
* Asignación de la compañía (`plugin.magento.shared_catalog.api.company_management.assign_companies`)
* Cancelación de asignación de la compañía (`plugin.magento.shared_catalog.api.company_management.unassign_companies`)
* Anular asignación de toda la compañía (`plugin.magento.shared_catalog.api.company_management.unassign_all_companies`)
* Guardado de catálogo compartido (`plugin.magento.shared_catalog.api.shared_catalog_repository.save`)
* Eliminación de catálogo compartido (`plugin.magento.shared_catalog.api.shared_catalog_repository.delete`)

### Utilizar direcciones de compañías en pedidos de compra, presupuestos y devoluciones

Las Libretas de direcciones de compañías ahora se integran con flujos de trabajo B2B adicionales. Las empresas que usan una libreta de direcciones compartida ven direcciones coherentes y de ámbito empresarial en:

* Pedidos de compra
* Compra instantánea
* Registro de regalos
* Reordenar
* Devoluciones y RMA
* Facturas
* Envíos
* Notas de abono
* Comillas negociables
* Plantillas de presupuesto

Para obtener información detallada, incluidas las mutaciones de GraphQL y los extremos de REST, consulte el [registro de cambios del paquete B2B de compatibilidad de Storefront](https://experienceleague.adobe.com/en/tools/commerce-storefront/releases/changelog/#storefront-compatibility-b2b-package-v1-0-24-2026-07-20).

<!-- USF-3629, USF-4187, USF-4188, USF-4189, USF-4191, USF-4192, USF-4193, USF-4194, USF-4195 -->

### Ocultar imágenes de vistas de tiendas en [!DNL AEM Assets]

La integración de [!DNL AEM Assets] ahora admite un parámetro `hiddenStoreViews`, por lo que las imágenes importadas pueden tener ámbitos ocultos en vistas de almacén específicas. Esto le permite mostrar diferentes imágenes de producto a diferentes tiendas regionales o demográficas. <!-- ACAP-1308 -->

### Incorporar cuentas de PayPal en el ámbito del sitio web

Los comerciantes ahora pueden utilizar la incorporación de una cuenta PayPal diferente en el ámbito del sitio web directamente desde [!DNL Commerce Admin]. La página de inicio de servicios de pago ahora incluye un botón **Conectar una cuenta PayPal diferente para un sitio web** que redirige a la página de configuración de administración para los métodos de pago. Consulta [Conectar una cuenta PayPal diferente para un sitio web](https://experienceleague.adobe.com/es/docs/commerce/payment-services/configure/connect-website-account) para obtener más información. <!-- PAY-6961 -->

### Reglas de precio del carrito de regalo gratis

La regla de precio del carro de compras [**Regalo gratis**](https://experienceleague.adobe.com/es/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-free-gift) ya está disponible en [!DNL Commerce Admin] para tiendas.
<!-- AC-17678 -->

Esta regla le permite agregar un producto de regalo gratuito al carro de compras cuando se cumplen las condiciones de la regla. Cuando una regla requiere una elección, los compradores pueden seleccionar un SKU de regalo con la nueva mutación de GraphQL [`selectFreeGiftForCart`](https://developer.adobe.com/commerce/webapi/graphql/schema/cart/mutations/select-free-gift), que admite productos de regalo configurables y agrupados.

### Programar reglas de precios del carro de compras por fecha y hora

Ahora puede establecer la hora del día en la que desea que una [regla de precio del carro de compras](https://experienceleague.adobe.com/es/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-create#rule-information) comience o termine en [!DNL Commerce Admin]. La cuadrícula Reglas de precio del carro de compras muestra las horas programadas y la API de REST cumple una hora enviada el `from_date` y el `to_date` en lugar de establecer la regla en medianoche. <!-- ACCS-970 -->

<!-- commenting this out until the B2B compatibility package version is live. -->

<!-- ### Use a temporary shipping address at B2B checkout -->

<!-- B2B company customers can now enter a custom, temporary shipping address during checkout without saving it to the Company Address Book, when custom shipping addresses are allowed. For detailed information, see the [Storefront Compatibility B2B Package changelog](https://experienceleague.adobe.com/en/tools/commerce-storefront/releases/changelog/) and view the **Storefront Compatibility B2B Package v1.0.28** section. USF-4310 -->

### Registrar las ediciones de pedidos en el historial de pedidos

>[!IMPORTANT]
>
>Esta función está desactivada de forma predeterminada. Para habilitarlo, póngase en contacto con el administrador de satisfacción del cliente de Adobe Commerce o cree un ticket de asistencia.

Cuando se edita una solicitud, Commerce ahora puede agregar un comentario legible en lenguaje natural al historial de la nueva solicitud que resuma lo que ha cambiado en relación con el orden en que se ha reemplazado. <!-- ACCS-1157 -->

### Mejoras y correcciones de errores

En esta versión se incluyen las siguientes mejoras, optimizaciones y correcciones de errores seleccionadas:

* Se ha corregido un problema que se podía producir cuando los pedidos de los invitados se realizaban mediante el correo electrónico de un cliente registrado. <!-- CCSAAS-5313 -->

* Se ha corregido un problema en el cual las ejecuciones repetidas de exportación de datos podían causar problemas de recursos. <!-- CCSAAS-5275 -->

* Se ha corregido un problema de reserva con las etiquetas de galería de medios de GraphQL en la integración de [!DNL AEM Assets]. <!-- ACAP-1308 -->

* Se corrigió un problema con [!DNL PayPal] parámetros de SDK que podría afectar el procesamiento de la desprotección. <!-- PAY-6961 -->

* Se ha corregido un problema por el cual [!DNL Payment Services] métodos de pago no admitidos podían aparecer al cerrar la compra. <!-- PAY-6976 -->

* Se ha corregido un problema en el cual las cargas de eventos con campos con valor de matriz, como la categoría de catálogo compartido y los eventos de asignación de empresa, podían contener objetos vacíos en lugar de los datos esperados. <!-- CEXT-6554 -->

* Se ha corregido un problema en el cual la configuración de varios atributos de dirección de cliente o cliente en los que se pueden buscar podía provocar errores de visualización. La cuadrícula del cliente ahora le notifica cuando se alcanza el límite. <!-- CCSAAS-5303 -->

* Se ha corregido un problema por el cual las direcciones URL de imagen de categoría se rompían en la fuente de exportación de datos de categoría. <!-- ACCS-1571 -->

* Se ha corregido un problema en el cual la asignación o desasignación simultánea de productos entre diferentes catálogos compartidos podía fallar intermitentemente. <!-- CCSAAS-5287 -->

* Si se establece **Use in Search Options** en No, el atributo se mantiene visible como una columna de cuadrícula, pero no se cuenta para el límite de 16 columnas. <!-- CCSAAS-5370 -->

* Se ha resuelto un problema que podía afectar a la navegación del administrador. <!-- CCSAAS-5232 -->

* Se ha corregido un problema por el que los carros de compras vacíos podían notificar totales distintos de cero. <!-- ACCS-1730 -->

>[!ENDSHADEBOX]

## Agosto de 2026: #1 de la versión

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

[!BADGE Producción]{type=Neutral tooltip="Los elementos enumerados están disponibles actualmente en entornos de producción."}

Los siguientes elementos se publicaron en Production el 12 de agosto de 2026.

>[!BEGINSHADEBOX]

### Suscribirse a un evento para pagos de facturas

Se emite un nuevo evento `observer.sales_order_invoice_pay` cuando se registra un pago de factura, de modo que las integraciones pueden suscribirse al evento en lugar de sondear los cambios de estado de factura. <!-- CEXT-5983 -->

### Mejoras y correcciones de errores

En esta versión se incluyen las siguientes mejoras, optimizaciones y correcciones de errores seleccionadas:

* Se ha corregido un problema en el cual la recuperación de las empresas asignadas de un cliente a través de GraphQL podía ser lenta. <!-- ACCS-1425 -->

>[!ENDSHADEBOX]

## Julio de 2026

[!BADGE Producción]{type=Neutral tooltip="Los elementos enumerados están disponibles actualmente en entornos de producción."}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

Los siguientes elementos están disponibles en los entornos de producción a partir del 28 de julio de 2026.

>[!BEGINSHADEBOX]

### Editar pedidos con REST

>[!IMPORTANT]
>
>Esta función está desactivada de forma predeterminada. Para habilitarlo, póngase en contacto con el administrador de satisfacción del cliente de Adobe Commerce o cree un ticket de asistencia.

Los nuevos [extremos de API REST](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management/) replican la característica [!DNL Commerce Admin] [!UICONTROL **Editar pedido**], que permite a las integraciones editar un pedido mediante programación:

| Método | Extremo | Descripción |
| --- | --- | --- |
| `POST` | `/V1/orders/{orderId}/edit/start` | Copie el pedido en un nuevo carro de compras editable y devuelva el ID del carro de compras. |
| `POST` | `/V1/orders/{orderId}/edit/submit` | Envíe el carro de compras modificado como un pedido nuevo y cancele el pedido original. |

Después de llamar a `edit/start`, modifique el carro devuelto usando los extremos REST estándar del carro y llame a `edit/submit`. El nuevo pedido hereda el método de pago del pedido original a menos que lo sustituya a través del carro de compras y se cree como un reemplazo vinculado para el original cancelado. Ambos extremos requieren el recurso ACL `Magento_Sales::actions_edit`. <!-- ACCS-1284 -->

### Filtrar pedidos y facturas por empresa

Los extremos de la API REST `GET /V1/orders` y `GET /V1/invoices` ahora admiten el filtrado por `company_id` y `company_name`, lo que permite que las integraciones B2B recuperen pedidos o facturas de una compañía específica en una sola solicitud. <!-- ACCS-1111, CCSAAS-5076 -->

### Importar más códigos de cupones por archivo

El límite máximo de importación de cupones en bloque por archivo se puede ajustar poniéndose en contacto con el administrador de éxito del cliente de Adobe Commerce o creando un ticket de asistencia. <!-- CCSAAS-5176 -->

### Administrar plantillas de correo electrónico personalizadas mediante la API

Los siguientes nuevos extremos de API de REST permiten que las integraciones incluyan, recuperen y creen [plantillas de correo electrónico personalizadas](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/):

| Método | Extremo | Descripción |
| --- | --- | --- |
| `GET` | `/V1/custom-email/templates` | Enumere sus plantillas de correo electrónico personalizadas y devuelva el ID, el código, el asunto y el tipo de cada plantilla. |
| `GET` | `/V1/custom-email/templates/{id}` | Recupere una sola plantilla, incluidos el cuerpo y los estilos. |
| `POST` | `/V1/custom-email/templates` | Cree una plantilla de correo electrónico personalizada y devuelva su ID asignado por el servidor. |

Use un identificador de plantilla devuelto con el extremo `POST /V1/custom-email/send` en lugar de buscar el identificador manualmente.

Todos los extremos de `custom-email` requieren acceso al `Marketing > Communications > Email template` [recurso de rol](https://experienceleague.adobe.com/es/docs/commerce-admin/systems/user-accounts/permissions-user-roles#step-2assign-resources). <!-- CCSAAS-5089, CCSAAS-5090 -->

### Administrar la secuencia de orden completa mediante la API de REST

>[!IMPORTANT]
>
>Esta función es experimental y debe habilitarse poniéndose en contacto con el administrador de éxito del cliente de Adobe Commerce o creando un ticket de asistencia.

Los nuevos extremos de la API REST [`orderChain` &#x200B;](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/order-management/) permiten que las integraciones modifiquen un pedido con su ID y resuelvan automáticamente la cadena completa de pedidos editados:

| Método | Extremo | Descripción |
| --- | --- | --- |
| `POST` | `/V1/orderChain/{orderId}/invoice` | Cree una factura para el pedido y resuelva los artículos que desea facturar en toda la cadena de pedidos. |
| `POST` | `/V1/orderChain/{id}/cancel` | Cancela el pedido actual en la cadena. |
| `POST` | `/V1/orderChain/{id}/hold` | Ponga el pedido en espera. |
| `POST` | `/V1/orderChain/{id}/unhold` | Elimine la retención del pedido. |
| `POST` | `/V1/orderChain/{id}/emails` | Envíe una notificación de pedido por correo electrónico. |
| `POST` | `/V1/orderChain/{id}/comments` | Añada un comentario al pedido. |
| `GET` | `/V1/orderChain/{id}/comments` | Recupere los comentarios del pedido. |
| `GET` | `/V1/orderChain/{id}/statuses` | Recupera el estado del pedido actual. |

Los extremos de `GET` que admiten el filtrado en facturas, envíos, notas de abono y devoluciones ahora admiten el filtrado por `order_original_id`. Filtrar por `order_original_id` devuelve detalles sobre toda la cadena de pedidos, no solo el pedido único. Un extremo de ejemplo que admite esta característica es `GET /V1/invoices`. <!-- ACCS-1004, ACCS-1005 -->

### Buscar en la cuadrícula de pedidos por valores de atributo personalizados

>[!IMPORTANT]
>
>Esta función está desactivada de forma predeterminada. Para habilitarlo, póngase en contacto con el administrador de satisfacción del cliente de Adobe Commerce o cree un ticket de asistencia.

Los comerciantes ahora pueden filtrar la cuadrícula de pedidos [!DNL Commerce Admin] según los valores almacenados en atributos personalizados de pedidos. Hay un filtro de [!UICONTROL **Atributos personalizados**] disponible en la fila de filtro de cuadrícula de orden.<!-- ACCS-923 -->

### Establecer un origen de inventario designado en los artículos del carro de compras

La nueva mutación de GraphQL `setNominatedSourceOnCartItems` asigna un origen de inventario específico a los artículos del carro de compras, lo que admite escenarios como la recogida en la tienda (BOPIS) y el envío desde la tienda. La mutación acepta un(a) `cart_id` y una lista de elementos, cada uno con un(a) `cart_item_uid` y un(a) `source_code`, y devuelve cualquier(a) `rejected_items` con un código de error estructurado: `UNKNOWN_SOURCE`, `SOURCE_DISABLED`, `NOT_ENOUGH_QTY` o `SKU_SOURCE_CONFLICT`. Cada SKU de un carro de compras se resuelve en un único origen designado, y al pasar un `source_code` nulo o vacío, se borra la nominación. <!-- ACCS-932 -->

### Suscribirse a un evento para que los carros de compras coincidan con las reglas de recordatorio

Se emite un nuevo evento `observer.reminder_matched_carts` después de que las reglas de recordatorio de correo electrónico ejecuten su lógica correspondiente y lleven información sobre los carros de compras que coinciden. Las integraciones pueden suscribirse a este evento y reenviar los datos a un sistema externo, como una plataforma de marketing, en lugar de depender de los correos electrónicos de recordatorio nativos. <!-- CCSAAS-5173 -->

### Suprimir correos electrónicos transaccionales por área o plantilla

Una nueva configuración de [Supresión de correo electrónico](https://experienceleague.adobe.com/es/docs/commerce-admin/config/services/email-suppression) ([!UICONTROL **Tiendas**] > [!UICONTROL **Configuración**] > [!UICONTROL **Servicios de Adobe**] > [!UICONTROL **Supresión de correo electrónico**]) permite a los administradores detener selectivamente [!DNL Commerce] de enviar correos electrónicos transaccionales. Puede suprimir correos electrónicos por área funcional (cuenta de cliente, Order Management, devoluciones, cierre de compra, marketing o B2B) o por una lista exacta de identificadores de plantilla.<!-- ACCS-1025 -->

### Ver el historial de modificaciones de pedidos en el administrador

La página de detalles de pedido [!DNL Commerce Admin] ahora muestra la secuencia de modificación completa de un pedido que incluye el pedido original y todos los pedidos secundarios creados mediante ediciones posteriores. Los comerciantes pueden desplazarse entre pedidos, cambiar la visibilidad de los pedidos cancelados y acceder a todas las facturas, envíos, notas de abono y comentarios de pedidos asociados desde la vista de secuencia.<!-- ACCS-968 -->

>[!NOTE]
>
>Para habilitar esta función, póngase en contacto con el administrador de satisfacción del cliente de Adobe Commerce.

### Ver recursos sincronizados en [!DNL AEM Assets]

La integración de [!DNL AEM Assets] ahora incluye una página de [!UICONTROL **Estado de sincronización**] ([!UICONTROL **Almacenes**] > [!UICONTROL **AEM Assets**] > [!UICONTROL **Estado de sincronización**]) con una vista de lista centrada en recursos de todos los recursos sincronizados, incluidos el filtrado, las columnas que se pueden ordenar, como la fecha de la última sincronización y los detalles de error de las sincronizaciones fallidas.<!-- ACAP-1246 -->

### Mejoras y correcciones de errores

En esta versión se incluyen las siguientes mejoras, optimizaciones y correcciones de errores seleccionadas:

* Los catálogos compartidos grandes ahora son más fáciles de administrar en el administrador, con tiempos de carga mejorados y menor probabilidad de tiempos de espera. <!-- CCSAAS-4946, CCSAAS-4925, CCSAAS-1245, CCSAAS-1246 -->

* Se ha corregido un error de creación de envío que se producía al crear envíos para pedidos que contenían productos configurables. <!-- ACCS-1095 -->

* Se corrigió un problema en [!DNL Commerce Admin] en el cual el menú de navegación izquierdo podía desaparecer. <!-- ACCS-1035 -->

* Se ha mejorado el rendimiento de asignación y cancelación de asignación en catálogos compartidos. <!-- ACCS-1324, CCSAAS-5177, CCSAAS-5190, CCSAAS-5192 -->

* Se mejoró el rendimiento de la integración [!DNL AEM Assets]. <!-- ACAP-1242 -->

* Se ha corregido un error que se podía producir al agregar un SKU de producto simple a un producto configurable en [!DNL Commerce Admin]. <!-- ACCS-1132 -->

* Se ha corregido un problema en el cual la cola de mensajes podía dejar de procesar nuevos mensajes cuando acumulaba demasiados registros obsoletos. <!-- ACCS-1292 -->

* Se ha corregido un problema en el cual la creación del pedido de administración fallaba con un error de &quot;SKU no disponible en el catálogo compartido&quot;. <!-- ACCS-1318 -->

* Se ha resuelto un bloqueo que se producía al crear o editar productos agrupados. <!-- CCSAAS-5211 -->

* Se ha corregido un problema en el cual la colocación de pedidos no reservaba inventario en el origen designado para artículos que usaban recogida en tienda o envío desde tienda. <!-- ACCS-1374 -->

* Las tarifas personalizadas antiguas ahora se eliminan de la respuesta de consulta del carro de compras. <!-- ACCS-1400 -->

* Se ha resuelto un problema en la integración de [!DNL AEM Assets] en el cual los atributos de función de recurso de producto perdían datos de configuración regional durante la exportación del catálogo. <!-- ACCS-1401 -->

* Se mejoró la advertencia recibida al guardar una integración que indica que [!DNL Dynamic Media] no está habilitado. <!-- ACAP-1298 -->

* Los campos Nombre del evento y Alias ahora se validan para que aparezcan en minúsculas al suscribirse a un evento. <!-- CEXT-6164 -->

* Los patrones de regla regex de webhook ahora se validan al guardar un webhook condicional. <!-- CEXT-6287 -->

>[!ENDSHADEBOX]

## Junio de 2026: #1 de la versión

[!BADGE Producción]{type=Neutral tooltip="Los elementos enumerados están disponibles actualmente en entornos de producción."}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

Los siguientes elementos se lanzaron a los entornos de producción el 4 de junio de 2026.

>[!BEGINSHADEBOX]

### Añadir y editar códigos de cupones personalizados en Admin

Los comerciantes ahora pueden [crear y editar códigos de cupones personalizados](https://experienceleague.adobe.com/es/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart-coupon#method-3-custom-coupon-codes) directamente desde [!DNL Commerce Admin] en las reglas de precios manuales del carro de compras. Hay un nuevo botón [!UICONTROL **Agregar cupón personalizado**] disponible en la sección [!UICONTROL **Administrar códigos de cupón**] al editar una regla de precios del carro de compras. <!-- CCSAAS-4508 -->

### Seguimiento de envíos con transportistas predeterminados y personalizados

El seguimiento de pedidos ahora es confiable para los transportistas de envío predeterminados y personalizados en [!DNL Commerce Admin], lo que ayuda a los comerciantes a ofrecer experiencias de seguimiento posteriores a la compra coherentes. Anteriormente, si se seleccionaba un operador como UPS o FedEx y se aplicaba un ID de seguimiento, el vínculo de seguimiento no se mostraba; no se requiere ninguna acción por parte del comerciante para restaurar este comportamiento. La compatibilidad con vínculos de seguimiento también está disponible para [operadores personalizados](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-reference) creados con [!DNL App Builder Integration Starter Kit]. <!-- ACCS-891 -->

### Ver tipos de entrada de atributos en la cuadrícula Atributos del producto

Ahora se ve una nueva columna [!UICONTROL **Tipo de atributo**] en la cuadrícula Atributos de producto en ([!UICONTROL **Tiendas**] > _[!UICONTROL Attributes]_>[!UICONTROL **Producto**]), que muestra el tipo de entrada (como campo de texto, lista desplegable o sí/no) para cada atributo de producto, incluidos los tipos aportados por las extensiones. Esto facilita la identificación y administración de atributos al trabajar con conjuntos de atributos grandes. <!-- ACCS-925 -->

### Personalización del encabezado Responder a para correos electrónicos personalizados

Los comerciantes ahora pueden configurar el encabezado [!UICONTROL **Responder a**] que usa el extremo [POST /rest/V1/custom-email/send](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/), de modo que las respuestas de los clientes se puedan enrutar a una dirección diferente que el remitente. <!-- ACCS-1037 -->

### Vea los precios de nivel en la página de edición del producto en entornos de catálogo compartidos grandes

Los comerciantes con un gran número de catálogos compartidos ahora pueden obtener acceso a la ficha [!UICONTROL **Precios de nivel**] de solo lectura en la página de edición de productos de [!DNL Commerce Admin]. <!-- CCSAAS-4922 -->

### Mejoras y correcciones de errores

En esta versión se incluyen las siguientes mejoras, optimizaciones y correcciones de errores seleccionadas:

* Se ha corregido un problema en el cual el extremo REST de POST `V1/async/custom-email/send` devolvía un error de validación `UnstructuredArray`. El extremo asincrónico ahora funciona de manera consistente con el extremo POST sincrónico `V1/custom-email/send`. <!-- ACCS-921 -->

* Se corrigió un problema en el cual los atributos serializables personalizados en entidades como Company se borraban de forma involuntaria al actualizar la entidad a través de REST sin incluir los atributos personalizados en la carga útil. Los atributos personalizados ahora se conservan cuando no se proporcionan. <!-- ACCS-946 -->

* Se ha resuelto un error &quot;el consumidor no está autorizado&quot; que podía impedir los inicios de sesión de GraphQL invitado cuando el encabezado `X-Adobe-Company` estaba presente en la solicitud. <!-- ACCS-949 -->

* Se ha corregido un problema en el cual al editar o eliminar una compañía en [!DNL Commerce Admin] se podía producir el error &quot;No existe esa entidad&quot; después de asignar un cliente a la compañía a través del extremo REST PUT `V1/customers/companies`. <!-- ACCS-856 -->

* Se ha resuelto un problema con los estados de cuadrícula de pedidos de ventas obsoletos. <!-- CCSAAS-4915 -->

* Se ha corregido un problema en [!DNL Commerce Admin] por el cual los archivos adjuntos como ejemplos y vínculos en productos descargables devolvían un error de `404` al acceder desde la página de edición del producto. <!-- CCSAAS-4394 -->

* Se ha corregido el error &quot;Undefined array key &#39;simple_sku&#39;&quot; que se podía producir al crear un envío para un pedido que contenía productos configurables. <!-- CCSAAS-4877 -->

* La consulta de GraphQL `guestOrderByToken` ahora devuelve un mensaje de error más informativo cuando se llama con un token mal formado, en lugar de un error interno del servidor. <!-- CCSAAS-4921 -->

* La consulta de GraphQL `customer` devuelve ahora un mensaje de error más informativo cuando no se pueden cargar los pedidos de los clientes. <!-- ACCS-867 -->

* El extremo REST GET `V1/customers/{customerId}` ahora devuelve el campo de configuración `assistance_allowed`. <!-- USF-4132 -->

>[!ENDSHADEBOX]

## #1 de la versión de mayo de 2026

[!BADGE Producción]{type=Neutral tooltip="Los elementos enumerados están disponibles actualmente en entornos de producción."}

Los siguientes elementos se lanzaron a los entornos de producción el 7 de mayo de 2026.

>[!BEGINSHADEBOX]

### Omitir reCAPTCHA para la autenticación OTP mediante programación

Una nueva opción de configuración le permite omitir la validación de reCAPTCHA para la mutación de GraphQL [`exchangeOtpForCustomerToken`](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/exchange-otp-customer-token). Esto permite flujos de trabajo de punchout B2B. El intercambio de contraseña única (OTP) se inicia mediante programación sin una entrada de formulario, lo que hace innecesaria la validación de reCAPTCHA. Esta capacidad se basa en la característica [inicio de sesión con código único](https://experienceleague.adobe.com/es/docs/commerce-admin/customers/customer-accounts/manage/login-as-customer){target="_blank"} introducida en la versión de marzo de 2026. La mutación `exchangeOtpForCustomerToken` sigue precisando reCAPTCHA de forma predeterminada cuando reCAPTCHA está habilitado para el inicio de sesión de clientes. Póngase en contacto con el administrador de satisfacción del cliente de Adobe Commerce para activar esta opción. <!-- ACCS-850 -->

### Editar pedidos parcialmente facturados

El botón [!UICONTROL **Editar**] está ahora disponible en la pantalla [!UICONTROL **Vista de pedidos**] para pedidos parcialmente facturados, lo que proporciona a los comerciantes mayor flexibilidad para modificar pedidos que aún están en curso. Anteriormente, no se podían editar los pedidos con facturas, incluso cuando quedaban artículos sin facturar. Siempre que cualquier artículo del pedido se pueda seguir facturando, el pedido se puede editar. Los comerciantes con integraciones personalizadas que dependan de la restricción de edición anterior deben revisar sus flujos de trabajo. <!-- ACCS-849 -->

### Mejoras y correcciones de errores

En esta versión se incluyen las siguientes mejoras, optimizaciones y correcciones de errores seleccionadas:

* Se ha corregido un problema en el cual el atributo de extensión `stock_item` no se devolvía en el extremo de lista de API REST `GET /V1/products`. La respuesta ahora coincide con el contrato de API documentado. <!-- ACCS-819 -->

* Se ha corregido un problema en el cual los vínculos de restablecimiento de contraseña en correos electrónicos devolvían un error 404. <!-- ACCS-797 -->

* Se ha mejorado el rendimiento de las consultas del historial de pedidos para las empresas que utilizan filtros de intervalo de fechas. <!-- ACCS-859 -->

* Se ha corregido un problema en el cual los usuarios de la compañía B2B podían ver solicitudes de igual a igual desde antes de que un usuario se uniera a la compañía. <!-- ACCS-859 -->

* Se han resuelto problemas de tiempo de espera de desprotección que podrían afectar el rendimiento de la API REST al cargar presupuestos con `trigger_recollect` habilitado. <!-- CCSAAS-4904 -->

* Se corrigieron problemas de carga de página que podrían producirse después de enviar un pedido en [!DNL Commerce Admin]. <!-- CCSAAS-4413 -->

* Se ha corregido un problema en el cual los pedidos con la misma marca de tiempo podían mostrar información de estado de pedidos obsoleta en la cuadrícula del pedido de ventas. <!-- CCSAAS-4890 -->

>[!ENDSHADEBOX]

## Abril de 2026: #3 de la versión

[!BADGE Producción]{type=Neutral tooltip="Los elementos enumerados están disponibles actualmente en entornos de producción."}

Los siguientes elementos se lanzaron a los entornos de producción el 27 de abril de 2026.

>[!BEGINSHADEBOX]

### Mejoras y correcciones de errores

En esta versión se incluyen las siguientes mejoras, optimizaciones y correcciones de errores seleccionadas:

* Se agregó el extremo de la API REST `GET /V1/order-statuses` para recuperar todos los estados de pedidos configurados con sus asignaciones de estado. <!-- CEXT-6100 -->

* Se ha resuelto un problema que provocaba que `custom_attributes` para entidades como Pedido, Carro de compras, Factura, Nota de crédito y Compañía no se mostraran en el esquema REST. <!-- CCSAAS-4818 -->

* Se han resuelto errores de procesamiento de mensajes duplicados (`MessageLockException`) en el consumidor de API masivo y asincrónico. <!-- CCSAAS-4805 -->

* Los atributos de producto de número ahora se representan como filtros de rango de/a en la cuadrícula de producto [!DNL Commerce Admin] cuando el atributo está habilitado para las opciones de filtro. <!-- ACCS-761 -->

* Se corrigió un problema en el cual los correos electrónicos de recordatorio de abandono del carro de compras no mostraban imágenes de productos al usar [!DNL AEM Assets]. <!-- ACCS-798 -->

* Se ha corregido un problema en el cual podía aparecer un error falso de &quot;tamaño máximo de carga&quot; al agregar archivos, muestras o vínculos a productos descargables. <!-- ACCS-813 -->

* Se ha corregido un problema en el cual al guardar un producto asignado a varios catálogos compartidos se podía producir un error. <!-- ACCS-788 -->

* Se ha corregido un problema en el cual la consulta del historial de pedidos podía ser lenta y provocar errores de memoria insuficiente en la base de datos para empresas con muchos pedidos. <!-- ACCS-808 -->

* Se corrigió un problema en el cual la validación del archivo de importación podría fallar. <!-- CCSAAS-4364 -->

* Se ha eliminado la configuración de **[!UICONTROL Recently Viewed/Compared Products]** de la sección **[!UICONTROL Catalog]** en **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**, ya que no es compatible con el administrador de [!DNL Adobe Commerce as a Cloud Service]. <!-- ACCS-793 -->

>[!ENDSHADEBOX]

## Abril de 2026: #2 de la versión

[!BADGE Producción]{type=Neutral tooltip="Los elementos enumerados están disponibles actualmente en entornos de producción."}

<!-- [!BADGE Sandbox]{type=Caution tooltip="The items listed are currently only available in Sandbox environments. Adobe makes new releases available in Sandbox environments first to provide time to test upcoming changes before the release is available on Production environments."} -->

Los siguientes elementos se lanzaron a los entornos de producción el 16 de abril de 2026.

>[!BEGINSHADEBOX]

### Implementar totales de presupuesto personalizados con webhooks

El `plugin.magento.out_of_process_totals_collector.api.get_total_modifications.execute` [gancho web](https://developer.adobe.com/commerce/extensibility/webhooks/) ya está disponible en [!DNL Adobe Commerce as a Cloud Service]. Utilícela para implementar modificaciones de totales de presupuestos personalizados mediante la extensibilidad fuera de proceso. <!-- CEXT-5896 -->

### Reglas de recordatorio de correo electrónico reutilizables (experimental)

>[!IMPORTANT]
>
>Esta función es experimental y debe habilitarse poniéndose en contacto con el administrador de éxito del cliente de Adobe Commerce o creando un ticket de asistencia.

[Las reglas de recordatorio de correo electrónico](https://experienceleague.adobe.com/es/docs/commerce-admin/marketing/communications/email-reminders/email-reminder-rules#rule-repeatability) ahora admiten una configuración opcional de reutilización de reglas que permite que la misma regla se vuelva a aplicar a un cliente después de que ya no se aplique la condición de déclencheur original.

Por ejemplo, si un cliente abandona un carro de compras, completa la compra y posteriormente abandona un carro de compras nuevo, la regla puede almacenar déclencheur de nuevo. Sin esta configuración, un cliente que borra la déclencheur original se excluye permanentemente de futuras coincidencias de la misma regla.

### Ver el informe Transacciones de Servicios de Pago

Si tiene [[!DNL Payment Services]](https://experienceleague.adobe.com/es/docs/commerce/payment-services/get-started/production) habilitado, la [interfaz de usuario del panel](../payment-services/payments-home.md) ya está disponible en [!DNL Commerce Admin], lo que proporciona acceso al [informe de transacciones](../payment-services/reporting.md#transactions-report-view) para ver y administrar transacciones de pago. <!-- PAY-6510 -->

### Mejoras y correcciones de errores

En esta versión se incluyen las siguientes mejoras, optimizaciones y correcciones de errores seleccionadas:

* Se ha corregido un error 500 en la página de empresas de asignación de catálogos compartidos que se podía producir al usar catálogos compartidos grandes con la interfaz de usuario de administración de SDK. <!-- CCSAAS-4783 -->

* Se ha corregido un problema en el cual los clientes de la compañía no podían ver sus propios pedidos si estos se realizaban antes de que el cliente se asignara a la compañía. <!-- ACCS-746 -->

>[!ENDSHADEBOX]

## Abril de 2026

[!BADGE Producción]{type=Neutral tooltip="Los elementos enumerados están disponibles actualmente en entornos de producción."}

Los siguientes elementos se lanzaron a los entornos de producción el 1 de abril de 2026.

>[!BEGINSHADEBOX]

### Añadir archivos a los productos

[!DNL Adobe Commerce as a Cloud Service] ahora admite [agregar archivos a productos](./product-files.md) mediante atributos de producto de tipo de archivo. Puede cargar archivos manualmente en la página de edición del producto, mediante programación a través de la API de REST o de forma masiva proporcionando direcciones URL externas en CSV. <!-- ACCS-535, ACCS-565 -->

### Comprobación del estado de suscripción de alertas de precios y cotizaciones mediante GraphQL

Las nuevas consultas de GraphQL, [`isSubscribedProductAlertStock`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/is-subscribed-product-alert-stock){target="_blank"} y [`isSubscribedProductAlertPrice`](https://developer.adobe.com/commerce/webapi/graphql/schema/products/queries/is-subscribed-product-alert-price){target="_blank"}, permiten a las tiendas determinar si un comprador ya está suscrito a las alertas de existencias o precios de un producto. <!-- ACCS-334 -->

### Crear atributos de producto numéricos que admitan valores negativos

Un nuevo `numeric` [tipo de entrada de atributo de producto](https://experienceleague.adobe.com/es/docs/commerce-admin/catalog/product-attributes/attributes-input-types) permite a los comerciantes crear atributos decimales que admitan valores negativos. <!-- ACCS-600 -->

### Consultar la configuración de reCAPTCHA para varios formularios en una solicitud de GraphQL

La consulta [`recaptchaFormConfigs`](https://developer.adobe.com/commerce/webapi/graphql/schema/store/queries/recaptcha-form-configs) puede devolver detalles de configuración para varios tipos de formulario en una única solicitud. <!-- ACCS-628 -->

### Ver todos los pedidos de la compañía con un nuevo permiso B2B

Un nuevo `view_all_company_orders` [rol de compañía](https://developer.adobe.com/commerce/webapi/rest/b2b/roles) permite a los clientes de empresa B2B ver todos los pedidos dentro de su compañía, incluidos los pedidos históricos creados por usuarios administradores. <!-- ACCS-675 -->

### Mejoras y correcciones de errores

En esta versión se incluyen las siguientes mejoras, optimizaciones y correcciones de errores seleccionadas:

* Ahora puede filtrar los resultados de la API REST de pedidos y empresas utilizando atributos personalizados aplicables, admitiendo escenarios como búsquedas de pedidos con alcance de empresa. <!-- ACCS-633 -->

* Se ha resuelto un error que podía aparecer en la consola del desarrollador del explorador. <!-- CCSAAS-4650 -->

* Se ha corregido un error que se podía producir al cancelar un pedido de invitado con comentarios de pedido. <!-- ACCS-674 -->

* Se ha corregido un error que se podía producir al agregar un producto agrupado con muchos artículos asociados a una lista de solicitudes. <!-- ACCS-627 -->

>[!ENDSHADEBOX]

## Marzo de 2026: #2 de la versión

[!BADGE Producción]{type=Neutral tooltip="Los elementos enumerados están disponibles actualmente en entornos de producción."}

Los siguientes elementos se lanzaron a los entornos de producción el 24 de marzo de 2026.

>[!BEGINSHADEBOX]

### Iniciar sesión como cliente utilizando códigos de un solo uso

Los administradores ahora pueden generar [códigos de una sola vez](https://experienceleague.adobe.com/es/docs/commerce-admin/customers/customer-accounts/manage/login-as-customer) para la suplantación de clientes mediante la API [!DNL Commerce Admin] y REST. El código de una sola vez se puede intercambiar por un token de acceso de cliente a través de las mutaciones de GraphQL `generateCustomerToken` o `exchangeOtpForCustomerToken`, lo que permite flujos sin contraseña de &quot;Iniciar sesión como cliente&quot; para escenarios de compras asistidas por el vendedor. <!-- ACCS-404 -->

Para obtener instrucciones sobre cómo implementar esta característica mediante API, consulte la [API de REST](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/login-as-customer/) y la [documentación de GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/generate-token).

### Administrar cuentas de tarjetas de regalo mediante la API de REST

Ahora se pueden crear, actualizar, eliminar y consultar [cuentas de tarjeta regalo](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/gift-card-accounts/) a través de la API de REST. Además, la compatibilidad con la importación masiva de JSON está disponible a través del extremo `/V1/import/json`, lo que permite que las integraciones de terceros sincronicen tarjetas regalo mediante programación. <!-- ACCS-476 -->

### Déclencheur de correos electrónicos transaccionales mediante la API de REST

Un nuevo extremo de API de REST (`POST /V1/custom-email/send`) le permite [almacenar en déclencheur los mensajes de correo electrónico transaccionales](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/custom-email/) bajo demanda especificando una ID de plantilla de correo electrónico, un correo electrónico de destinatario y variables de plantilla. La API admite matrices anidadas como variables de plantilla para contenido de correo electrónico complejo. <!-- ACCS-325, ACCS-481 -->

### Suscríbete al webhook get-rates de envío fuera de proceso

El webhook `plugin.out_of_process_shipping_methods.api.shipping_rate_repository.get_rates` está ahora disponible en la lista de webhooks de administración de [!DNL Adobe Commerce as a Cloud Service]. Úselo para implementar [métodos de envío personalizados](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-use-cases#shipping-methods). <!-- ACCS-478 -->

### Cargar PDF y otros archivos mediante atributos de producto

Un nuevo &quot;archivo&quot; [Tipo de entrada de atributo](https://experienceleague.adobe.com/es/docs/commerce-admin/catalog/product-attributes/attributes-input-types) le permite crear conjuntos de atributos en los que puede cargar archivos, como PDF, en productos individuales. Para configurar las extensiones de archivo permitidas y el tamaño máximo de archivo, vaya a [!UICONTROL **Tiendas**] > [!UICONTROL **Configuración**] > [!UICONTROL _Catálogo_] > [!UICONTROL **Atributos de archivo de producto**]. <!-- ACCS-535, ACCS-565 -->

### Configurar atributos personalizados de la empresa

Los administradores ahora pueden administrar los atributos personalizados de la compañía en la página Editar compañía de [!DNL Commerce Admin]. Los atributos personalizados se pueden configurar, guardar y validar desde la interfaz de usuario de administración de [!DNL Adobe Commerce as a Cloud Service].

Para configurar los atributos personalizados de la compañía, vaya a [!UICONTROL **Clientes**] > [!UICONTROL **Compañías**] y seleccione una compañía para abrir la página de edición. A continuación, seleccione la ficha [!UICONTROL **Atributos personalizados**] para agregar nuevos atributos.
<!-- ACCS-294 -->

### Suscripción a alertas de precios y acciones a través de GraphQL

Las tiendas EDS ahora funcionan con [alertas de precios y existencias](https://experienceleague.adobe.com/es/docs/commerce-admin/inventory/configuration/product-alerts/alert-setup). <!-- ACCS-334 -->

Además, hay varias mutaciones nuevas en GraphQL para suscribirse y cancelar la suscripción a alertas de precios y acciones:

+++Nuevas mutaciones de GraphQL

```graphql
mutation {
  subscribeProductAlertStock(input: { sku: "ADB111" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertStock(input: { sku: "ADB111" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertStockAll {
    success
    message
  }
}
```

```graphql
mutation {
  subscribeProductAlertPrice(input: { sku: "ADB112" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertPrice(input: { sku: "ADB115" }) {
    success
    message
  }
}
```

```graphql
mutation {
  unsubscribeProductAlertPriceAll {
    success
    message
  }
}
```

+++

### Mejoras y correcciones de errores

En esta versión se incluyen las siguientes mejoras, optimizaciones y correcciones de errores seleccionadas:

* El rol de compañía [!UICONTROL Sales] > [!UICONTROL View Orders] ahora funciona según lo esperado. <!-- ACCS-604 -->

* El atributo de extensión de cliente `last_login_at` ahora está disponible a través de la API de REST, lo que permite que las integraciones recuperen la fecha de inicio de sesión más reciente de cada cliente. <!-- ACCS-555 -->

* Se corrigió un problema con las sugerencias del formulario de integración de [!DNL AEM Assets]. <!-- ACCS-209 -->

* Se ha corregido un problema en el cual las acciones de asignación y cancelación de asignación masiva de la empresa en la cuadrícula Catálogo compartido podían provocar un error. <!-- CCSAAS-4614 -->

* Se ha corregido un problema por el cual los precios del carro de compras personalizado se sobrescribían cuando se volvía a agregar el mismo producto al carro de compras con una cantidad o precio personalizado diferente. <!-- ACCS-529 -->

* Los UID de elementos de la lista de solicitudes ahora son coherentes con los UID de elementos del carro de compras y la lista de deseos. <!-- ACCS-349 -->

* Se ha corregido un tiempo de espera de página de edición de producto que podría ocurrir con catálogos compartidos grandes. <!-- CCSAAS-4657 -->

* Se volvieron a habilitar los extremos de la API REST GET `/V1/directory/countries` y GET `/V1/directory/countries/:countryId` para las integraciones de administración, lo que permite a los clientes buscar datos válidos de país y región. <!-- ACCS-518 -->

* Se ha corregido un problema de tiempo de espera que se podía producir en la API de REST cuando un usuario tenía un catálogo compartido grande. <!-- ACCS-4657 -->

* Se ha corregido un problema en el cual las empresas B2B bloqueadas aún podían agregar productos al carro de compras. <!-- ACCS-552 -->

* Si tiene una gran cantidad de datos en las cuadrículas del cliente o de la empresa, los botones de exportación ya no están disponibles para evitar errores. <!-- ACCS-320 -->

* Se ha corregido un problema en el cual los tamaños de archivo adjuntos no se mostraban correctamente. <!-- ACCS-566 -->

* Se corrigió un problema con la creación y eliminación de tipos de atributos &quot;Archivo&quot; en [!DNL Commerce Admin]. <!-- ACCS-605, ACCS-606 -->

>[!ENDSHADEBOX]


## Marzo de 2026: #1 de la versión

[!BADGE Producción]{type=Neutral tooltip="Los elementos enumerados están disponibles actualmente en entornos de producción."}

Los elementos siguientes se lanzaron a los entornos de producción de [!DNL Adobe Commerce as a Cloud Service] el 9 de marzo de 2026.

>[!BEGINSHADEBOX]

### Tutoriales y herramientas de codificación de App Builder AI

Ahora puede usar la [herramienta para desarrolladores de programación de IA](https://developer.adobe.com/commerce/extensibility/developer-agent/coding-tools/){target="_blank"} para crear nuevas aplicaciones de [!DNL App Builder] y convertir las extensiones de PHP de [!DNL Adobe Commerce] existentes en aplicaciones de [!DNL App Builder]. Los siguientes tutoriales están disponibles para demostrar cómo utilizar las herramientas:

* [Requisitos previos del tutorial](./tutorials/tutorial-prerequisites.md)
* [Tutorial de extensión de clasificaciones](./tutorials/ratings-extension.md)
* [Tutorial de extensión de métodos de envío](./tutorials/shipping-method-extension.md)

### Acceso a la administración de aplicaciones de App Builder mediante el administrador

[!DNL Commerce Admin] ahora incluye un elemento de menú que se vincula a [Administración de aplicaciones](https://developer.adobe.com/commerce/extensibility/app-management/){target="_blank"}, un shell unificado para administrar [!DNL App Builder] aplicaciones asociadas con la instancia de Commerce. Esta adición se basa en la última actualización de SDK de la IU de administración. <!-- CEXT-5755 -->

### Solicitar cambio de límite de creación de entidad

El límite del número de sitios web, tiendas y vistas de tiendas estaba limitado anteriormente a 50. Ahora puede enviar una [solicitud de soporte](https://experienceleague.adobe.com/home?lang=es&support-tab=home#support) para modificar estos límites, si es necesario. <!-- ACCS-398 -->

### Personalizar mensajes de autenticación de tienda con códigos de error estructurados

La mutación de GraphQL [`generateCustomerToken` &#x200B;](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/generate-token){target="_blank"} ahora devuelve códigos de error escritos junto con mensajes de error, lo que permite que las tiendas muestren mensajes específicos de la interfaz de usuario por motivo de error. Los códigos de error disponibles incluyen: `CUSTOMER_MISSING_EMAIL`, `CUSTOMER_MISSING_PASSWORD`, `CUSTOMER_SIGN_IN_INCORRECT_OR_LOCKED`, `CUSTOMER_ACCOUNT_NOT_CONFIRMED` y `CUSTOMER_GENERIC_ERROR`. <!-- ACCS-301 -->

### Enviar recordatorios automáticos por correo electrónico sobre la inactividad del carro de compras y la lista de deseos

El [módulo de recordatorio de correo electrónico](https://experienceleague.adobe.com/es/docs/commerce-admin/marketing/communications/email-reminders/email-reminder-rules) (`Magento_Reminder`) está ahora activo en [!DNL Adobe Commerce as a Cloud Service]. Permite a los comerciantes crear reglas de recordatorio automatizadas que almacenan en déclencheur los correos electrónicos enviados a los clientes en función de la inactividad del carro de compras y la lista de deseos. <!-- CCSAAS-4597 -->

### Suscribirse al webhook de eventos de eliminación de categorías

El webhook `observer.catalog_category_delete_before` ya está disponible en [!DNL Adobe Commerce as a Cloud Service]. Utilícela para ejecutar la lógica antes de eliminar una categoría. <!-- CEXT-5862 -->

### Rastrear pedidos de invitados realizados con un correo electrónico registrado

Una nueva configuración opcional en el nivel de tienda permite a los clientes [hacer un seguimiento de los pedidos de los invitados](https://experienceleague.adobe.com/es/docs/commerce-admin/stores-sales/point-of-purchase/checkout/checkout-guest#allow-guest-order-access-for-registered-emails) que hayan hecho. Esto se aplica si el pedido se realizó usando una dirección de correo electrónico que coincida con una cuenta de cliente registrada. <!-- ACCS-289 -->

### Mejoras y correcciones de errores

En esta versión se incluyen las siguientes mejoras, optimizaciones y correcciones de errores seleccionadas:

* Se ha corregido un problema en el cual algunos administradores de organización podían acceder incorrectamente a instancias de inquilino sin tener derecho de por inquilino. <!-- ACCS-335 -->

* Se ha corregido un problema que podía cerrar la sesión de un usuario de [!DNL Commerce Admin] al realizar cambios en un catálogo compartido. <!-- ACCS-318 -->

* Se ha corregido un problema que causaba que algunos campos de webhooks se mostraran incorrectamente en la interfaz de usuario de [!DNL Commerce Admin]. <!-- CEXT-5874 -->

>[!ENDSHADEBOX]

## Febrero de 2026: #2 de la versión

[!BADGE Producción]{type=Neutral tooltip="Los elementos enumerados están disponibles actualmente en entornos de producción."}

Los elementos siguientes se lanzaron a los entornos de producción de [!DNL Adobe Commerce as a Cloud Service] el 24 de febrero de 2026.

>[!BEGINSHADEBOX]

### Envío de campos de contexto con eventos de comercio

[!DNL Adobe Commerce as a Cloud Service] ahora admite [campos de contexto](https://developer.adobe.com/commerce/extensibility/events/context-fields) en las cargas de eventos, lo que le permite incluir datos que no forman parte del evento de forma predeterminada. <!-- CEXT-5713 -->

### Suscribirse a eventos de guardado de elementos de presupuesto usando un nuevo webhook

El webhook `observer.sales_quote_item_save_before` ya está disponible en [!DNL Adobe Commerce as a Cloud Service]. Utilícela para ejecutar la lógica antes de guardar un elemento de oferta. <!-- ACCS-346 -->

### Mejoras y correcciones de errores

En esta versión se incluyen las siguientes mejoras, optimizaciones y correcciones de errores seleccionadas:

* Se ha corregido un error que podría provocar problemas de visualización en la lista de productos [!DNL Commerce Admin]. La lista de productos ahora limita el número de catálogos compartidos mostrados para mejorar el rendimiento. <!-- CCSAAS-1242 -->

* Se ha corregido un error de GraphQL que podía impedir la adición de tarjetas de regalo personalizables al carro de compras. <!-- ACCS-313 -->

>[!ENDSHADEBOX]

## Febrero de 2026: #1 de la versión

[!BADGE Producción]{type=Neutral tooltip="Los elementos enumerados están disponibles actualmente en entornos de producción."}

Los elementos siguientes se lanzaron a los entornos de producción de [!DNL Adobe Commerce as a Cloud Service] el 10 de febrero de 2026.

>[!BEGINSHADEBOX]

### Personalización de los métodos de envío y visualización de informes de administración

Se realizaron las siguientes mejoras en [!DNL Commerce Admin]:

* Se mejoró la carga del gancho web de envío [fuera de proceso](https://developer.adobe.com/commerce/extensibility/starter-kit/checkout/shipping-use-cases#payload) para incluir los atributos personalizados de la dirección de envío. Este cambio permite a los comerciantes implementar métodos de envío personalizados. <!-- ACCS-235 -->

* Se ha agregado acceso a los informes de administración, incluidos los informes de [Clientes](https://experienceleague.adobe.com/es/docs/commerce-admin/start/reporting/customer-reports), [Marketing](https://experienceleague.adobe.com/es/docs/commerce-admin/start/reporting/marketing-reports), [Productos](https://experienceleague.adobe.com/es/docs/commerce-admin/start/reporting/product-reports) y [Ventas](https://experienceleague.adobe.com/es/docs/commerce-admin/start/reporting/sales-reports). <!-- CCSAAS-3085 -->

>[!NOTE]
>
>Los informes que no están disponibles en [!DNL Adobe Commerce as a Cloud Service] están etiquetados como solo PaaS ([!BADGE Solo PaaS]{type=Informative url="https://experienceleague.adobe.com/es/docs/commerce/user-guides/product-solutions" tooltip="Se aplica solo a proyectos de Adobe Commerce en la nube (infraestructura PaaS administrada por Adobe) y a proyectos locales."}).

### Capturar importes de facturas personalizadas mediante la API de REST

La API de facturas ahora admite [importes de captura personalizados](https://experienceleague.adobe.com/es/docs/commerce-admin/stores-sales/order-management/invoices#custom-capture-amounts) mediante atributos de extensión. <!-- ACCS-186, ACCS-197, ACCS-143 -->

>[!NOTE]
>
>Debido a restricciones legales, la cantidad de captura personalizada solo está disponible en la región de América del Norte (NA) y otras regiones donde se permite la captura excesiva de pago.

### Mejoras y correcciones de errores

En esta versión se incluyen las siguientes mejoras, optimizaciones y correcciones de errores seleccionadas:

* Se ha corregido el filtro Cuadrícula de cupones para mostrar todos los cupones personalizados creados mediante la API o mediante la importación. <!-- CCSAAS-4509 -->

* Se ha corregido un problema en [!DNL Storefront Compatibility B2B Package] en el cual la mutación `setNegotiableQuoteShippingAddress` no guardaba las direcciones introducidas manualmente en la libreta de direcciones del cliente, incluso cuando `save_in_address_book` se había establecido en `true`. <!-- LYNX-1031 -->

<!-- The above change will also be covered by the B2B changelog published on February 13, 2026. -->

* Se ha resuelto un problema en el cual las imágenes de producto no se mostraban correctamente en [!DNL Edge Delivery Services] debido a valores `no_selection` dañados en atributos personalizados relacionados con funciones de recurso. <!-- ACAP-1206 -->

* Se ha resuelto un problema que impedía que las cuentas de usuario federadas con valores de nombre o apellido nulos accedieran al administrador de Commerce. <!-- ACCS-200 -->

* Se ha simplificado la configuración del Selector de recursos al proporcionar automáticamente ID de cliente IMS específicos de la región. Los comerciantes ya no necesitan enviar vales de soporte para configurar el Selector de recursos para asignar imágenes de categoría de producto con los recursos. El sistema ahora utiliza automáticamente los ID de cliente de IMS específicos basados en la región de Commerce. <!-- ACCS-175 -->

* Varias mejoras de rendimiento y optimización. <!-- CCSAAS-4485, CCSAAS-4497, ACCS-196 -->

>[!ENDSHADEBOX]

## Enero de 2026

[!BADGE Producción]{type=Neutral tooltip="Los elementos enumerados están disponibles actualmente en entornos de producción."}

Los elementos siguientes se lanzaron a los entornos de producción de [!DNL Adobe Commerce as a Cloud Service] el 20 de enero de 2026.

>[!BEGINSHADEBOX]

### Complementos de B2B

Se han realizado los siguientes cambios en los componentes desplegables B2B:

* [!DNL Commerce Storefront on Edge Delivery Services] ahora incluye [componentes integrados B2B](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/). Ya están disponibles los siguientes complementos B2B:

  * **[Administración de la empresa](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/company-management/)**: habilita la administración de perfiles de empresa y permisos basados en roles para tiendas Adobe Commerce.
  * **[Conmutador de empresa](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/company-switcher/)**: proporciona un componente de interfaz de usuario para que los usuarios cambien entre varias empresas con las que están asociados.
  * **[Pedidos de compra](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/purchase-order/)**: administra los flujos de trabajo de los pedidos de compra, las reglas de aprobación y el historial de pedidos de compra de las transacciones B2B.
  * **[Administración de ofertas](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/quote-management/)**: habilita ofertas negociables para clientes B2B con flujos de trabajo de solicitud de ofertas, negociación y aprobación.
  * **[Listas de solicitudes](https://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/requisition-list/)**: proporciona herramientas para crear y administrar listas de solicitudes para compras repetidas y pedidos masivos.

* Se ha lanzado el paquete de compatibilidad de B2B Storefront. Este paquete mejora el esquema de GraphQL B2B [!DNL Adobe Commerce] para ayudar a mejorar el desarrollo en los sistemas B2B.

<!-- 
* [!DNL Commerce Storefront on Edge Delivery Services] now includes [B2B drop-in components](http://experienceleague.adobe.com/en/tools/commerce-storefront/dropins-b2b/). For a complete list of available B2B drop-in blocks, refer to the [storefront documentation](http://experienceleague.adobe.com/en/tools/commerce-storefront/merchants/b2b-commerce-blocks/).

* Released the [B2B Storefront Compatibility Package](https://experienceleague.adobe.com/en/tools/commerce-storefront/setup/configuration/storefront-compatibility-b2b/). This package enhances the [!DNL Adobe Commerce] B2B GraphQL schema to help improve development on B2B systems. 
-->

### Vínculos a rastreadores de envío externos en los que puede hacer clic

Transforme los números de seguimiento de envío incluidos en los correos electrónicos de comprador de texto sin formato en vínculos en los que se puede hacer clic al [habilitar las direcciones URL de seguimiento personalizadas](https://experienceleague.adobe.com/es/docs/commerce-admin/stores-sales/delivery/shipping-settings#shipment-tracking-urls). Esta característica es compatible con USPS, UPS, FedEx y DHL. <!-- See PR #716 in commerce-admin -->

### Compatibilidad con Google reCAPTCHA Enterprise

Las tiendas de [!DNL Adobe Commerce as a Cloud Service] ahora admiten [reCAPTCHA Enterprise](https://experienceleague.adobe.com/es/docs/commerce-admin/systems/security/captcha/security-google-recaptcha-enterprise). Esta función ofrece protección avanzada para bots mediante el uso del análisis de riesgo adaptable y el aprendizaje automático para distinguir con precisión a los usuarios humanos de los bots automatizados. Refuerza la seguridad del sitio, evita actividades fraudulentas y reduce el spam y el abuso para mantener una experiencia de compra fiable. <!-- CCSAAS-4242 -->

### Acceso de administrador específico de instancia

Ahora puede [asignar acceso de usuarios](./user-management.md#add-users) a instancias individuales de [!DNL Adobe Commerce as a Cloud Service] en Admin Console. <!-- CCSAAS-4337 -->
<!-- See PR #332 -->

### Observabilidad

Si usa [!DNL App Builder], puede obtener una visibilidad más profunda de su instancia de [!DNL Adobe Commerce as a Cloud Service] con la [observabilidad de OpenTelemetry](https://developer.adobe.com/commerce/extensibility/observability/), ahora disponible automáticamente. OpenTelemetry proporciona métricas, registros y seguimientos para ayudarle a supervisar el rendimiento, solucionar problemas más rápido y optimizar su tienda. Esta capacidad permite obtener información proactiva sobre el estado del sistema y mejora la fiabilidad para sus clientes.

>[!NOTE]
>
>La observabilidad de OpenTelemetry requiere el uso de [!DNL App Builder] u otras ofertas de extensibilidad fuera de proceso (OOPE).

### Precio de nivel para reglas de precios de catálogo

Ahora puede combinar descuentos de precios por niveles con descuentos de reglas de catálogo mediante [reglas de precios de catálogo](https://experienceleague.adobe.com/es/docs/commerce-admin/catalog/products/pricing/product-price-tier#enable-tier-pricing-for-catalog-price-rules). Esta mejora le permite crear estrategias de precios más dinámicas y competitivas, recompensando las compras masivas y aplicando descuentos promocionales al mismo tiempo. El resultado es una mayor flexibilidad para atraer clientes, aumentar el valor del pedido y dirigir las conversiones.<!-- See PR #708 in commerce-admin -->

### Mejoras y correcciones de errores

En esta versión se incluyen las siguientes mejoras, optimizaciones y correcciones de errores seleccionadas:

* Se ha resuelto un error que se podía producir al cargar un archivo en S3. <!-- CCSAAS-4189 -->

* Se ha resuelto un error `User is not entitled to access this instance` que se podía producir al iniciar sesión en el administrador de Commerce o al acceder a la API de REST. <!-- CCSAAS-4324 -->

* Se ha corregido un error que se producía al obtener una vista previa o poner en cola una newsletter desde la cuadrícula Plantilla de newsletter. <!-- CCSAAS-4398 -->

* Se ha corregido un error `404` que se producía al hacer clic en el botón [!UICONTROL **Recargar datos**] en el panel de administración. <!-- CCSAAS-4468 -->

* Se ha resuelto un problema en el cual los atributos personalizados del producto no se actualizaban a través de la API de REST cuando [!DNL AEM Assets integration] estaba habilitado y el producto tenía imágenes. <!-- ACAP-1178 -->

* Varias mejoras de rendimiento y optimización.
<!-- CCSAAS-4255 -->
<!-- CCSAAS-4233 -->
<!-- CCSAAS-4220 -->
<!-- CCSAAS-4252 -->
<!-- CCSAAS-4330 -->
<!-- CCSAAS-3669 -->
<!-- CCSAAS-4462 -->

>[!ENDSHADEBOX]

## Noviembre de 2025

>[!BEGINSHADEBOX]

### Mejoras

* [Administración de usuarios](./user-management.md) — Se ha cambiado el rol de **Administrador de productos** en Admin Console para actualizar automáticamente el acceso de los usuarios al Administrador de Commerce. <!-- CCSAAS-3012 -->

* Se ha agregado la capacidad de cargar y recuperar archivos adjuntos de presupuestos negociables, así como archivos e imágenes asociados con clientes y direcciones de clientes en Amazon S3, usando direcciones URL con firma previa en [GraphQL](https://developer.adobe.com/commerce/webapi/graphql/schema/uploads/) y [REST](https://developer.adobe.com/commerce/webapi/rest/saas-integrations/s3-uploads/). Con REST, también puede cargar imágenes de categoría. <!-- CCSAAS-3250 -->

* Se agregaron los extremos `POST /V1/customers` y `PUT /V1/customers/{customerId}` a la [API de REST](https://developer.adobe.com/commerce/webapi/rest/reference/) para crear y actualizar clientes. Estos extremos requieren la autorización de IMS. <!-- CCSAAS-3112 -->

* Se ha agregado la mutación [`exchangeOtpForCustomerToken` &#x200B;](https://developer.adobe.com/commerce/webapi/graphql/schema/customer/mutations/exchange-otp-customer-token), que requiere una dirección de correo electrónico y una contraseña de un solo uso (OTP) para el comprador, y a cambio recibe un token de cliente. Esta mutación se utiliza generalmente en situaciones en las que un cliente necesita autenticarse mediante un OTP enviado a su correo electrónico o teléfono.

* Si una dirección definida en la pantalla de configuración [!UICONTROL **Almacenar direcciones de correo electrónico**] en el administrador contiene un valor que termina con `example.com`, Commerce no envía correos electrónicos a esta dirección. En su lugar, el sistema registra que no se ha enviado el correo electrónico.  <!-- CCSAAS-3533 -->

#### Atributos de pedido personalizados

* Los usuarios administradores ahora pueden ver y editar [atributos de pedidos personalizados](https://experienceleague.adobe.com/es/docs/commerce-admin/stores-sales/order-management/orders/order-processing#custom-order-attributes) directamente desde las pantallas Vista de pedidos, Editar y Crear del panel de administración. Esta mejora mejora mejora la administración de los datos de pedidos personalizados creados mediante GraphQL. <!-- CEXT-5044 -->

>[!ENDSHADEBOX]

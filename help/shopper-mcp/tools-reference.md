---
title: Referencia de herramientas del servidor MCP del comprador
description: Revise las herramientas de descubrimiento de productos, administración del carro de compras y cierre de compra que proporciona Shopper MCP Server, con las dependencias y el orden de llamada de cada una.
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: afadc9ce864a922e23ec7931137ee6442e2d87e5
workflow-type: tm+mt
source-wordcount: '997'
ht-degree: 0%
---

# Referencia de herramientas

Shopper MCP Server proporciona herramientas para la detección de productos, la administración del carro de compras, el cierre de compra y los pagos. Las herramientas disponibles dependen de la implementación. Ver [Disponibilidad por implementación](overview.md#availability). La respuesta activa `tools/list` para su conexión es autoritativa.

## Descubrimiento de productos {#product-discovery}

| Herramienta | Finalidad | Dependencia o nota |
| --- | --- | --- |
| `product_search` | Busque productos utilizando una frase, filtros, ordenación y paginación. | Requiere [!DNL Live Search] en [!DNL Adobe Commerce] en la infraestructura en la nube o de forma local. |
| `searchable_attributes` | Códigos de atributo de lista disponibles para filtrar y ordenar. | Requiere [!DNL Live Search] en [!DNL Adobe Commerce] en la infraestructura en la nube o de forma local. Utilice estos códigos de atributos en los filtros de búsqueda. |
| `product_facets` | Devuelve los valores de filtro y los recuentos disponibles para un contexto de búsqueda. | Requiere [!DNL Live Search] en [!DNL Adobe Commerce] en la infraestructura en la nube o de forma local. |
| `search_categories` | Buscar categorías de candidatos para una frase. | Requiere [!DNL Live Search] en [!DNL Adobe Commerce] en la infraestructura en la nube o de forma local. |
| `product_data` | Recupere la información del producto por SKU exacto. | Los datos del catálogo deben estar disponibles. Busque primero si necesita encontrar el SKU. |
| `product_variants` | Recupere variantes y combinaciones de opciones para un producto configurable. | Los datos del catálogo deben estar disponibles. |
| `categories_data` | Recupere una categoría y hasta tres niveles de descendientes por ID de categoría. | Utiliza datos de categoría de Commerce. |
| `product_recommendations` | Recupere unidades de recomendación para un producto y un contexto de página. | Requiere [!DNL Product Recommendations] en [!DNL Adobe Commerce] en la infraestructura en la nube o de forma local. |

## Administración de carrito {#cart-management}

Las herramientas de carro de compras que actúan en un carro de compras conectado requieren la autenticación del comprador. Los flujos del carro de compras de invitados no requieren autenticación.

Para los inquilinos con un cliente OAuth 2.0 en el Registro de MCP, envíe `X-Agent-ID`, `X-Agent-Key` y `X-Session-Id` en su lugar y el MCP obtendrá el token. Ver la [lista completa](./authentication/aco-agent.md#headers) de encabezados requeridos. El MCP puede devolver:

- `auth_required`: abrir `authorizationUrl` y reintentar después de que el gancho web confirme el inicio de sesión
- `session_id_required`
- `agent_auth_required`
- `auth_unavailable`

| Herramienta | Finalidad | Dependencia o nota |
| --- | --- | --- |
| `add_to_cart` | Cree un carro de invitados si es necesario y agregue productos. | Guarde el ID del carro de compras devuelto para operaciones posteriores. |
| `get_cart` | Recupere el contenido del carro de compras, los detalles del artículo y los totales. | Requiere el ID de carro de compras. |
| `remove_from_cart` | Eliminar un elemento del carro de compras por su elemento UID. | Requiere el ID de carro de compras y el UID de artículos. |
| `update_cart_items` | Cambiar cantidades de artículos de carro existentes. Una cantidad de `0` quita el elemento. | Requiere el token de comprador. |
| `merge_guest_cart` | Mueva un carro de invitados al carro de compras después de que el comprador inicie sesión. Si el carro de compras activo del comprador está vacío, el carro de compras del invitado se asigna al comprador y mantiene su estado de cierre de compra (merge_strategy: &quot;assigned&quot;); de lo contrario, los artículos de invitado se combinan en el carro de compras y el carro de compras del invitado se desactiva (merge_strategy: &quot;merged&quot;). | Requiere el token de comprador. |

## Pago y envío {#checkout}

Las herramientas de pago y envío están disponibles para [acceso anticipado](early-access.md) solo en Norteamérica (NA), Unión Europea (UE), Reino Unido (Reino Unido), Singapur (SG) y Australia (AU). Todavía no están disponibles en India (IN) y Japón (JP). Consulte [Disponibilidad regional](early-access.md#regions).

| Herramienta | Finalidad | Dependencia o nota |
| --- | --- | --- |
| `set_guest_email` | Establece la dirección de correo electrónico de un carro de compras de invitados. | Se utiliza para el pago y envío de invitados. |
| `set_shipping_address` | Defina la dirección de envío para el carro de compras. | Necesario antes de recuperar los métodos de envío. |
| `get_available_shipping_methods` | Recupere los métodos de envío para el carro de compras. | Primero establece la dirección de envío. |
| `set_shipping_method` | Select es un método de envío. | Use un método devuelto por `get_available_shipping_methods`. |
| `set_billing_address` | Establece la dirección de facturación o indica que coincide con la dirección de envío. | Necesario antes de recuperar los métodos de pago y realizar un pedido. |
| `get_available_payment_methods` | Recuperar los métodos de pago disponibles para el carro de compras. | Establezca primero la dirección de facturación. |
| `get_payment_configuration` | Enumerar los [[!DNL Payment Services]](/help/payment-services/guide-overview.md) métodos de pago habilitados para una ubicación de tienda, como cierre de compra o carro de compras. Sólo lectura. No necesita un carro de compras. | Requiere [!DNL Payment Services]. Llámelo antes de `create_payment_order` para confirmar que hay un método de cartera habilitado. Si la respuesta incluye un valor `capability`, el método no está habilitado para esa ubicación. |
| `create_payment_order` | Crear un pedido de [!DNL Payment Services] ([!DNL PayPal]) para el carro de compras. | Requiere [!DNL Payment Services]. Llámelo antes de `set_payment_method` para cualquier método de cartera ([!DNL Google Pay], [!DNL Apple Pay] o [!DNL PayPal] botones inteligentes). No es idempotente: cada llamada crea un nuevo orden [!DNL PayPal], por lo que no debe reintentarse después de un tiempo de espera o error hasta que confirme que la llamada anterior ha fallado. |
| `set_payment_method` | Select es una forma de pago. | Utilice un método configurado para la tienda de Commerce. Para un método de billetera [!DNL Payment Services], pase `mp_order_id` y `id` devuelto por `create_payment_order`. |
| `get_payment_order` | Recuperar el estado de un pedido de [!DNL Payment Services] ([!DNL PayPal]). Sólo lectura. | Requiere [!DNL Payment Services]. Confirme que el estado es `APPROVED` antes de llamar a `place_order`. Si el estado sigue siendo `CREATED`, el comprador no ha confirmado el pago y `place_order` falla. |
| `place_order` | Envíe el carro de compras como un pedido. | Irreversible. Requiere artículos del carro de compras, una dirección de facturación y una forma de pago. A menos que el carro de compras sea virtual, también requiere una dirección de envío y un método de envío. |
| `guest_order` | Recupere los detalles del pedido de invitado por número de pedido, correo electrónico y apellidos de facturación. | Los detalles deben coincidir con el orden. |
| `guest_order_by_token` | Recupere los detalles del pedido de invitado mediante el token de pedido que devuelve `place_order`. | Utilícelo en lugar de `guest_order` cuando tenga el token. Funciona en todas las versiones de Commerce, mientras que los campos de búsqueda que `guest_order` necesita difieren entre versiones. |
| `customer_orders` | Recupere primero los pedidos del cliente que ha iniciado sesión, los más recientes o todos los detalles de un pedido por número de pedido. | Requiere el token de comprador. Utilícelo en lugar de `guest_order` para clientes registrados, ya que las búsquedas de pedidos de invitado no devuelven sus pedidos. Devuelve sólo los pedidos de la vista de tienda conectada. |

<!-- TBD (SME): The place_order response example shows only order_number and order_date. Confirm that place_order returns the order token used by guest_order_by_token. Also confirm whether create_payment_order requires the shopper token for guest carts (the source says both "requires the shopper token" and "auth_token can be empty for guest carts"). -->

Las herramientas de pago seleccionan una forma de pago que ya está configurada para la tienda Commerce. [!DNL Payment Services] métodos de cartera utilizan herramientas adicionales. Ver [Configurar [!DNL Google Pay]](payments-integration.md) y [Pedido de llamada para pagos de monedero de servicios de pago](#wallet-payments). Para otras integraciones del procesador de pagos, póngase en contacto con su representante de [!DNL Adobe Commerce].

### Pedido de llamada para pago y envío de invitados {#guest-checkout}

1. Establecer el correo electrónico de invitado con `set_guest_email`.
1. Establecer la dirección de envío con `set_shipping_address`.
1. Recupere los métodos de envío con `get_available_shipping_methods` y después seleccione uno con `set_shipping_method`.
1. Establecer la dirección de facturación con `set_billing_address`.
1. Recupere los métodos de pago con `get_available_payment_methods` y, a continuación, seleccione uno con `set_payment_method`.
1. Revise el carro de compras con el comprador y obtenga su confirmación.
1. Envíe el pedido con `place_order`.

>[!CAUTION]
>
>`place_order` no se puede deshacer. Siempre obtén la confirmación del comprador antes de llamarlo.

### Pedido de llamada para [!DNL Payment Services] pagos de monedero {#wallet-payments}

Para los botones inteligentes [!DNL Google Pay], [!DNL Apple Pay] y [!DNL PayPal], reemplace el paso 5 del orden de llamada de cierre de compra de [invitado](#guest-checkout) por estos pasos:

1. Confirme que el método de la cartera está habilitado con `get_payment_configuration`.
1. Cree un pedido de [!DNL Payment Services] con `create_payment_order` y guarde los `id` y `mp_order_id` devueltos.
1. Pida al comprador que confirme el pago en la cartera.
1. Establece el método de pago con `set_payment_method`. Pasar `mp_order_id` como `payments_order_id` y `id` como `paypal_order_id`.
1. Confirme que el estado del pedido es `APPROVED` con `get_payment_order`.

Luego revise el carro con el comprador y envíe el pedido con `place_order`.

Para obtener un flujo de [!DNL Google Pay] completo, incluidas las llamadas de [!DNL PayPal] que realiza la aplicación y el código de ejemplo, consulte [Configurar [!DNL Google Pay]](payments-integration.md).

<!-- TBD (SME): Confirm whether the shopper confirms the payment in the wallet before or after set_payment_method. -->

## Herramientas personalizadas {#custom-tools}

Las herramientas personalizadas que registre aparecerán en `tools/list` junto con las herramientas predeterminadas. Ver [Crear un servidor de herramientas personalizado](custom-tools/create-server.md).

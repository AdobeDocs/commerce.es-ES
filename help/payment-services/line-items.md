---
title: Elementos de línea de [!DNL Payment Services]
description: Obtenga información acerca de los elementos de línea de [!DNL Payment Services] y cómo ver los elementos de línea en el panel de comerciantes.
feature: Payments, Paas, Saas
role: User
exl-id: f690ff94-f83d-4525-9d52-1dea25a71060
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: de2e2e68-c5d7-4efe-be7b-27528698f06b
    internal-label: Commerce as a Cloud Service
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
feature_v2:
  - id: 3dcbfa9e-51f8-569c-a0e4-7f59098f730f
    internal-label: Payments
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '685'
ht-degree: 0%
---
# Elementos de línea de [!DNL Payment Services]

Los elementos de línea de [!DNL Payment Services] son los elementos incluidos en un pedido. Estos elementos de línea proporcionan información como:

* Detalles del producto
* Cantidad
* Precio (incluidos impuestos, descuentos y otra información relevante)

Esta información es útil para el servicio al cliente, la gestión de pedidos y la facturación adecuada.

## Configurar elementos de línea

[!DNL Payment Services] habilita los elementos de línea de forma predeterminada. Siga estos pasos para establecer su configuración:

1. En la barra lateral _Admin_, vaya a **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.

1. Vaya a **[!UICONTROL Sales]** y seleccione **[!UICONTROL Payment Methods]**.

1. Expanda la sección _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.

1. En la sección _[!UICONTROL Payment Services]_, expanda la sección&#x200B;_[!UICONTROL Line Items]_.

1. Para **[!UICONTROL Line Items Enabled]**, seleccione `Yes` para habilitar (predeterminado) o `No` para deshabilitar elementos de línea.

1. Haga clic en **[!UICONTROL Save Config]** para guardar los cambios.

>[!IMPORTANT]
>
> Si tiene extensiones de terceros que agregan tarifas personalizadas (como tarifas de manejo) a sus pedidos, es posible que tenga que deshabilitar los elementos de línea. [!DNL Payment Services] calcula los artículos de línea en función de los componentes de pedido estándar de Commerce (artículos, impuestos, envíos y descuentos). Las tarifas de terceros que no son reconocidas por [!DNL Payment Services] pueden causar una discrepancia entre el total del artículo de línea y el total del pedido, lo que puede impedir que se complete el cierre de compra.

## Ver elementos de línea

Para consultar artículos de línea:

1. Vaya a su [panel de comerciantes de PayPal](https://www.paypal.com/merchant/){target=_blank}.

1. Haga clic en **Actividad** > **Todas las transacciones**.

1. Select el pedido deseado y vea sus artículos de línea:

   > Ejemplo de elementos de línea en la vista del panel del comprador

   ![Vista de elementos de línea](assets/paypal-shopper-dashboard-line-items-view.png){width="500" zoomable="yes"}

## Atributos de artículos de línea

Los artículos de línea se generan cuando el pedido se realiza a través de Adobe Commerce y la información se envía a PayPal, con los atributos siguientes:

| Atributo | Tipo de datos | Descripción |
| --- | --- | --- |
| `name` | ¡String! | El nombre del elemento. Si un artículo tiene más de una línea debido a varias cantidades o a un problema de redondeo de impuestos, el nombre del artículo sigue siendo el mismo para todas las líneas, pero el precio mostrado puede variar ligeramente debido al redondeo. |
| `unit_amount` | Objeto. | El precio o tarifa del artículo por unidad. Incluye los atributos siguientes: `currency_code` y `value`. |
| `tax` | Objeto | El impuesto de artículo de cada unidad. Incluye los atributos siguientes: `currency_code` y `value`. |
| `quantity` | ¡String! | La cantidad del artículo. Será un número entero. |
| `description` | Cadena | La descripción detallada del artículo. |
| `sku` | Cadena | La unidad de stock (o SKU) del artículo. |
| `url` | Cadena | El `URL` al artículo que se está comprando. Visible para el comprador y utilizado en las experiencias del comprador. |
| `upc` | Objeto | El código de producto universal (o UPC) del artículo. |
| `category` | Cadena | El tipo de categoría de artículo. |

### `unit_amount` atributos

El objeto `unit_amount` contiene los atributos siguientes:

| Atributo | Tipo de datos | Descripción |
| --- | --- | --- |
| `currency_code` | ¡String! | El [código de moneda ISO-4217 de tres caracteres](https://developer.paypal.com/api/codes/currency) que identifica la moneda. |
| `value` | ¡String! | Indica el valor del elemento. `currency_code` determina el número de decimales necesario, si lo hay. |

### `tax` atributos

El objeto `tax` contiene los atributos siguientes:

| Atributo | Tipo de datos | Descripción |
| --- | --- | --- |
| `currency_code` | ¡String! | El [código de moneda ISO-4217 de tres caracteres](https://developer.paypal.com/api/codes/currency) que identifica la moneda. |
| `value` | ¡String! | Indica el valor del elemento. Depende de cada `currency_code` para el número requerido de decimales. |

### `upc` atributos

El objeto `upc` contiene los atributos siguientes:

| Atributo | Tipo de datos | Descripción |
| --- | --- | --- |
| `type` | ¡string! | El tipo UPC. |
| `code` | ¡string! | El código de producto UPC del artículo. |

+++Ejemplo de elementos de línea

```json
{
    "name": "Crown Summit Backpack - 1",
    "unit_amount": {
        "currency_code": "USD",
        "value": "38.50"
    },
    "tax": {
        "currency_code": "USD"
        "value": "3.13"
    },
    "quantity": "1",
    "description": "The Crown Summit Backpack is equally at home in a gym locker, study cube or a pup tent, so be sure yours is packed with books,",
    "sku": "24-MB03",
    "url": "https://magento.test/crown-summit-backpack.html",
    "upc": {
        "type": "UPC-A",
        "code": "000003"
    },
    "category": "PHYSICAL_GOODS"
},
{
    "name": "Crown Summit Backpack - 2",
    "unit_amount": {
        "currency_code": "USD",
        "value": "38.50"
    },
    "tax": {
        "currency_code": "USD",
        "value": "3.14"
    },
    "quantity": "1",
    "description": "The Crown Summit Backpack is equally at home in a gym locker, study cube or a pup tent, so be sure yours is packed with books,",
    "sku": "24-MB03",
    "url": "https://magento.test/crown-summit-backpack.html",
    "upc": {
        "type": "UPC-A",
        "code": "000003"
    },
    "category": "PHYSICAL_GOODS"
}
```

+++

Consulta [Documentación para desarrolladores de PayPal sobre artículos de línea](https://developer.paypal.com/api/orders/v2/definitions/line_item){target=_blank} para obtener más información sobre estos campos y sus limitaciones.

## Administrar elementos de línea

Adobe Commerce [calcula los impuestos en función del importe total de cada fila](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/site-store/taxes/taxes#warning-messages){target=_blank}, lo que puede causar problemas de redondeo si se solicitan varias cantidades del mismo artículo o si se muestran precios que incluyen impuestos en el catálogo. En estos casos, la cantidad total puede dividirse en dos líneas, pero la cantidad equivale al total de artículos pedidos.

> Ejemplo de artículos de línea con problemas de redondeo en la vista del panel de comerciantes

![Vista de elementos de línea](assets/line-items-example.png){width="600" zoomable="yes"}

+++Cálculo de Adobe Commerce de un problema de redondeo en elementos de línea

Los elementos de línea de [!DNL Payment Services] resuelven este problema de redondeo de modo que el valor de `unit_amount` o `unit_tax` corresponda con el importe total del pedido. Un artículo se puede dividir en dos líneas para resolver este problema de redondeo:

* Cuando aparece el problema de redondeo en `unit_amount`, el comerciante ve una diferencia de precio en esta línea adicional.
* Cuando el problema de redondeo aparece en `unit_tax`, no se observará ninguna diferencia en los elementos de línea individuales porque `tax` no se muestra en la cuadrícula, sino únicamente como un total en la parte inferior.

+++

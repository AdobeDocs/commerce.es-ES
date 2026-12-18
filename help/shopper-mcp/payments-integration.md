---
title: Configurar [!DNL Google Pay]
description: Acepte [!DNL Google Pay] a través del servidor MCP del comprador con [!DNL Payment Services], incluido el flujo de pago, los componentes que implementa y el código de ejemplo.
role: Admin, Developer
feature: Storefront, Integration, Payments
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '438'
ht-degree: 0%
---

# Configurar [!DNL Google Pay]

Los compradores pueden pagar con [!DNL Google Pay] en una interfaz web o de chat, o a través de un agente que actúe en su nombre. Shopper MCP Server gestiona el lado Commerce del pago. La aplicación recopila el token [!DNL Google Pay], lo aprueba con [!DNL PayPal] y realiza el pedido.

>[!NOTE]
>
>Las herramientas de pago y envío están en [acceso anticipado](early-access.md). [!DNL Google Pay] a través de Shopper MCP Server está disponible para [!DNL Adobe Commerce] en infraestructura en la nube o de forma local y para [!DNL Adobe Commerce as a Cloud Service], solo en Norteamérica (NA), Unión Europea (UE), Reino Unido (Reino Unido), Singapur (SG) y Australia (AU). Todavía no está disponible en India (IN) y Japón (JP).

## Requisitos previos {#prerequisites}

- [[!DNL Payment Services]](/help/payment-services/guide-overview.md) está incorporado, con [[!DNL Google Pay]](/help/payment-services/payments-options.md#google-pay-button) habilitado.
- La acción de pago [!DNL Google Pay] se ha establecido en **[!UICONTROL Authorize]** o **[!UICONTROL Authorize and Capture]** (**[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**>**[!UICONTROL Sales]**>**[!UICONTROL Payment Methods]**>_[!UICONTROL [!DNL Payment Services]]_ > _[!UICONTROL Google Pay]_). Consulte [Configurar [!DNL Google Pay]](/help/payment-services/configure-admin.md#google-pay).
- Usted es responsable de cumplir con los [!DNL Google Pay] Términos de servicio de la API, la Política de uso aceptable y las directrices de marca.
- La página de cierre de compra se sirve a través de HTTPS.

## Suministrado por el servidor MCP del comprador {#provided}

| Herramienta | Utilice |
| --- | --- |
| `get_payment_configuration` | [!DNL PayPal] ID de cliente, ID de comerciante y entorno |
| `get_cart` | Total del carro de compras; confirma que se han establecido las direcciones y el envío |
| `create_payment_order` | Crea la orden de pago. Devuelve el identificador de pedido [!DNL PayPal] y el identificador de pedido de pagos |
| `set_payment_method` | Establece [!DNL Google Pay] como método de pago del carro |
| `place_order` | Realiza el pedido. Commerce autoriza o captura el pago |

Para obtener detalles acerca de cada herramienta, consulte la [Referencia de herramientas](tools-reference.md#checkout).

## Qué implementa {#implement}

| Componente | Finalidad |
| --- | --- |
| Configuración de [!DNL Google Pay] | Llamar a [!DNL PayPal] `GetGooglePayConfig` para obtener la configuración de la puerta de enlace para la solicitud [!DNL Google Pay] |
| Recopilación de tokens | Web: [!DNL Google Pay] botón y hoja de pago. Agente: la plataforma del agente devuelve `paymentMethodData` |
| Aprobación de pago | Llamar a [!DNL PayPal] `ApproveGooglePayPayment` para adjuntar el token al pedido [!DNL PayPal] |
| Acuerdo | Ejecute los pasos de pago en orden, en el código de la aplicación |

## Flujo de pago {#payment-flow}

1. Establece la dirección de envío, la dirección de facturación y el método de envío en el carro de compras. Ver [Pedido de llamada para pago y envío de invitados](tools-reference.md#guest-checkout).
1. Genere la solicitud [!DNL Google Pay]: llame a `get_payment_configuration` y después a [!DNL PayPal] `GetGooglePayConfig`, con el total del carro de compras de `get_cart` como precio final (`totalPriceStatus: FINAL`).
1. Recopile el token [!DNL Google Pay] del comprador (`paymentMethodData`). En la web, mostrar el botón [!DNL Google Pay] solo cuando `isReadyToPay` se realice correctamente.
1. Llamar a `create_payment_order`.
1. Llamar a [!DNL PayPal] `ApproveGooglePayPayment` con el token y el identificador de pedido [!DNL PayPal].
1. Llame a `set_payment_method` con ambos identificadores de pedido.
1. Llame a `place_order` y devuelva el número de pedido.

>[!IMPORTANT]
>
>Detener en el primer error. No reintente los pasos 4-7 automáticamente, ya que cada paso crea o cambia un pago.

## Seguridad y gestión de pagos {#security}

- Enviar el token [!DNL Google Pay] solo a [!DNL PayPal]. No lo registre ni lo pase a un modelo de idioma.
- Ejecute la liquidación en el código de la aplicación, no como llamadas a la herramienta elegidas por un modelo de idioma.
- Controlar 3D Secure cuando [!DNL PayPal] devuelve `PAYER_ACTION_REQUIRED`. Los ejemplos no cubren esto.

## Pruebas {#testing}

- Usar la zona protegida [!DNL PayPal]. [!DNL Google Pay] se ejecuta en modo `TEST`. Consulte [Pruebas de espacio aislado](/help/payment-services/sandbox.md).
- Use las tarjetas de prueba [!DNL Google Pay] de [!DNL PayPal], por ejemplo Visa `4566 2015 6284 9481`.
- Los exploradores permiten `http://localhost` para pruebas locales.

## Código de ejemplo {#example-code}

`call_tool(name, args)` es su llamada de cliente MCP y devuelve el resultado JSON analizado. Los agentes omiten el ejemplo del explorador y pasan `paymentMethodData` desde la plataforma del agente a `settle_google_pay`.

### Servidor (Python) {#server-python}

```python
import httpx

METHOD = "payment_services_paypal_google_pay"
PAYPAL = {"sandbox": "https://www.sandbox.paypal.com", "production": "https://www.paypal.com"}
GOOGLE_ENV = {"sandbox": "TEST", "production": "PRODUCTION"}

GET_CONFIG = """
query getGooglePayConfig($clientId: String!, $merchantId: [String]!,
                         $merchantOrigin: String!) {
  googlePayConfig(clientId: $clientId, merchantId: $merchantId,
                  merchantOrigin: $merchantOrigin) {
    isEligible apiVersion apiVersionMinor countryCode
    allowedPaymentMethods {
      type
      parameters { allowedAuthMethods allowedCardNetworks billingAddressRequired
                   assuranceDetailsRequired billingAddressParameters { format } }
      tokenizationSpecification { type parameters { gateway gatewayMerchantId } }
    }
    merchantInfo { merchantOrigin merchantId }
  }
}"""

APPROVE = """
mutation ApproveGooglePayPayment($paymentMethodData: GooglePayPaymentMethodData!,
    $orderID: String!, $clientID: String!, $productFlow: String) {
  approveGooglePayPayment(paymentMethodData: $paymentMethodData, orderID: $orderID,
    clientID: $clientID, productFlow: $productFlow)
}"""


async def paypal(env, operation, query, variables):
    async with httpx.AsyncClient(timeout=10) as http:
        resp = await http.post(f"{PAYPAL[env]}/graphql?{operation}",
                               json={"query": query, "variables": variables},
                               headers={"x-app-name": "sdk-googlepay"})
    body = resp.json()
    if body.get("errors"):
        raise RuntimeError(f"{operation}: {body['errors'][0].get('message')}")
    return body["data"]


async def merchant(call_tool):
    config = await call_tool("get_payment_configuration", {"location": "CHECKOUT"})
    m = next(m for m in config["methods"] if m["code"] == METHOD)
    return m["provider_config"], m.get("environment") or "sandbox"


async def google_pay_request(call_tool, cart_id, origin):
    provider, env = await merchant(call_tool)
    gp = (await paypal(env, "GetGooglePayConfig", GET_CONFIG, {
        "clientId": provider["client_id"],
        "merchantId": [provider["merchant_id"]],
        "merchantOrigin": origin,  # e.g. "shop.example.com"
    }))["googlePayConfig"]
    if not gp["isEligible"]:
        raise RuntimeError("Merchant is not eligible for Google Pay")

    cart = (await call_tool("get_cart", {"cart_id": cart_id}))["data"]["cart"]
    total = cart["prices"]["grand_total"]
    return {
        "environment": GOOGLE_ENV[env],
        "apiVersion": gp["apiVersion"],
        "apiVersionMinor": gp["apiVersionMinor"],
        "allowedPaymentMethods": gp["allowedPaymentMethods"],
        "merchantInfo": gp["merchantInfo"],
        "transactionInfo": {
            "totalPriceStatus": "FINAL",
            "totalPrice": f"{total['value']:.2f}",
            "currencyCode": total["currency"],
            "countryCode": gp["countryCode"],
        },
    }


async def settle_google_pay(call_tool, cart_id, payment_method_data):
    provider, env = await merchant(call_tool)

    order = await call_tool("create_payment_order", {
        "cart_id": cart_id, "method_code": METHOD,
        "payment_source": "googlepay", "location": "CHECKOUT",
    })

    await paypal(env, "ApproveGooglePayPayment", APPROVE, {
        "paymentMethodData": payment_method_data,
        "orderID": order["id"],
        "clientID": provider["client_id"],
        "productFlow": "CUSTOM_DIGITAL_WALLET",
    })

    await call_tool("set_payment_method", {
        "cart_id": cart_id,
        "payment_method": {"code": METHOD, METHOD: {
            "payments_order_id": order["mp_order_id"],
            "paypal_order_id": order["id"],
            "payment_source": "googlepay",
        }},
    })

    placed = await call_tool("place_order", {"cart_id": cart_id})
    return {"order_number": placed["number"]}
```

### Explorador {#browser}

```html
<div id="google-pay"></div>
<script src="https://pay.google.com/gp/p/js/pay.js"></script>
<script>
async function post(url, body) {
  const res = await fetch(url, { method: 'POST',
    headers: { 'Content-Type': 'application/json' }, body: JSON.stringify(body) });
  return res.json();
}

async function showGooglePay(cartId) {
  const req = await post('/payments/google-pay/request', { cart_id: cartId });
  const client = new google.payments.api.PaymentsClient({ environment: req.environment });
  const base = { apiVersion: req.apiVersion, apiVersionMinor: req.apiVersionMinor,
                 allowedPaymentMethods: req.allowedPaymentMethods };

  if (!(await client.isReadyToPay(base)).result) return;

  document.getElementById('google-pay').appendChild(client.createButton({
    buttonType: 'pay',
    allowedPaymentMethods: req.allowedPaymentMethods,
    onClick: async () => {
      const data = await client.loadPaymentData({ ...base,
        merchantInfo: req.merchantInfo, transactionInfo: req.transactionInfo });
      const res = await post('/payments/google-pay/complete',
        { cart_id: cartId, payment_method_data: data.paymentMethodData });
      alert(`Order #${res.order_number} placed`);
    },
  }));
}
</script>
```

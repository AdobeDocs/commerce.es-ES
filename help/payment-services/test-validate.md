---
title: Probar y validar
description: Las pruebas y la validación ayudan a garantizar que las funciones de [!DNL Payment Services] funcionen según lo esperado y proporcionan las mejores opciones de pago para sus clientes
exl-id: 95b4615e-73b0-41e8-83e2-e65a0b22f10f
feature: Payments, Checkout, Paas, Saas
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
  - id: 8cd50456-5eb0-5364-922a-f14161feb828
    internal-label: Checkout
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '801'
ht-degree: 0%
---
# Probar y validar

Antes de exponer [!DNL Payment Services] para [!DNL Adobe Commerce] y [!DNL Magento Open Source] a los compradores, es aconsejable probar _y_ en producción en el entorno de espacio aislado. Las pruebas y la validación ayudan a garantizar que [!DNL Payment Services] funcione según lo esperado y proporcionan las mejores opciones de pago para su tienda y clientes.

## Realizar pruebas en un entorno limitado

Probar [!DNL Payment Services] en un entorno de espacio aislado es un paso de validación importante, aunque sea un entorno simulado conectado únicamente al espacio aislado de PayPal, no a bancos y comerciantes reales.

1. Completa un pago y envío correcto desde tu tienda, ya sea con [Campos de tarjeta de crédito](payments-options.md#credit-card-fields) o cualquiera de los [botones de pago de PayPal](payments-options.md#paypal-payment-buttons). Ver [Credenciales de prueba](#testing-credentials) para obtener más información acerca del uso de tarjetas de crédito falsas para realizar pruebas.
1. Captura (cuando tu acción de pago esté [establecida en `Authorize and Capture`](production.md#set-payment-services-as-payment-method)), [reembolso](refunds.md) o [anula](voids.md) el pedido completado.

También puede [crear una factura](https://experienceleague.adobe.com/en/docs/commerce-admin/stores-sales/order-management/invoices#create-an-invoice){target="_blank"} para un pedido, si la acción de pago está establecida en `Authorize` en lugar de en `Authorize and Capture`.

1. En un plazo de 24 a 48 horas, consulta la transacción y otra información en el [informe de pagos](payouts.md).

1. Ver los detalles del pedido en el [informe de estado de pago del pedido](order-payment-status.md).

### Prueba en entornos de desarrollo local

La prueba de los métodos de pago PayPal, PayAfter y Venmo en entornos de desarrollo local requiere que su entorno sea accesible desde Internet. Estos métodos de pago utilizan una [devolución de llamada de envío del lado del servidor](https://developer.paypal.com/platforms/checkout/standard/customize/shipping-module) que requiere que PayPal se comunique con su instancia de Commerce para recuperar las opciones de envío y calcular los totales.

>[!INFO]
>
>Para garantizar resultados precisos, realice siempre pruebas con una dirección URL accesible. Si no utiliza una dirección URL accesible por Internet, la llamada de retorno de envío no puede funcionar, lo que resulta en un flujo de cierre de compra diferente al de producción.

Para exponer su entorno local:

1. Use un servicio de túnel como [ngrok](https://ngrok.com/) para crear una dirección URL de acceso público para su entorno local.

1. Para que coincida con la URL de ngrok, actualice la configuración de la URL base de Commerce:

   ```bash
   bin/magento config:set web/unsecure/base_url https://your-ngrok-url.ngrok.io/
   bin/magento config:set web/secure/base_url https://your-ngrok-url.ngrok.io/
   bin/magento cache:flush
   ```

1. Completa tu prueba con los métodos de pago PayPal, PayAfter o Venmo.

1. Restaure la configuración de la URL base original cuando se haya completado la prueba.

Si el tiempo de respuesta del extremo es superior a 5 segundos, PayPal muestra un mensaje de error en la ventana emergente.

#### Desarrollo local de Apple Pay

Apple Pay requiere una configuración adicional para el desarrollo local. Apple Pay utiliza el registro de dominio para comprobar que su sitio está autorizado para aceptar pagos de Apple Pay. Esto significa que Apple debe poder comunicarse con el dominio para validar un archivo de verificación de dominio en `/.well-known/apple-developer-merchantid-domain-association`.

Para el desarrollo local, su entorno debe cumplir los siguientes requisitos:

* **De acceso público**, Apple debe poder llegar a su dominio desde Internet.
* **Protocolo HTTPS**, Apple Pay solo funciona en conexiones seguras.

El uso de un servicio de túnel como [ngrok](https://ngrok.com/) satisface ambos requisitos. Después de configurar ngrok como se describió anteriormente, [registre su dominio de zona protegida](https://developer.paypal.com/v5/apple-pay/integrate#register-your-sandbox-domains) con PayPal mediante la dirección URL **ngrok**.

### Credenciales de prueba

Al probar y validar su zona protegida debe utilizar números de tarjeta de crédito falsos, para que no esté creando cargos reales en una cuenta de tarjeta de crédito existente.

Use el generador de tarjetas de crédito de PayPal para [generar información aleatoria sobre tarjetas de crédito](https://developer.paypal.com/credit-card-number-generator) para realizar pruebas.

Para probar Apple Pay en modo de zona protegida:

* Cree una cuenta de [probador de zona protegida de Apple](https://developer.apple.com/apple-pay/sandbox-testing/#create-a-sandbox-tester-account) con información falsa de tarjetas de crédito y facturación.
* [Registre los dominios de su zona protegida](https://developer.paypal.com/v5/apple-pay/integrate#register-your-sandbox-domains).

>[!NOTE]
>
>El procesamiento del pago en la zona protegida de PayPal a veces es lento y el servicio puede caerse ocasionalmente. Esta situación no es una indicación de la velocidad y la eficiencia del procesamiento de pagos de productos en vivo.

## Prueba en producción

Se recomienda encarecidamente probar [!DNL Payment Services] en producción con tarjetas de crédito y bancos reales antes de exponer esta funcionalidad a los compradores. Aunque es importante probar [!DNL Payment Services] en una zona protegida, probar en producción es el método más confiable para garantizar que [!DNL Payment Services] funcione según lo esperado.

Puede probar [!DNL Payment Services] en producción mediante cualquiera de los siguientes métodos:

* Elija un momento en el que sepa que los compradores no realizan pedidos.
* Utilice una tienda web a la que los compradores no puedan acceder temporalmente, pero a la que usted pueda acceder para realizar pruebas.

Complete sus pruebas de producción con tarjetas de crédito reales y cuentas de PayPal, probando todo el ciclo de vida de un pago, incluyendo la captura y el reembolso. Completar todo el flujo de pago y pago durante la prueba te ofrece una idea más clara de cómo funcionará tu funcionalidad de [!DNL Payment Services] cuando la usen los compradores activos.

Asegúrese de verificar que la información que aparece en los extractos bancarios para los métodos de pago que utiliza en las pruebas de producción es correcta y esperada (incluida la descripción de su negocio).

### Prueba de Apple Pay en producción

Para probar Apple Pay en el modo de producción, debes [registrar tus dominios de producción](https://developer.paypal.com/v5/apple-pay/integrate#register-your-live-domain-on-paypal).

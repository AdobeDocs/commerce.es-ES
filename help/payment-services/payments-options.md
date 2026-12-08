---
title: Opciones de pago
description: Configura las opciones de pago para personalizar los métodos disponibles para los clientes de tu tienda.
role: Admin, User
level: Intermediate
exl-id: 95e648e6-6cb8-4226-b5ea-e1857212f20a
feature: Payments, Checkout, Configuration, Paas, Saas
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
  - id: dac87252-6066-4d6e-a9d2-f6d84c323de7
    internal-label: Configuration
  - id: 00451af3-7b97-5414-9992-3a6c269e413f
    internal-label: Paas
  - id: d3b92bef-63fa-5031-a925-d04d9362d616
    internal-label: Saas
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
level_v2:
  - id: b5a62a22-46f7-4f0d-b151-3fc640bef588
    internal-label: Intermediate
source-git-commit: 5b127d6721f1ff8c81faf6224650fe1aa52da01a
workflow-type: tm+mt
source-wordcount: '2455'
ht-degree: 0%
---
# Opciones de pago

Con [!DNL Adobe Commerce] y [!DNL Magento Open Source] [!DNL Payment Services], tiene varias opciones de pago disponibles.

Puedes configurar estas opciones de pago en [Configuración de la página principal](payments-home.md) o [Configuración de la tienda](configure-admin.md) (recomendado para opciones de pago heredadas o para una configuración de varias tiendas).

Hay diferentes comportamientos para cada método de pago según dónde se encuentre en el proceso de pago:

* Página de producto: la página de producto de un elemento.
* Minicarrito: disponible al hacer clic en el icono del carrito cuando se agrega un producto al carrito
* Carro de compras: disponible al hacer clic en _Ver y editar el carro_ desde el minicarrito
* Vista de cierre de compra: disponible al hacer clic en _Continuar con el cierre de compra_ desde el minicarrito o el carro de compras

>[!IMPORTANT]
>
>Se debe completar la incorporación de [!DNL Payment Services] antes de procesar los pagos.

## Experiencia de pagos estándar y avanzados

[!DNL Payment Services] proporciona las opciones de pago y los flujos de incorporación de **Advanced** (totalmente compatible) y **Standard** (Pago y envío exprés), según el país en el que opere.

* **Avanzado**: todas las [opciones de pago](../payment-services/payments-options.md) disponibles están disponibles para los [países con total compatibilidad](compatibility.md#standard-vs-advanced-payment-services-experience) actuales. Durante la incorporación para habilitar los pagos activos, selecciona la [opción de incorporación avanzada](../payment-services/production.md#advanced-onboarding).

* **Estándar** - Un subconjunto de opciones de pago (Pago y envío exprés)—tarjetas de crédito y débito de PayPal—está disponible para otros países compatibles. [Los campos de tarjeta de crédito](#credit-card-fields) y [Apple Pay](#apple-pay-button) no están disponibles para esta opción de incorporación. Durante la incorporación para habilitar los pagos activos, selecciona la [opción de incorporación estándar](../payment-services/production.md#standard-onboarding).

Consulte [Habilitar [!DNL Payment Services] para producción](../payment-services/production.md#complete-merchant-onboarding) para obtener información sobre cómo completar la incorporación avanzada y estándar.

## [!UICONTROL Credit Card Fields]

[!UICONTROL Credit Card Fields] realiza un pago simple y seguro de los métodos de pago con tarjeta de crédito o débito. Cuando un comprador cierra la compra utilizando campos de tarjeta de crédito, introduce su nombre, dirección de facturación e información de la tarjeta de crédito o débito para realizar el pedido. La información de sus clientes se utiliza de forma segura durante la sesión de compra para guiarlos sin problemas a través del flujo de cierre de compra.

![Campos de tarjeta de crédito en cierre de compra](assets/credit-card-fields.png){width="500" zoomable="yes"}

## [!UICONTROL Digital Wallets]

### [!DNL Fastlane] botón

[!DNL Fastlane] ofrece una forma rápida, segura y sin complicaciones de pagar en línea. Durante el **pago y envío de los invitados**, puedes guardar de manera segura tu tarjeta y los detalles de envío para realizar compras aún más rápidas en el futuro.

>[!NOTE]
>
> Los módulos de compatibilidad de [Hyvä Themes](hyva-themes.md#availability-and-limitations) o [Hyvä Checkout](hyva-checkout.md#availability-and-limitations) no admiten Fastlane.

* **Acceso instantáneo para compradores verificados**: reconoce a millones de clientes que regresan y permite pagos sin problemas en segundos.
* **Aumentar ingresos**: mejore las tasas de conversión y autorización con compras más completadas.
* **Acelerar el proceso de cierre de compra**: Simplifique el proceso de cierre de compra con una experiencia de inicio de sesión segura y sin contraseña.

Cuando [!DNL Fastlane] está habilitado, el sistema deshabilita la opción [!UICONTROL Credit Card Fields] de forma predeterminada.

>[!NOTE]
>
> En las instancias de zona protegida, las transacciones de carril rápido no muestran la dirección de envío en la vista Actividad de transacción.

Consulte el tema [Fastlane by PayPal](https://www.paypal.com/us/fastlane){target=_blank} para obtener más información.

### [!DNL Apple Pay] botón

Con [!DNL Apple Pay], los comerciantes pueden ofrecer una experiencia de cierre de compra segura y optimizada (para un máximo de 99 dominios por cuenta de comerciante), lo cual puede aumentar las conversiones.

* **Safari (macOS y iOS)**: el botón [!DNL Apple Pay] rellena automáticamente los datos de pago, contacto y envío almacenados directamente desde el dispositivo Apple del cliente, tanto al principio del cierre de compra (express) como en la página final de cierre de compra.
* **Chrome, Firefox y Microsoft Edge**: los compradores pueden usar [!DNL Apple Pay] tanto durante el **pago y envío exprés** como en el **paso final de pago**. En el escritorio, se muestra un **código QR** para que el comprador complete el pago en la hoja Apple Pay de un **iPhone** (iOS 18 o posterior) con la aplicación Camera para abrir el flujo de la billetera.

Consulte [Novedades de la cartera y [!DNL Apple Pay]](https://developer.apple.com/videos/play/wwdc2024/10108/?time=35){target=_blank} (Apple Developer, WWDC24) para obtener información general de Apple sobre este flujo.

![Botón Apple Pay en el minicart](assets/applepay-button.png){width="500" zoomable="yes"}

Cuando está habilitado, el botón [!DNL Apple Pay] se puede ver en las vistas de página de producto, minicarrito, carro de compras y cierre de compra. Puede configurar [!DNL Apple Pay] en la configuración del almacén o en la página de inicio de la extensión.

Los clientes pueden **aplicar o quitar una sola regla de precio de carro (cupón) código** durante el cierre de compra rápido de [!DNL Apple Pay].

>[!NOTE]
>
> El certificado de verificación del dominio de Apple Pay ya está incluido en el código [!DNL Payment Services]. Compruebe que la ruta de acceso `/.well-known/apple-developer-merchantid-domain-association` devuelve un código de respuesta 200. Consulte la [documentación para desarrolladores de PayPal para realizar la integración con Apple Pay](https://developer.paypal.com/v5/apple-pay/integrate#download-and-host-sandbox-domain-association-file).

para obtener más información sobre el certificado **Verificación del dominio de Apple Pay**.

Consulte [Configuración](configure-admin.md#apple-pay) para obtener más información.

#### Limitaciones para [!DNL Apple Pay] express

**Códigos promocionales en la hoja de pago [!DNL Apple Pay]**

* Los códigos promocionales especificados en la hoja de pago [!DNL Apple Pay] solo se aplican al flujo rápido. No se aplican cuando [!DNL Apple Pay] está seleccionado en la página de cierre de compra estándar.
* Solo se puede aplicar **un** código promocional por cada hoja de pago de [!DNL Apple Pay].
* No hay [!DNL Apple Pay] página de revisión; el comprador completa la compra directamente desde la hoja de pago.
* Si el comprador cierra y vuelve a abrir la hoja de pago de [!DNL Apple Pay], el código promocional introducido anteriormente no se recuerda, solo el importe del descuento permanece reflejado en los totales.

**Exploradores que no son de Safari**

* Los botones [!DNL Apple Pay] no se representan en dispositivos Android en el flujo de cierre de compra rápido o estándar.
* Para **productos virtuales**, la hoja de pago de [!DNL Apple Pay] sigue solicitando una dirección de envío. La dirección se utiliza como estimación del esfuerzo máximo de la dirección de facturación para calcular los totales, ya que Apple no proporciona la dirección de facturación hasta que el comprador autoriza el pago.

### [!DNL Google Pay] botón

Al integrar [!DNL Google Pay] en tu experiencia de pago y envío, los comerciantes pueden recopilar la información de pago, contacto y envío guardada de la cuenta de Google del comprador, lo que ofrece un pago conveniente y optimizado en todos los navegadores y aplicaciones compatibles.

[!DNL Google Pay] solo está disponible en algunos países o regiones y en ciertos dispositivos. Consulte [[!DNL Google Pay] documentación](https://developer.paypal.com/v5/google-pay/integrate#link-googlepayintegration) para obtener más información.

![Botón Google Pay en el pago](assets/google-pay-button.png){width="500" zoomable="yes"}

Cuando está habilitado, el botón [!DNL Google Pay] se puede ver en las vistas de página de producto, minicarrito, carro de compras y cierre de compra. Consulte [Configuración](configure-admin.md) para obtener más información.

El cierre de compra [!DNL Google Pay] **express** puede mostrar **métodos de envío en la hoja Google Pay**, admitir un paso **de revisión** opcional (configurar **[omitir revisión](configure-admin.md#google-pay)**) e incluir un campo de **código promocional** durante el cierre de compra.

>[!NOTE]
>
> La API [!DNL Google Pay] solo se puede usar en sitios web en un contexto seguro. Consulte la documentación de [Solución de problemas](https://developers.google.com/pay/api/web/support/troubleshooting) para obtener más información.

#### Limitaciones para [!DNL Google Pay] express

**Envío en la hoja de pago**

* El comportamiento **envío en hoja** (devolución de llamada de envío del lado del cliente) solo está disponible cuando **[!UICONTROL Skip Review]** está establecido en `Yes` en [configuración de Google Pay](configure-admin.md#google-pay).

**Códigos promocionales en la hoja de pago [!DNL Google Pay]**

* Los códigos promocionales especificados en la hoja de pago [!DNL Google Pay] solo se aplican al flujo rápido. No se aplican cuando [!DNL Google Pay] está seleccionado en la página de cierre de compra estándar.
* Solo se puede aplicar **un** código promocional por cada hoja de pago de [!DNL Google Pay], aunque la tienda permita varios cupones por pedido. (Varios cupones siguen siendo compatibles con el carro de compras y el cierre de compra estándar).
* Los códigos promocionales no se pueden aplicar a los productos de tarjetas regalo.
* El campo de código promocional es **no compatible con dispositivos Android**.
* Los códigos agregados en la hoja de pago [!DNL Google Pay] solo se pueden eliminar de la hoja de pago, no de la página del carro de compras de Commerce.
* En Adobe Commerce 2.4.4-2.4.6, es posible que la línea de descuento de la hoja de pago [!DNL Google Pay] no muestre ningún valor debido a una limitación de la plataforma.
* En Adobe Commerce 2.4.7, es posible que el valor del descuento no aparezca en la hoja de pago de [!DNL Google Pay] para algunos productos (principalmente productos descargables) debido a una limitación de la plataforma en la respuesta de GraphQL.
* Si se aplica una regla automática de [precio del carro de compras](https://experienceleague.adobe.com/es/docs/commerce-admin/marketing/promotions/cart-rules/price-rules-cart) (por ejemplo, &quot;$50 de descuento al gastar más de $200&quot;), se combina con cualquier código que aplique el comprador en la hoja de pago. Los totales mostrados en la hoja de pago [!DNL Google Pay] pueden diferir del resumen del pedido como resultado.

### [!DNL PayPal Payment Buttons]

Con [!DNL PayPal payment buttons], los compradores pueden pagar con una forma de pago guardada u otra opción que ofrezca PayPal. PayPal puede guardar sus direcciones de envío y facturación y los datos de pago para futuras compras.

![Botón PayPal](assets/paypal-button.png){width="350" zoomable="yes"}

Puede configurar [!UICONTROL PayPal payment buttons] en la configuración de tienda o en la página de inicio de [!DNL Payment Services].

Obtén información sobre la disponibilidad de métodos de pago por país en la [documentación de métodos de pago](https://developer.paypal.com/payment-methods) de PayPal.

#### [!DNL PayPal] botón

Los clientes pueden usar el botón PayPal para pagar con facilidad y confianza

El botón [!DNL PayPal] está visible desde las vistas de página de producto, minicarrito, carro de compras y cierre de compra.

#### Página de revisión de PayPal Express

En [!DNL Payment Services] 2.17.0 o posterior, los comerciantes pueden configurar una página de revisión de comerciante opcional para el Pago y envío de PayPal Express. Esta página es independiente del modo de pago de PayPal y permite a los compradores revisar el total final del pedido y los términos y condiciones aplicables antes de realizar un pedido.

Para controlar este paso, usa **[!UICONTROL Skip Review]** en la [configuración de botones de pago de PayPal](configure-admin.md#paypal-payment-buttons):

* `No`: el comprador vuelve a la página de revisión del comerciante después de completar el modal de pago de PayPal y confirma el pedido antes de que se realice.
* `Yes`: se omite la página de revisión del comerciante.

La configuración de la página de revisión no reemplaza la responsabilidad del comerciante de cumplir con los requisitos regulatorios aplicables. La configuración de [página de revisión de Google Pay](configure-admin.md#google-pay) existente se configura por separado.

#### [!DNL Venmo] botón

Los clientes pueden cerrar la compra con el botón [Venmo](https://venmo.com/), que se puede ver en la página del producto, el minicarrito, el carro de compras y las vistas del cierre de compra.

#### Botón de débito o tarjeta de crédito de PayPal

Los clientes pueden pagar con el botón de débito o tarjeta de crédito de PayPal.

El botón de débito o tarjeta de crédito de PayPal está visible desde la página de pago.

Esta opción se puede utilizar para presentar una opción de pago con tarjeta de crédito o débito a sus compradores con un botón alojado en PayPal como alternativa a una integración con tarjeta de crédito.

#### [!DNL Pay Later] botón

Ofrezca a sus clientes pagos a corto plazo sin intereses y otras opciones de financiación para que puedan comprar ahora y pagar más tarde con el botón [!DNL Pay Later].

El botón [!DNL Pay Later] está visible desde las vistas de página de producto, minicarrito, carro de compras y cierre de compra.

Consulta información sobre [Ofertas de pago posterior](https://developer.paypal.com/pay-later/overview#us) en la documentación para desarrolladores de PayPal. Utilice la lista desplegable **País o región** para seleccionar una región de interés.

Obtenga información sobre cómo deshabilitar o habilitar la mensajería de [!DNL Pay Later] al actualizar la configuración de [Configuración](configure-admin.md#paypal-payment-buttons).

##### Opcional. Configurar la mensajería de pago posterior

**Configurar la mensajería** para [Pagar más tarde](configure-admin.md#paypal-payment-buttons) permite a los comerciantes modificar los estilos predeterminados para esta opción de pago. Si establece **[!UICONTROL Display Pay Later Message]** en `Yes` en su configuración de [Settings](configure-admin.md#paypal-payment-buttons), se muestra un botón modal de **[!UICONTROL Configure Messaging]** para que pueda establecer los estilos de **[!UICONTROL PayPal Pay Later messaging]**.

![Mensajes de pago posterior](assets/pay-later-messaging.png){width="500" zoomable="yes"}

### Llamadas de retorno de envío del lado del servidor para los botones de pago de PayPal

Los métodos de pago PayPal, PayAfter y Venmo usan una [devolución de llamada de envío del lado del servidor](https://developer.paypal.com/platforms/checkout/standard/customize/shipping-module) que permite a PayPal comunicarse directamente con tu instancia de Commerce para recuperar las opciones de envío y calcular los totales en tiempo real.

Debido a que los costos de envío y los impuestos se calculan dinámicamente a través de las llamadas de retorno, el comprador ve opciones de envío actualizadas y totales directamente en el modo de pago PayPal o Venmo. Para Pago y envío de PayPal Express, la [página de revisión de comerciante](#paypal-express-review-page) opcional es un paso independiente después del modal de pago de PayPal, controlado por **[!UICONTROL Skip Review]**.

>[!NOTE]
>
>El punto final de llamada de retorno debe estar disponible públicamente y responder en un plazo de 5 segundos. Si el tiempo de respuesta supera este límite, PayPal muestra un mensaje de error en la ventana emergente. Consulte [Probar en entornos de desarrollo local](test-validate.md#test-on-local-development-environments) para obtener información sobre cómo probar estos métodos de pago localmente.

### Usar sólo botones de pago de PayPal

Para que tu tienda entre en modo de producción rápidamente, puedes configurar _solo_ botones de pago de PayPal (Venmo, PayPal, etc.), en lugar de usar también la opción de pago con tarjeta de crédito de PayPal.

Esto le permite:

* Proporcione varias opciones de pago, incluidos los botones Venmo y PayPal, con la opción de desactivar los campos de tarjeta alojados en PayPal y utilizar un proveedor de tarjeta de crédito existente.
* Utiliza tu proveedor de tarjetas de crédito existente para realizar pagos con tarjeta de crédito, al mismo tiempo que utilizas otras opciones de pago de PayPal.
* Utiliza los botones de pago de PayPal en las regiones donde PayPal no admite tarjetas de crédito como opción de pago.

Para **capturar pagos con _solo_ botones de pago de PayPal (_no_ la opción de pago con tarjeta de crédito de PayPal)**:

1. Asegúrese de que su tienda esté [en modo de producción](configure-admin.md#general-configuration).
1. [Configura los botones de pago de PayPal que desees](configure-admin.md#paypal-payment-buttons) en Configuración.
1. Desactive _1&rbrace; la opción **[[!UICONTROL Show PayPal Credit and Debit card button]](configure-admin.md#paypal-payment-buttons)**&#x200B;en la sección&#x200B;_[!UICONTROL Payment buttons]_._

Para **capturar pagos con tu proveedor de tarjetas de crédito _y_ botones de pago de PayPal**:

1. Asegúrese de que su tienda esté [en modo de producción](configure-admin.md#general-configuration).
1. [Configurar los botones de pago de PayPal](configure-admin.md#paypal-payment-buttons) deseados.
1. Desactive _1&rbrace; la opción **[[!UICONTROL PayPal Show Credit and Debit card button]](configure-admin.md#paypal-payment-buttons)**&#x200B;en la sección&#x200B;_[!UICONTROL Payment buttons]_._
1. Desactiva _1&rbrace; la opción **[[!UICONTROL Show on checkout page]](configure-admin.md#credit-card-fields)**&#x200B;de la sección&#x200B;_[!UICONTROL Credit card fields]_ y usa tu [cuenta de proveedor de tarjeta de crédito existente](https://experienceleague.adobe.com/es/docs/commerce-admin/stores-sales/payments/payments#payments)._

## Métodos de pago locales

Los métodos de pago locales (LPM) proporcionan soporte para métodos de pago específicos de la región y locales, como transferencias bancarias y soluciones de pago localizadas, junto con las opciones existentes basadas en tarjetas. Los comerciantes pueden habilitar o deshabilitar los LPM disponibles directamente desde la configuración de Commerce. Los LPM amplían las capacidades de pago de Adobe, satisfacen las necesidades del mercado europeo, mejoran la localización de pagos y ayudan a aumentar la conversión, la adopción por parte de los comerciantes y la satisfacción del comprador.

Los LPM disponibles incluyen:

| Método de pago | Países | Moneda |
|----------------|-----------|----------|
| Bancontact | Bélgica | EUR |
| BLIK | Polonia | PLN |
| eps | Austria | EUR |
| iDEAL | Países Bajos | EUR |
| MyBank | Italia | EUR |
| Przelewy24 | Polonia | EUR, PLN |

Los LPM se muestran a los clientes según su dirección de facturación y la moneda base de su sitio web. Un método de pago solo aparece cuando ambas condiciones coinciden con los requisitos del método de pago.

Consulte [Configuración de métodos de pago locales](configure-admin.md#local-payment-methods) para obtener más información.

## Botones de cierre rápido

Para fomentar una experiencia de pago más rápida, las opciones de pago exprés están disponibles al principio del flujo de pago. Los clientes pueden completar su compra con PayPal, PayPal Más tarde, Venmo, Apple Pay o Google Pay.

Una vez activado, los botones de pago rápido se muestran al principio del proceso de pago, proporcionando una ruta más rápida para la compra para los clientes que prefieren métodos de pago de cartera digital.

Para activar los botones de pago rápido, configure cada método de pago de forma individual:

* **PayPal y pagar más tarde**: habilita **[!UICONTROL Show buttons at start of checkout]** en la configuración de [botones de pago de PayPal](configure-admin.md#paypal-payment-buttons).

* **Apple Pay**: habilita **[!UICONTROL Show Apple Pay at start of checkout]** en la configuración de [Apple Pay](configure-admin.md#apple-pay).

* **Google Pay**: habilita **[!UICONTROL Show Google Pay at start of checkout]** en la configuración de [Google Pay](configure-admin.md#google-pay).

>[!NOTE]
>
>La disponibilidad del método de pago depende de la ubicación del comprador. Para simular diferentes regiones para pruebas de zonas protegidas, usa la configuración de [país del comprador](sandbox.md#buyers-country). Por ejemplo, Venmo solo está disponible en los Estados Unidos. Pagar más tarde está disponible en los Estados Unidos y el Reino Unido.

## Opciones de desprotección

Para que coincida con la forma en que sus compradores prefieren pagar, configure la experiencia de pago y envío de Adobe Commerce con [!DNL Payment Services]. Características como la tarjeta de crédito [vaulting](vaulting.md) y la anulación automática de pedidos garantizan una transacción sin problemas para tus clientes.

Con Adobe Commerce y Magento Open Source [!DNL Payment Services], tiene disponibles varias experiencias de pago y envío. Hay diferentes comportamientos para cada método de pago según dónde se encuentre en el proceso de pago:

* Página de producto: la página de producto de un elemento.

* Minicarrito: disponible al hacer clic en el icono del carrito cuando se agrega un producto al carrito

* Carro de compras: disponible al hacer clic en Ver y editar el carro desde el minicarrito

* Vista de cierre de compra: disponible al hacer clic en Continuar con el cierre de compra desde el minicarrito o el carro de compras

### Recalculación de pedidos

Cuando un cliente introduce el flujo de pago de PayPal desde el minicarrito, el carro de compras o la página de producto, puede revisar la dirección de envío seleccionada en el modal de pago de PayPal. Una vez que el cliente selecciona el método de envío, se vuelve a calcular el importe del pedido y el cliente puede ver los costes e impuestos de envío. Para PayPal Express Checkout, la [página opcional de revisión del comerciante](#paypal-express-review-page) permite al cliente revisar el total final y los términos y condiciones aplicables antes de realizar el pedido.

Cuando un cliente introduce el flujo de cierre de compra desde la página de cierre de compra, el sistema ya tiene conocimiento de la dirección de envío y de la cantidad calculada final, y los totales se representan correctamente.

Las vacaciones fiscales, los gastos de envío y los impuestos sobre las ventas pueden variar considerablemente de una ubicación a otra. Una vez que [!DNL Payment Services] recibe la dirección de envío y la tarifa, vuelve a calcular rápidamente todos los costos aplicables y los muestra correctamente durante las últimas etapas del cierre de compra.

Obtenga información sobre la disponibilidad de métodos de pago por país en la documentación de [métodos de pago de PayPal](https://developer.paypal.com/payment-methods){target=_blank}.

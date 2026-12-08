---
title: Configurar [!DNL Payment Services]
description: Después de la instalación, puede configurar [!DNL Payment Services] en el Administrador en la configuración de la tienda.
role: Admin, User
level: Intermediate
exl-id: e1a3269d-bdf9-4b0f-972f-e8a0ef469503
feature: Payments, Checkout, Configuration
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
source-wordcount: '3885'
ht-degree: 0%
---
# Configurar [!DNL Payment Services]

Puede personalizar [!DNL Payment Services] según sus necesidades con opciones de configuración útiles en el Administrador.

Cuando configura [!DNL Payment Services] para [!DNL Adobe Commerce] y [!DNL Magento Open Source] en el administrador, esas configuraciones se aplican al entorno establecido en el campo _[!UICONTROL Method]_&#x200B;de&#x200B;_[!UICONTROL General Configuration]_. Cualquier cambio que realice en los campos de configuración es independiente de cambiar la selección de _[!UICONTROL Method]_; si cambia el método, las selecciones no se restablecerán.

Si ejecuta una sola instancia de Commerce con varios sitios web (y vistas de tiendas), es posible que necesite una cuenta comercial de PayPal diferente para algunos sitios web. [!DNL Payment Services] admite la incorporación de PayPal con alcance de sitio web en el administrador después de que la instancia se haya configurado e incorporado en el ámbito global (predeterminado). Ver [Conectar una cuenta PayPal diferente para un sitio web](connect-website-account.md) para conocer los requisitos previos y los pasos necesarios para incorporar una cuenta PayPal con alcance de sitio web.

Para las tiendas que usan Hyvä, consulta las [temáticas de Hyvä](hyva-themes.md#configure-payment-methods) y las limitaciones e instrucciones de configuración de [Hyvä Checkout](hyva-checkout.md#configure-payment-methods).

## Configuración general

En la sección _[!UICONTROL General Configuration]_, configure el país comerciante, habilite Payment Services y elija pruebas de zona protegida para los pagos de producción.

1. En la barra lateral _Admin_, vaya a **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.

1. En el panel izquierdo, expanda **[!UICONTROL Sales]** y elija **[!UICONTROL Payment Methods]**.

1. Establezca el campo _[!UICONTROL Merchant Country]_&#x200B;en&#x200B;_[!UICONTROL Merchant Location]_. Si no se especifica un(a) _[!UICONTROL Merchant Country]_, se utiliza el(la)_[!UICONTROL Default Country]_ de la configuración general.

1. Para obtener acceso a la sección _[!UICONTROL Payment Services]_, expanda la sección&#x200B;_[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.

1. En la sección _[!UICONTROL Payment Services]_, expanda la sección&#x200B;_[!UICONTROL General Configuration]_.

1. Para habilitar [!DNL Payment Services] en tu tienda, establece **Habilitar** en `Yes`.

1. Para **Método**, establézcalo en `Sandbox` si todavía estás probando [!DNL Payment Services] para tu tienda o `Production` si estás listo para habilitar los pagos activos.

1. Compruebe que los campos [!UICONTROL Payment Services Sandbox ID] y [!UICONTROL Payment Services Production ID] contienen valores.

   [!DNL Payment Services] rellena estos campos automáticamente después de configurar [Commerce Services Connector](../landing/saas.md){target=_blank} y abrir el panel [!DNL Payment Services] por primera vez. Estos identificadores vinculan el espacio de datos de los servicios de Commerce con [!DNL Payment Services].

   >[!WARNING]
   >
   > Si necesita cambiar el ID del espacio de datos en Commerce Services Connector, debe restablecer su ID de [!DNL Payment Services]. Haga clic en **Restablecer ID de servicios de pago** para restablecer el ID de la zona protegida. Si restablece su ID de zona protegida [!DNL Payment Services], debe incorporarse de nuevo.

1. Compruebe que los campos [!UICONTROL PayPal Merchant ID] y [!UICONTROL PayPal Merchant Status] contienen valores.

   PayPal proporciona estos valores automáticamente cuando abre el panel [!DNL Payment Services] por primera vez.

1. En **[!UICONTROL Soft Descriptor]**, escriba el texto personalizado (hasta 22 caracteres), reemplazando `Soft descriptor` o el valor existente.

   Este texto aparece en los extractos bancarios del cliente para ayudar a distinguir las transacciones de diferentes tiendas, marcas o catálogos.

1. Establezca **[!UICONTROL Over Capture Enabled]** en `Yes` para habilitar [overcapture](over-capture.md) si es un comerciante elegible que usa [!DNL Payment Services] 2.17.0 o posterior.

   Esta opción requiere un acuerdo de captura excesiva de PayPal y un valor [!UICONTROL Payment Action] de `Authorize` para la forma de pago.

1. Haga clic en **[!UICONTROL Save Config]**.
1. Vaya a **[!UICONTROL System]** > **[!UICONTROL Cache Management]** y haga clic en **[!UICONTROL Flush Cache]** para actualizar todas las cachés no válidas.

### Opciones de configuración

| Campo | Ámbito | Descripción |
| --- | --- | --- |
| [!UICONTROL Enable] | sitio web | Habilite o deshabilite [!DNL Payment Services] para su sitio web. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Over Capture Enabled] | sitio web | Activa o desactiva [overcapture](over-capture.md) para los comerciantes elegibles con un acuerdo de overcapture de PayPal. Requiere [!DNL Payment Services] 2.17.0 o posterior y una acción de pago de `Authorize`. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]`. Predeterminado: `[!UICONTROL No]`. |
| [!UICONTROL Method] | vista de tienda | Defina el método o el entorno para su tienda. Opciones: [!UICONTROL Sandbox] / [!UICONTROL Production] |
| [!UICONTROL Payment Services Sandbox ID] | vista de tienda | El ID de comerciante de la zona protegida, que se genera automáticamente durante la incorporación a la zona protegida. |
| [!UICONTROL Payment Services Production ID] | vista de tienda | Su ID de comerciante de producción, que se genera automáticamente durante la incorporación de la producción (en directo). |
| [!UICONTROL PayPal Merchant ID] | vista de tienda | Tu ID único de cuenta de PayPal Merchant, generado al crear tu cuenta de PayPal. |
| [!UICONTROL PayPal Merchant Status] | vista de tienda | Estado de tu ID de comerciante de PayPal. |
| [!UICONTROL Soft Descriptor] | sitio web o vista de tienda | Añada un descriptor temporal a sus sitios web y vistas de tiendas para añadir información a las transacciones de clientes que delimitan marcas, tiendas o líneas de productos. |

## Conectar una cuenta PayPal diferente para un sitio web

Si ejecuta una sola instancia de Commerce con **varios sitios web** (y vistas de tiendas), es posible que necesite una **cuenta comercial de PayPal diferente** para algunos sitios web. [!DNL Payment Services] le permite completar la incorporación de PayPal de **ámbito de sitio web** en el administrador después de que la instancia se haya configurado e incorporado en el ámbito **global** (predeterminado).

En versiones anteriores, la asignación de cuentas de PayPal a nivel de sitio web requería que [contactaras con el servicio de asistencia](https://experienceleague.adobe.com/es/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#support-case) o con tu representante de Adobe. Utilice la acción **[!UICONTROL Connect different account]** cuando cumpla los requisitos previos siguientes.

### Requisitos previos (ámbito global)

El control **[!UICONTROL Connect different account]** solo está disponible y habilitado en un ámbito de **sitio web** cuando **todo** de lo siguiente ya es verdadero para la instancia en la configuración **predeterminada/global**:

1. La instalación de [Commerce Services Connector](../landing/saas.md) se ha completado.

1. [La zona protegida y las claves de API de producción](connect.md#configure-commerce-services) (públicas y privadas) se guardan en el administrador.

1. **[!UICONTROL Payment Services Sandbox ID]** y **[!UICONTROL Payment Services Production ID]** se han rellenado en [Configuración general](#general-configuration).

1. Se ha conectado una cuenta de comerciante global de PayPal y ha finalizado la incorporación de PayPal para ese ámbito predeterminado (los **[!UICONTROL PayPal Merchant ID]** y los campos relacionados se rellenan para el ámbito global como se describe en [Configuración general](#general-configuration)).

   Si la incorporación global está incompleta, el botón [!UICONTROL Connect different account] está deshabilitado en [!UICONTROL Payment Methods] > [!UICONTROL Payment Services] en el ámbito [!UICONTROL Website]. Complete la configuración y la incorporación de Commerce Services Connector en el ámbito global (predeterminado) antes de conectar una cuenta diferente.

## [!UICONTROL Credit Card Fields]

Las opciones de pago de [!UICONTROL Credit Card Fields] proporcionan un pago seguro y sencillo para los métodos de pago con tarjeta de crédito o débito.

Consulte [Opciones de pago](payments-options.md#credit-card-fields) para obtener más información.

1. En la barra lateral _Admin_, vaya a **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. En el panel izquierdo, expanda **[!UICONTROL Sales]** y elija **[!UICONTROL Payment Methods]**.
1. Expanda la sección _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.
1. En la sección _[!UICONTROL Payment Services]_, expanda la sección&#x200B;_[!UICONTROL Credit Card Fields]_.
1. Para **[!UICONTROL Title]**, escriba texto (si es necesario) para cambiar el nombre del método de pago como se muestra durante el cierre de compra.
1. Para [establecer la acción de pago](production.md#set-payment-services-as-payment-method), seleccione **[!UICONTROL Authorize]** o **Autorizar y capturar**.
1. Para priorizar un método de pago en la página de cierre de compra, proporcione un valor `Numeric Only` en el campo **[!UICONTROL Sort order]**.
1. Para **[!UICONTROL Show on checkout page]**, elija `Yes` para habilitar los campos de tarjeta de crédito en la página de pago y envío.
1. Para **[!UICONTROL Vault Enabled]**, elija `Yes` para habilitar el depósito de tarjetas de crédito para el cierre de compra.
1. Para **[!UICONTROL Vault Enabled in Admin]**, elija `Yes` para permitir que el comerciante cree pedidos para clientes que usen su tarjeta de crédito abovedada.
1. Para habilitar **[!UICONTROL 3D Secure authentication]** (`Off` de forma predeterminada), elija `Always` o `When required`.
1. Para **[!UICONTROL Debug Mode]**, elija `Yes` para habilitar el modo de depuración o `No` para deshabilitarlo.
1. Haga clic en **[!UICONTROL Save Config]** para guardar los cambios.
1. Vaya a **[!UICONTROL System]** > **[!UICONTROL Cache Management]** y, a continuación, haga clic en **[!UICONTROL Flush Cache]** para actualizar todas las cachés no válidas.

### Opciones de configuración

| Campo | Ámbito | Descripción |
|---|---|---|
| [!UICONTROL Title] | vista de tienda | Añada el texto que se mostrará como título para esta opción de pago en la vista Método de pago durante el cierre de compra. Opciones: [!UICONTROL text field] |
| [!UICONTROL Payment Action] | sitio web | La [acción de pago](https://experienceleague.adobe.com/es/docs/commerce-admin/config/sales/payment-methods/payment-methods) para el método de pago especificado. Opciones: [!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL Sort order] | vista de tienda | El orden de clasificación del método de pago especificado en la página de pago. Valor `Numeric Only` |
| [!UICONTROL Show on checkout page] | sitio web | Habilite o deshabilite los campos de tarjeta de crédito en la página de cierre de compra. Opciones: [!UICONTROL Yes] / [!UICONTROL No] |
| [!UICONTROL Vault enabled] | vista de tienda | Habilitar o deshabilitar el depósito de [tarjetas de crédito](vaulting.md). Opciones: [!UICONTROL Yes] / [!UICONTROL No] |
| [!UICONTROL Vault enabled in Admin] | vista de tienda | Habilite o deshabilite la capacidad para que [el comerciante complete los pedidos de los clientes del administrador](vaulting.md) mediante un método de pago abovedado. Opciones: [!UICONTROL Yes] / [!UICONTROL No] |
| [!UICONTROL 3D Secure authentication] | sitio web | Habilitar o deshabilitar la [autenticación segura de 3DS](security.md#3ds). Opciones: [!UICONTROL Always] / [!UICONTROL When Required] / [!UICONTROL Off] |
| [!UICONTROL Debug Mode] | sitio web | Habilite o deshabilite el modo de depuración. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## [!UICONTROL Fastlane]

[[!DNL Fastlane by PayPal]](https://www.paypal.com/us/cshelp/article/what-is-fastlane-by-paypal-help1096) permite que los clientes guarden su tarjeta y los detalles de envío durante el cierre de compra para que las compras futuras sean más rápidas.

Consulte [Opciones de pago](payments-options.md#fastlane-button) para obtener más información.

1. En la barra lateral _Admin_, vaya a **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. En el panel izquierdo, expanda **[!UICONTROL Sales]** y elija **[!UICONTROL Payment Methods]**.
1. Expanda la sección _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.
1. En la sección _[!UICONTROL Payment Services]_, expanda la sección&#x200B;_[!UICONTROL Fastlane]_.
1. Para habilitarlo, seleccione `Yes` para **[!UICONTROL Enable Fastlane]** (`No` lo deshabilita).

   >[!NOTE]
   >
   > Si [!UICONTROL Fastlane] está habilitado, la opción de pago [!UICONTROL Credit Card Fields] está deshabilitada.

1. Para **[!UICONTROL Title]**, escriba texto (si es necesario) para cambiar el nombre del método de pago como se muestra durante el cierre de compra. El título predeterminado es `Credit Card (via Fastlane)`
1. Para [establecer la acción de pago](production.md#set-payment-services-as-payment-method), seleccione **[!UICONTROL Authorize]** o **Autorizar y capturar**.
1. Para habilitar **[!UICONTROL 3D Secure Authentication for Fastlane]** (`Off` de forma predeterminada), elija `When required` para cumplir con las regulaciones de la UE o `Always` para agregar una capa de protección contra fraudes adicional.

   >[!NOTE]
   >
   > Si el emisor de la tarjeta requiere autenticación 3D Secure, este paso no se puede omitir, independientemente de la configuración de [!UICONTROL Payment Services].

1. Para priorizar un método de pago en la página de cierre de compra, proporcione un valor `Numeric Only` en el campo **[!UICONTROL Sort order]**.
1. Especifique si la marca [!UICONTROL Fastlane] está habilitada durante el cierre de compra en Adobe Commerce estableciendo el campo **[!UICONTROL Enable messaging]** en `Yes`.
1. Haga clic en **[!UICONTROL Save Config]** para guardar los cambios.
1. Vaya a **[!UICONTROL System]** > **[!UICONTROL Cache Management]** y, a continuación, haga clic en **[!UICONTROL Flush Cache]** para actualizar todas las cachés no válidas.

| Campo | Ámbito | Descripción |
|---|---|---|
| [!UICONTROL Enable Fastlane] | vista de tienda | Habilitar o deshabilitar [!DNL Fastlane] en la página de cierre de compra. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Title] | vista de tienda | Añada el texto que se mostrará como título para esta opción de pago en la vista Método de pago durante el cierre de compra. El valor predeterminado es `Credit Card (via Fastlane)`. Opciones: [!UICONTROL text field] |
| [!UICONTROL Payment Action] | sitio web | La [acción de pago](https://experienceleague.adobe.com/es/docs/commerce-admin/config/sales/payment-methods/payment-methods) para el método de pago especificado. Opciones: [!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL 3D Secure authentication] | vista de tienda | Habilitar o deshabilitar la autenticación segura en 3D para Fastlane[&#128279;](security.md#3ds). Opciones: [!UICONTROL Always] / [!UICONTROL When Required] / [!UICONTROL Off] |
| [!UICONTROL Sort order] | vista de tienda | El criterio de ordenación para el método de pago especificado en la página de pago. Valor `Numeric Only` |
| [!UICONTROL Enable messaging] | vista de tienda | Especifique si la marca [!UICONTROL Fastlane] está habilitada durante el cierre de compra en Adobe Commerce. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |

### Opcional. Configuración de estilo avanzada

Esta configuración opcional puede personalizar el modo en que [!UICONTROL Fastlane] se muestra en el sitio web.

>[!TIP]
>
>Los estilos que no cumplen las directrices de accesibilidad vuelven a la configuración predeterminada.

1. En la sección _[!UICONTROL Payment Services]_, vaya a la sección&#x200B;_[!UICONTROL Fastlane]_.
1. Expanda la sección _[!UICONTROL Advanced Style Settings (optional)]_.
1. Modifique la configuración según sea necesario.
1. Haga clic en **[!UICONTROL Save Config]** para guardar los cambios.

Consulte [Documentos de desarrolladores de PayPal](https://developer.paypal.com/limited-release/accelerated-checkout-bt/) para obtener más información sobre la personalización.

#### Configuración raíz

Esta configuración opcional modifica el componente de cierre de compra general [!UICONTROL Fastlane].

| Campo | Ámbito | Descripción |
|---|---|---|
| [!UICONTROL Background Color] | vista de tienda | Define el color de fondo del componente. Solo `RGB` valores |
| [!UICONTROL Border Color] | vista de tienda | Define el color del borde del componente. Solo `RGB` valores |
| [!UICONTROL Font Family] | vista de tienda | Establece la fuente del componente. Solo se muestran las fuentes disponibles en la temática |
| [!UICONTROL Font Size Base] | vista de tienda | Define el tamaño de la fuente. Solo valores de `px` (píxel) |
| [!UICONTROL Padding] | vista de tienda | Establece el relleno en el componente. Solo valores de `px` (píxel) |
| [!UICONTROL Primary Color] | vista de tienda | Define el color principal del componente. Solo `RGB` valores |
| [!UICONTROL Text Color] | vista de tienda | Define el color principal del texto en el componente. Solo `RGB` valores |

#### Configuración de entrada

Esta configuración opcional se aplica a los campos de entrada del cliente del componente [!UICONTROL Fastlane].

| Campo | Ámbito | Descripción |
|---|---|---|
| [!UICONTROL Background Color] | vista de tienda | Define el color de fondo del componente. Solo `RGB` valores |
| [!UICONTROL Border Color] | vista de tienda | Define el color del borde del componente. Solo `RGB` valores |
| [!UICONTROL Border Radius] | vista de tienda | Define el radio del borde. Solo valores de `px` (píxel) |
| [!UICONTROL Border Width] | vista de tienda | Define la anchura del borde. Solo valores de `px` (píxel) |
| [!UICONTROL Focus Border Color] | vista de tienda | Define el color del borde de enfoque del componente. Solo `RGB` valores |
| [!UICONTROL Text Color Base] | vista de tienda | Define el color principal del texto en el componente. Solo `RGB` valores |

## [!UICONTROL Apple Pay]

Con [!DNL Apple Pay], los comerciantes pueden ofrecer una experiencia de pago segura, rápida y sin problemas, que admite hasta 99 dominios por cuenta de comerciante. En **Safari** (macOS y iOS), el botón [!DNL Apple Pay] rellena automáticamente la información de pago, contacto y envío desde el dispositivo del cliente, tanto al principio del cierre de compra (express) como en la página final de cierre de compra. En **Chrome, Firefox o Microsoft Edge**, [!DNL Apple Pay] está disponible durante **el pago y envío exprés** y el **paso de pago final**. En el escritorio, un código QR y un **iPhone** (iOS 18 o posterior) permiten al comprador finalizar el pago en la hoja Apple Pay. Asegúrese de que **[!UICONTROL Show Apple Pay on product detail page]** u otras ubicaciones estén habilitadas donde desee realizar la desprotección rápida.

>[!IMPORTANT]
>
> Apple rechaza los pagos de dominios no verificados. Los comerciantes deben verificar cualquier dominio donde se utilicen botones de Apple Pay. Existen restricciones de país. Consulta la [documentación de Apple Pay](https://developer.apple.com/documentation/applepayontheweb/) para obtener más información sobre los requisitos de verificación de dominio.

Consulte [Opciones de pago](payments-options.md#apple-pay-button) para obtener más información.

1. En la barra lateral _Admin_, vaya a **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. En el panel izquierdo, expanda **[!UICONTROL Sales]** y elija **[!UICONTROL Payment Methods]**.
1. Expanda la sección _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.
1. En la sección _[!UICONTROL Payment Services]_, expanda la sección&#x200B;_[!UICONTROL Apple Pay]_.
1. Para **[!UICONTROL Title]**, escriba texto (si es necesario) para cambiar el nombre del método de pago como se muestra durante el cierre de compra.
1. Para [establecer la acción de pago](production.md#set-payment-services-as-payment-method), seleccione **[!UICONTROL Authorize]** o **[!UICONTROL Authorize and Capture]**.
1. Especifique si la opción [!DNL Apple Pay] está habilitada en Adobe Commerce seleccionando `Yes` en las siguientes opciones según sea necesario:
   * **[!UICONTROL Show Apple Pay on checkout page]**
   * **[!UICONTROL Show Apple Pay at start of checkout]**
   * **[!UICONTROL Show Apple Pay on product detail page]**
   * **[!UICONTROL Show Apple Pay in mini cart preview]**
   * **[!UICONTROL Show Apple Pay on cart page]**
1. Para habilitar el modo de depuración, seleccione `Yes` para **[!UICONTROL Debug Mode]** (`No` lo deshabilita).
1. Para guardar los cambios, haga clic en **[!UICONTROL Save Config]**
1. Vaya a **[!UICONTROL System]** > **[!UICONTROL Cache Management]** y, a continuación, haga clic en **[!UICONTROL Flush Cache]** para actualizar todas las cachés no válidas.

### Opciones de configuración

| Campo | Ámbito | Descripción |
|---|---|---|
| [!UICONTROL Title] | vista de tienda | Añada el texto que se mostrará como título para esta opción de pago en la vista Método de pago durante el cierre de compra. Opciones: [!UICONTROL text field] |
| [!UICONTROL Payment Action] | sitio web | La [acción de pago](https://experienceleague.adobe.com/es/docs/commerce-admin/config/sales/payment-methods/payment-methods) para el método de pago especificado. Opciones: [!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL Show Apple Pay on checkout page] | sitio web | Habilitar o deshabilitar [!DNL Apple Pay] en la página de cierre de compra. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Apple Pay at start of checkout] | vista de tienda | Habilitar o deshabilitar [!DNL Apple Pay] al inicio del flujo de cierre de compra. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Sort order] | vista de tienda | El criterio de ordenación para el método de pago especificado en la página de pago. Valor `Numeric Only` |
| [!UICONTROL Show Apple Pay on product detail page] | vista de tienda | Habilite o deshabilite [!DNL Apple Pay] en la página de detalles del producto. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Apple Pay in mini cart preview] | vista de tienda | Habilite o deshabilite [!DNL Apple Pay] en la vista previa del minicarrito. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Apple Pay on cart page] | vista de tienda | Habilite o deshabilite [!DNL Apple Pay] en la página del carro de compras. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Debug Mode] | sitio web | Habilite o deshabilite el modo de depuración. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## [!UICONTROL Google Pay]

La opción de pago [!UICONTROL Google Pay] permite que el comerciante ofrezca Google Pay a sus compradores, que pueden usar Google Wallet en sus dispositivos para realizar compras.

Consulte [Opciones de pago](payments-options.md#google-pay-button) para obtener más información.

1. En la barra lateral _Admin_, vaya a **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. En el panel izquierdo, expanda **[!UICONTROL Sales]** y elija **[!UICONTROL Payment Methods]**.
1. Expanda la sección _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.
1. En la sección _[!UICONTROL Payment Services]_, expanda la sección&#x200B;_[!UICONTROL Google Pay]_.
1. (Opcional) Cambie el nombre del método de pago mostrado durante el cierre de compra introduciendo el nuevo nombre en el campo **[!UICONTROL Title]**.
1. [Establece la acción de pago](production.md#set-payment-services-as-payment-method) seleccionando **[!UICONTROL Authorize]** o **[!UICONTROL Authorize and Capture]**.
1. Especifique si la opción [!DNL Google Pay] está habilitada en Adobe Commerce seleccionando `Yes` en las siguientes opciones según sea necesario:
   * **[!UICONTROL Show Google Pay on checkout page]**
   * **[!UICONTROL Show Google Pay at start of checkout]**
   * **[!UICONTROL Show Google Pay on product detail page]**
   * **[!UICONTROL Show Google Pay in mini cart preview]**
   * **[!UICONTROL Show Google Pay on cart page]**
1. Para elegir si los compradores ven una página de **revisión de Google Pay** independiente después de la hoja de pago de Google Pay, establece **[!UICONTROL Skip Review]** en `Yes` o `No`. Cuando se establece en `Yes`, los flujos urgentes admitidos muestran **métodos de envío en la hoja Google Pay** (devoluciones de llamadas de envío del lado del cliente) y pueden completarse sin el paso de revisión adicional. Cuando se establece en `No`, los compradores pueden confirmar el envío y los totales en la página de revisión antes de pagar.
1. Para habilitar **[!UICONTROL 3D Secure authentication]** (`Off` de forma predeterminada), elija `Always` o `When required`.
1. Para habilitar el modo de depuración, seleccione `Yes` para **[!UICONTROL Debug Mode]** (`No` lo deshabilita).
1. Configure el aspecto del botón _[!UICONTROL Google Pay]_&#x200B;seleccionando **[!UICONTROL Button Color]**,**[!UICONTROL Button Type]**&#x200B;y **[!UICONTROL Button Style]**&#x200B;según sea necesario.
1. Para establecer la altura, utilice el valor predeterminado para la altura definida en **[!UICONTROL Button Style]**.
1. Para guardar los cambios, haga clic en **[!UICONTROL Save Config]**
1. Vaya a **[!UICONTROL System]** > **[!UICONTROL Cache Management]** y, a continuación, haga clic en **[!UICONTROL Flush Cache]** para actualizar todas las cachés no válidas.

### Opciones de configuración

| Campo | Ámbito | Descripción |
|---|---|---|
| [!UICONTROL Title] | vista de tienda | Especifica la etiqueta de texto que se muestra para esta opción de pago en la vista Método de pago durante el cierre de compra. Opciones: `[!UICONTROL text field]` |
| [!UICONTROL Payment Action] | sitio web | La [acción de pago](https://experienceleague.adobe.com/es/docs/commerce-admin/config/sales/payment-methods/payment-methods) para el método de pago especificado. Opciones: `[!UICONTROL Authorize]` / `[!UICONTROL Authorize and Capture]` |
| [!UICONTROL Show Google Pay on checkout page] | sitio web | Habilitar o deshabilitar [!DNL Google Pay] en la página de cierre de compra. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Google Pay at start of checkout] | vista de tienda | Habilitar o deshabilitar [!DNL Google Pay] al inicio del flujo de cierre de compra. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Sort order] | vista de tienda | El criterio de ordenación para el método de pago especificado en la página de pago. Valor `Numeric Only` |
| [!UICONTROL Show Google Pay on product detail page] | vista de tienda | Habilite o deshabilite [!DNL Google Pay] en la página de detalles del producto. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Google Pay in mini cart preview] | vista de tienda | Habilite o deshabilite [!DNL Google Pay] en la vista previa del minicarrito. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show Google Pay on cart page] | vista de tienda | Habilite o deshabilite [!DNL Google Pay] en la página del carro de compras. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Skip Review] | vista de tienda | Cuando se establece en `[!UICONTROL Yes]`, los flujos urgentes de [!DNL Google Pay] aptos pueden omitir la página de revisión independiente después de la hoja de pago; los métodos de envío aparecen en la hoja de Google Pay. Cuando se establece en `[!UICONTROL No]`, los compradores pasan a la página de revisión para confirmar el envío y los totales. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL 3D Secure authentication] | vista de tienda | Habilitar o deshabilitar [autenticación 3D Secure](security.md#3ds). Opciones: [!UICONTROL Always] / [!UICONTROL When Required] / [!UICONTROL Off] |
| [!UICONTROL Debug Mode] | sitio web | Habilite o deshabilite el modo de depuración. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Button Color] | Vista de tienda | Definir color del botón [!DNL Google Pay]. Opciones: `[!UICONTROL Default]` / `[!UICONTROL Black]` / `[!UICONTROL White]` |
| [!UICONTROL Button Type] | Vista de tienda | Definir tipo del botón [!DNL Google Pay]. Opciones: `[!UICONTROL buy]` / `[!UICONTROL checkout]` / `[!UICONTROL order]` / `[!UICONTROL pay]` / `[!UICONTROL plain]` |

Consulte la documentación de [opciones de objeto de solicitud de API de Google Pay](https://developers.google.com/pay/api/web/reference/request-objects) para obtener más información.

## [!DNL PayPal Payment Buttons]

Las opciones de pago de [!DNL PayPal payment buttons] proporcionan un proceso de pago simple, rápido y seguro para tu cliente.

Consulte [Opciones de pago](payments-options.md#paypal-payment-buttons) para obtener más información.

Configurar [!DNL PayPal payment buttons]

Puede activar y configurar las opciones de pago de los botones de pago de PayPal en Admin:

En [!DNL Payment Services] 2.17.0 o posterior, **[!UICONTROL Skip Review]** controla si Pago y envío con PayPal Express incluye una página de revisión de comerciante después de que el comprador abandone el modal de pago de PayPal. Esta página de revisión es independiente del modo de pago de PayPal. Consulte la [página de revisión de PayPal Express](payments-options.md#paypal-express-review-page) para obtener más información.

1. En la barra lateral _Admin_, vaya a **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. En el panel izquierdo, expanda **[!UICONTROL Sales]** y elija **[!UICONTROL Payment Methods]**.
1. Expanda la sección _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.
1. En la sección _[!UICONTROL Payment Services]_, expanda la sección&#x200B;_[!UICONTROL PayPal payment buttons]_.
1. Para cambiar el nombre de la forma de pago como se muestra durante el cierre de compra, edite el campo _[!UICONTROL Title]_.
1. Para [establecer la acción de pago](production.md#set-payment-services-as-payment-method), seleccione **[!UICONTROL Authorize]** o **[!UICONTROL Authorize and Capture]**.
1. Para Pago y envío con PayPal Express, establece **[!UICONTROL Skip Review]** en `No` para mostrar la página de revisión del comerciante antes de que el comprador realice el pedido o `Yes` para omitirlo.
1. Para priorizar un método de pago en la página de cierre de compra, proporcione un valor `Numeric Only` en el campo **[!UICONTROL Sort order]**.
1. Para habilitar/deshabilitar la [mensajería de pago posterior](payments-options.md#pay-later-button), seleccione `Yes`/`No` para **[!UICONTROL Display Pay Later Message]**.

   * Si habilitas [Pagar más tarde](payments-options.md#pay-later-button), se mostrará un botón modal **[!UICONTROL Configure Messaging]** para que puedas establecer los estilos de **[!UICONTROL PayPal Pay Later messaging]**.

1. Especifique dónde están habilitados los botones de pago de PayPal en Adobe Commerce seleccionando `Yes` en las siguientes opciones según sea necesario:
   * **[!UICONTROL Show buttons on checkout page]**
   * **[!UICONTROL Show buttons at start of checkout]**
   * **[!UICONTROL Show buttons on product detail page]**
   * **[!UICONTROL Show buttons in mini cart preview]**
   * **[!UICONTROL Show buttons on cart page]**
1. Para habilitar la opción Venmo como pago, selecciona `Yes` para **[!UICONTROL Venmo Enabled]**.
1. Para habilitar las tarjetas de crédito y débito como opción de pago (botón PayPal Smart), selecciona `Yes` para **[!UICONTROL Credit and Debit Card Enabled]**.
1. Para habilitar/deshabilitar la opción de pago [PayPal más tarde](payments-options.md#pay-later-button), selecciona `Yes`/`No` para **[!UICONTROL PayPal Pay Later Enabled]**.
1. Para habilitar el modo de depuración, seleccione `Yes` para **[!UICONTROL Debug Mode]** (`No` lo deshabilita).
1. Para guardar los cambios, haga clic en **[!UICONTROL Save Config]**
1. Vaya a **[!UICONTROL System]** > **[!UICONTROL Cache Management]** y, a continuación, haga clic en **[!UICONTROL Flush Cache]** para actualizar todas las cachés no válidas.

### Opciones de configuración

| Campo | Ámbito | Descripción |
|---|---|---|
| [!UICONTROL Title] | vista de tienda | Agrega el texto que se mostrará como título para esta opción de pago en la vista Método de pago durante el cierre de compra. Opciones: campo de texto |
| [!UICONTROL Payment Action] | sitio web | La [acción de pago](https://experienceleague.adobe.com/es/docs/commerce-admin/config/sales/payment-methods/payment-methods#payment-actions){target="_blank"} para el método de pago especificado. Opciones: [!UICONTROL Authorize] / [!UICONTROL Authorize and Capture] |
| [!UICONTROL Skip Review] | vista de tienda | En [!DNL Payment Services] 2.17.0 o posterior, controla la página de revisión de comerciantes para el pago y envío de PayPal Express. Configúrelo en `[!UICONTROL No]` para mostrar la página después del modal de pago de PayPal o en `[!UICONTROL Yes]` para omitirla. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]`. Predeterminado: `[!UICONTROL Yes]`. |
| [!UICONTROL Display Pay Later Message] | sitio web | Activa o desactiva la mensajería PayPal Más tarde en el carro de compras, la página de productos, el minicarrito y durante el flujo de pago. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Configure Messaging] | vista de tienda | Modifica los estilos de mensajería PayPal más tarde. Opciones: `[!UICONTROL Product page]` / `[!UICONTROL Cart]` |
| [!UICONTROL Show buttons on checkout page] | vista de tienda | Habilitar o deshabilitar [!DNL PayPal payment buttons] en la página de cierre de compra. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show buttons at start of checkout] | vista de tienda | Habilitar o deshabilitar [!DNL PayPal payment buttons] al inicio del flujo de cierre de compra. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Sort order] | vista de tienda | El criterio de ordenación para el método de pago especificado en la página de pago. Valor `Numeric Only` |
| [!UICONTROL Show buttons on product detail page] | vista de tienda | Habilite o deshabilite [!DNL PayPal payment buttons] en la página de detalles del producto. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show buttons in mini cart preview] | vista de tienda | Habilite o deshabilite [!DNL PayPal payment buttons] en la vista previa del minicarrito. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Show buttons on cart page] | vista de tienda | Habilite o deshabilite [!DNL PayPal payment buttons] en la página del carro de compras. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL App Switch] | vista de tienda | Esta opción solo se aplica a los comerciantes y compradores de **US**. Cuando estén activados, todos los pagos Express PayPal intentarán pasar a través de la aplicación móvil PayPal cuando estén disponibles. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Contact Preference] | vista de tienda | Esta opción solo se aplica a los comerciantes y compradores de **US**. Si se establece en **yes**, el correo electrónico y el número de teléfono de los compradores aparecerán en el modo de pago de PayPal. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Venmo Enabled] | vista de tienda | Activa o desactiva la opción de pago Venmo donde se muestran los botones de pago. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Credit and Debit Card Enabled] | vista de tienda | Activa o desactiva las opciones de tarjeta de crédito y débito donde se muestran los botones de pago. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL PayPal Pay Later Enabled] | vista de tienda | Activar o desactivar la opción de pago PayPal Más tarde en la que se muestran los botones de pago. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Debug Mode] | sitio web | Habilite o deshabilite el modo de depuración. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## Métodos de pago locales

Los métodos de pago locales (LPM) proporcionan soporte para métodos de pago específicos de la región y locales, como transferencias bancarias y soluciones de pago localizadas, junto con las opciones existentes basadas en tarjetas. Los comerciantes pueden habilitar o deshabilitar los LPM disponibles directamente desde la configuración de Commerce. Consulte [Opciones de pago](payments-options.md#local-payment-methods) para obtener más información sobre los métodos disponibles.

1. En la barra lateral _Admin_, vaya a **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. En el panel izquierdo, expanda **[!UICONTROL Sales]** y elija **[!UICONTROL Payment Methods]**.
1. Expanda la sección _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.
1. En la sección _[!UICONTROL Payment Services]_, expanda la sección&#x200B;_[!UICONTROL Local Payment Methods]_.
1. Para **[!UICONTROL Active]**, seleccione `Yes` para habilitar los LPM o `No` para deshabilitarlos.
1. Para **[!UICONTROL Title]**, escriba el texto que se mostrará como nombre de método de pago durante el cierre de compra. Este título también aparece en la cuadrícula del pedido de ventas.
1. Para **[!UICONTROL Allowed Payment Methods]**, selecciona los métodos de pago que deseas ofrecer. Los métodos disponibles dependen de la dirección de facturación del comprador y de la divisa base del sitio web.
1. Para **[!UICONTROL Sort Order]**, introduzca un valor numérico para determinar la posición de visualización de las LPM dentro de la lista de métodos de pago disponibles.
1. Para guardar los cambios, haga clic en **[!UICONTROL Save Config]**.
1. Vaya a **[!UICONTROL System]** > **[!UICONTROL Cache Management]** y, a continuación, haga clic en **[!UICONTROL Flush Cache]** para actualizar todas las cachés no válidas.

### Opciones de configuración

| Campo | Ámbito | Descripción |
|---|---|---|
| [!UICONTROL Active] | sitio web | Habilite o deshabilite los métodos de pago locales. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Title] | vista de tienda | El nombre del método de pago mostrado durante el cierre de compra y en la cuadrícula del pedido de ventas. Opciones: [!UICONTROL text field] |
| [!UICONTROL Allowed Payment Methods] | sitio web | Select qué LPM ofrecer. Los métodos solo son visibles para los clientes cuya dirección de facturación y moneda del sitio web coinciden con los requisitos del método. Opciones: `Bancontact` / `BLIK` / `eps` / `iDEAL` / `MyBank` / `Przelewy24` |
| [!UICONTROL Sort Order] | vista de tienda | La posición de visualización del grupo LPM dentro de la lista de métodos de pago disponibles. Esta configuración se aplica a todos los LPM como grupo; los LPM individuales no se pueden ordenar de forma independiente. Valor `Numeric Only` |

>[!NOTE]
>
>Cada método de pago local (LPM) tiene requisitos específicos de país y moneda. Un método de pago solo aparece cuando el país de dirección de facturación del cliente y la moneda base del sitio web coinciden con esos requisitos. Por ejemplo, Bancontact solo aparece para clientes con una dirección de facturación belga cuando la moneda base es EUR.

## Artículos de línea

Los artículos de línea envían información detallada del pedido a PayPal, incluidos detalles del producto, cantidades y precios. El sistema activa esta función de forma predeterminada. Consulte [Elementos de línea](line-items.md) para obtener más información.

### Opciones de configuración

| Campo | Ámbito | Descripción |
|---|---|---|
| [!UICONTROL Line Items Enabled] | sitio web | Activa o desactiva el envío de artículos de línea y el desglose de importes a PayPal. Deshabilite esta configuración si usa extensiones de terceros que agregan tarifas personalizadas no admitidas por [!DNL Payment Services]. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## Estilo de botón

También puede configurar las opciones _[!UICONTROL Button style]_&#x200B;de los botones de pago:

1. En la barra lateral _Admin_, vaya a **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**.
1. En el panel izquierdo, expanda **[!UICONTROL Sales]** y elija **[!UICONTROL Payment Methods]**.
1. Expanda la sección _[!UICONTROL FEATURED ADOBE PAYMENT SOLUTION]_.
1. En la sección _[!UICONTROL Payment Services]_, expanda la sección&#x200B;_[!UICONTROL PayPal Smart Button Styling]_.
1. Para establecer el diseño, seleccione `Vertical` o `Horizontal` para **[!UICONTROL Layout]**
1. Para establecer el color, seleccione uno de los colores disponibles en **[!UICONTROL Color]**.
1. Para establecer la forma, seleccione `Rectangular` o `Pill` para **[!UICONTROL Shape]**.
1. Para usar la altura predeterminada, seleccione `Yes` o `No` para **[!UICONTROL Use Default Height]**.
1. Para establecer la altura personalizada, agregue la altura de píxeles deseada para **[!UICONTROL Height]**.
1. Para establecer el lema, seleccione `Yes` o `No` para **[!UICONTROL Tagline]**.
1. Para guardar los cambios, haga clic en **[!UICONTROL Save Config]**
1. Vaya a **[!UICONTROL System]** > **[!UICONTROL Cache Management]** y, a continuación, haga clic en **[!UICONTROL Flush Cache]** para actualizar todas las cachés no válidas.

### Opciones de configuración

| Campo | Ámbito | Descripción |
|--- |--- |--- |
| [!UICONTROL Layout] | Vista de tienda | Define el estilo del diseño de los botones de pago de PayPal. Opciones: `[!UICONTROL Vertical]` / `[!UICONTROL Horizontal]` |
| [!UICONTROL Color] | Vista de tienda | Define el color de los botones de pago de PayPal. Opciones: [!UICONTROL Blue] / `[!UICONTROL Gold]` / `[!UICONTROL Silver]` / `[!UICONTROL White]` / `[!UICONTROL Black]` |
| [!UICONTROL Shape] | Vista de tienda | Define la forma de los botones de pago de PayPal. Opciones: `[!UICONTROL Rectangular]` / `[!UICONTROL Pill]` |
| [!UICONTROL Use Default Height] | Vista de tienda | Define si los botones de pago de PayPal utilizan una altura predeterminada. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |
| [!UICONTROL Height] | Vista de tienda | Definir la altura de los botones de pago de PayPal. Valor predeterminado: ninguno |
| [!UICONTROL Label] | Vista de tienda | Define la etiqueta que aparece en los botones de pago de PayPal. Opciones: `[!UICONTROL PayPal]` / `[!UICONTROL Checkout]` / `[!UICONTROL Buynow]` / `[!UICONTROL Pay]` / `[!UICONTROL Installment]` |
| [!UICONTROL Tagline] | Vista de tienda | Habilita el lema. Opciones: `[!UICONTROL Yes]` / `[!UICONTROL No]` |

## Vaciar la caché

Si cambia la configuración en _Configuración_, vacíe manualmente la caché para que el almacén muestre las configuraciones más recientes.

1. En la barra lateral _Admin_, vaya a **[!UICONTROL System]** > **[!UICONTROL Cache Management]**.
1. Haga clic en **[!UICONTROL Flush Cache]** para actualizar todas las cachés no válidas.

Si algún tipo de caché de la tabla Administración de caché tiene un estado `INVALIDATED`, es posible que el almacén no muestre la configuración más reciente para ese elemento. Vacíe la caché para actualizar el almacén y mostrar la configuración más reciente.

Para asegurarse de que la tienda muestre la configuración correcta, [vacíe la caché](https://experienceleague.adobe.com/es/docs/commerce-admin/systems/tools/cache-management) periódicamente.

## Configurar funciones

Para asegurarse de que los usuarios administradores puedan crear y administrar pedidos en el administrador de Commerce, habilite los recursos específicos de [!DNL Payment Services] en los roles de usuario.

Para obtener información sobre cómo administrar las funciones, consulte [Funciones de usuario](https://experienceleague.adobe.com/es/docs/commerce-admin/systems/user-accounts/permissions-user-roles).

Al asignar recursos a la función, debe seleccionar:

* **Pagar con[!DNL Payment Services]**: este recurso garantiza que cuando cree un pedido en el administrador, las tarjetas de crédito de [!DNL Payment Services] estén disponibles como método de pago. Si selecciona el recurso principal **Actions**, también se seleccionará este recurso.

* **[!DNL Payment Services]**: este recurso incluye los recursos **Dashboard** y **proxy de servicios SaaS**, que también se deben seleccionar. Garantizan que [!DNL Payment Services] aparezca en el menú _Ventas_.

  ![Recursos de servicios de pago](assets/roles-payments.png){width="400" zoomable="yes"}


## Bóveda de tarjetas

Puede habilitar una funcionalidad que permita a los clientes guardar la información de su tarjeta de crédito en Mi cuenta para usarla en futuras compras.

También puede utilizar el depósito de tarjetas en el Administrador para completar pedidos posteriores para clientes existentes.

Habilite o deshabilite el depósito de tarjetas en la [configuración del campo de tarjeta de crédito](#credit-card-fields).

Consulte [Avalúo de tarjetas de crédito](vaulting.md) para obtener más información.

## 3DS

3DS protege a clientes y comerciantes de actividades fraudulentas en sus tiendas y permite el cumplimiento de las normas de la Unión Europea (UE).

Habilitar o deshabilitar 3DS en la [configuración del campo de la tarjeta de crédito](#credit-card-fields).

Consulte [3DS en Seguridad](security.md#3ds) para obtener más información.

## Usar varias cuentas de PayPal

En [!UICONTROL Payment Services], puedes usar varias cuentas de PayPal dentro de **una** cuenta de comerciante en el nivel de sitio web. Por ejemplo, si tienes tiendas en varios países (que usan [divisas](https://experienceleague.adobe.com/es/docs/commerce-admin/stores-sales/site-store/currency/currency) diferentes) o quieres usar Adobe Commerce para algunas partes de tu negocio pero no para _todas_, puedes configurar tu cuenta de comerciante para que use varias cuentas de PayPal.

Vea [Sitio, tienda y ámbito de vista](https://experienceleague.adobe.com/es/docs/commerce-admin/start/setup/websites-stores-views) para obtener más información sobre la jerarquía de sitios web, tiendas y vistas de tiendas.

Para conectar una cuenta de PayPal **diferente a un sitio web individual** desde el administrador una vez que se hayan completado los **servicios globales** de Commerce y la incorporación a PayPal, usa **[!UICONTROL Connect different account]** en el ámbito **[!UICONTROL Website]**. Ver [Conectar una cuenta PayPal diferente para un sitio web](#connect-a-different-paypal-account-for-a-website).

Consulte [Configuración de la línea de comandos](configure-cli.md#configure-scope-via-cli) para obtener más información sobre cómo configurar ámbitos para varias cuentas de PayPal a través de CLI.

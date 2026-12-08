---
title: Conectar su instancia
description: Conecte la instancia de Commerce con una clave de API y una clave privada, y especifique el espacio de datos en la configuración.
exl-id: 5038fd31-bac5-419e-a172-66919a9b5272
feature: Payments, Checkout, Configuration, Paas
badgePaas: label="Solo PaaS" type="Informative" url="https://experienceleague.adobe.com/es/docs/commerce/user-guides/product-solutions" tooltip="Se aplica solo a proyectos de Adobe Commerce en la nube (infraestructura PaaS administrada por Adobe) y a proyectos locales."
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
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
source-git-commit: 20ab5fb7258af593b0c8c6822b36eb4dcb693c62
workflow-type: tm+mt
source-wordcount: '710'
ht-degree: 0%
---

# Conectar su instancia

La instancia de Commerce se conecta mediante una clave de API y una clave privada, y se especifica el espacio de datos en la configuración mediante [Commerce Services Connector](../landing/saas.md). **Solo configuró esta conexión una vez.**

>[!VIDEO](https://video.tv.adobe.com/v/3448020?captions=spa)

>[!INFO]
>
> Vea nuestro vídeo de [[!DNL Adobe Commerce] Services Connector](https://experienceleague.adobe.com/es/docs/commerce-learn/tutorials/cloud-infrastructure-and-self-hosted/store-administration/adobe-commerce-services/configure-adobe-commerce-services-connector) para obtener más información.

* Si ya ha conectado *su instancia*, al obtener y utilizar sus credenciales de la API y configurar los servicios de Commerce, puede continuar con [la configuración de su zona protegida de pruebas](sandbox.md).
* Si todavía *necesita conectar su instancia*, vea la información en este tema sobre [obtención de credenciales de API](#obtain-api-credentials) y [configuración de los servicios de Commerce](#configure-commerce-services).
* Si *no está seguro de si la instancia está conectada*, vaya a **Sistema** > Servicios > **Conector de servicios de Commerce** y vea los valores de clave de API pública y privada en las secciones [!UICONTROL Sandbox Keys] y [!UICONTROL Production Keys], y los campos *Proyecto* y *Espacio de datos* en la sección [!UICONTROL SaaS Identifier]. Si esos valores están presentes, la instancia está conectada.

>[!NOTE]
>
>Todos los comerciantes con derecho a servicios de pago pueden utilizar un espacio de datos de producción y dos espacios de datos de prueba.

## Obtener credenciales de API

Para consumir un servicio SaaS de Commerce, debe usar las claves de API de su instancia (clave de API pública de Commerce y clave privada) tanto para la zona protegida como para la producción, que se crean y administran en su [Panel de Mi cuenta](https://account.magento.com/customer/account/login). [El par de claves](https://experienceleague.adobe.com/es/docs/commerce-admin/config/services/saas) se puede crear para una cuenta de Commerce (una para zona protegida y otra para producción), aunque solo se puede usar activamente un par a la vez.

>[!NOTE]
>
>¿Necesita ayuda para acceder a su panel de [!UICONTROL My Account]? Consulte [Crear una cuenta de Commerce](https://experienceleague.adobe.com/es/docs/commerce-admin/start/commerce-account/commerce-account-create).

Una vez creada, siempre encontrará una clave de API pública en el panel de Mi cuenta. Se puede copiar o eliminar según sea necesario. La clave de API privada se vuelve visible al crear una clave de API pública para simulación de pruebas o producción; solo está disponible para copiarla o guardarla en el cuadro de diálogo siguiente y no se puede acceder a ella posteriormente.

Un par de claves API determinado es válido para todos los servicios de Commerce en un entorno, por lo que si ya tiene los servicios de Commerce configurados para su instancia, su par de claves API ya estará presente en el conector de servicios de Commerce.

Si se pierde su clave de API, se debe [generar](../landing/saas.md#genapikey) un nuevo par de claves de API y [aplicar](../landing/saas.md#createsaasenv) a la configuración del Conector de servicios de Commerce en el administrador. Si se configuran claves incorrectas o no existe ninguna en la configuración, aparecerá un cuadro de diálogo de error de verificación de cuenta en Payment Services que le notificará que la cuenta no se ha verificado.

Ver una [lista de servicios de Commerce disponibles que usan la API](../landing/saas.md#availableservices).

Para obtener información sobre cómo generar una clave de API para entornos de zona protegida o de producción, consulte [Credenciales](../landing/saas.md#apikey).

>[!IMPORTANT]
>
>Se recomienda no volver a generar un par de claves de API *y* para cambiar el identificador de SaaS o el espacio de datos en una instancia de producción activa. Perderá datos de su instancia si se modifican.

## Configuración de servicios de Commerce

La misma clave de API se puede usar en todas las instancias, pero cada una debe tener su propio [espacio de datos SaaS](../landing/saas.md#saasenv).

>[!NOTE]
>
>Los comerciantes deben utilizar las mismas claves generadas para el MageID para sus derechos de pago.

Ahora que ha obtenido sus credenciales, puede configurar su proyecto SaaS y el espacio de datos Saas.

1. En la barra lateral _Admin_, vaya a **[!UICONTROL Sales]** > **[!UICONTROL [!DNL Payment Services]]**.
1. Haga clic en **[!UICONTROL Configure Commerce Services]**.

   Esta opción está visible si aún no ha configurado los servicios de Commerce para su cuenta.

   Se le dirigirá al área de configuración en Admin, **[!UICONTROL Stores]** > _[!UICONTROL Settings]_>**[!UICONTROL Configuration]**>**[!UICONTROL Commerce Services Connector]**, para configurar Commerce Services Connector.

1. Para configurar los servicios de Commerce, siga los pasos descritos en [Configuración de SaaS](../landing/saas.md#saasenv).

   >[!INFO]
   >
   > Vea nuestro vídeo de [[!DNL Adobe Commerce] Services Connector](https://experienceleague.adobe.com/es/docs/commerce-learn/tutorials/cloud-infrastructure-and-self-hosted/store-administration/adobe-commerce-services/configure-adobe-commerce-services-connector#configuration-faqs) para obtener más información.

## Extremo

[!DNL Payment Services] utiliza [Commerce Services Connector](../landing/saas.md) para conectarse a Commerce Services e implementarlo como SaaS. Este(a) [!DNL Commerce Services Connector] se comunica a través del extremo en:

* `commerce-beta.adobe.io` para entornos de espacio aislado.
* `commerce.adobe.io for` para entornos en vivo.

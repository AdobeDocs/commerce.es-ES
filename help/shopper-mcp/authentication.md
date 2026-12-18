---
title: Configuración de la autenticación de comprador
description: Permita que los compradores inicien sesión en su cuenta de [!DNL Adobe Commerce] desde un agente de IA para que el servidor MCP de comprador pueda administrar su carro de compras, pedidos y perfiles en su nombre.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '1591'
ht-degree: 3%
---

# Configurar la autenticación de comprador

La autenticación de comprador permite a un comprador iniciar sesión en su cuenta de [!DNL Adobe Commerce] desde un agente de IA, de modo que puede enviar solicitudes al servidor MCP de comprador como comprador registrado.

[!DNL Adobe Commerce] actúa como servidor de autorización de OAuth 2.0. El comprador siempre inicia sesión en su tienda, por lo que el agente nunca ve la contraseña del comprador:

1. El agente envía al comprador a la página de inicio de sesión de la tienda.
1. El comprador inicia sesión o crea una cuenta.
1. [!DNL Adobe Commerce] devuelve al agente un código de autorización de una sola vez.
1. El agente intercambia el código por un token de acceso y un token de actualización.
1. El servidor MCP del comprador llama a la API de GraphQL [!DNL Adobe Commerce] con el token de acceso. El token solo puede llamar a las operaciones de GraphQL incluidas en sus ámbitos.

El flujo utiliza la concesión del código de autorización de OAuth 2.0 con PKCE (clave de prueba para intercambio de código). La detección de productos no requiere autenticación de comprador.

>[!NOTE]
>
>El [!DNL Adobe Commerce Optimizer], los compradores inician sesión en su propio servidor de autorización de OAuth 2.0 y solo sus herramientas personalizadas reciben el token del comprador. Ver [Configurar la autenticación de comprador para Adobe Commerce Optimizer](authentication/aco-merchant.md) y, para los generadores de agentes, [Configurar un agente de IA para la autenticación de comprador](authentication/aco-agent.md).

## Antes de empezar {#before-you-begin}

- Compruebe que su implementación cumple con los [requisitos previos](prerequisites.md).
- Asegúrese de que su tienda y su instancia de [!DNL Adobe Commerce] se proporcionen a través de HTTPS.
- [!BADGE Solo PaaS]{type=Informative url="https://experienceleague.adobe.com/es/docs/commerce/user-guides/product-solutions" tooltip="Se aplica solo a proyectos de Adobe Commerce en la nube (infraestructura PaaS administrada por Adobe) y a proyectos locales."} [Instale el módulo de habilitación de autenticación MCP del comprador](authentication/install-module.md).
- Asegúrese de que su función de administrador pueda acceder a las páginas de MCP de comprador. Los roles con acceso a todos los recursos, como **[!UICONTROL Administrators]**, ya tienen acceso. Los roles personalizados no reciben los nuevos recursos automáticamente. Consulte [Permisos de administrador](#admin-permissions).

## Permisos de administración {#admin-permissions}

El MCP del comprador agrega un recurso **[!UICONTROL Agentic Commerce]** al nivel superior del árbol de recursos de rol. Para otorgarlo a un rol personalizado, vaya a **[!UICONTROL System]** > _[!UICONTROL Permissions]_>**[!UICONTROL User Roles]**, abra el rol y seleccione los recursos en la ficha **[!UICONTROL Role Resources]**. Consulte [Funciones de usuario](https://experienceleague.adobe.com/es/docs/commerce-admin/systems/user-accounts/permissions-user-roles).

>[!NOTE]
>
>[!BADGE Solo SaaS]{type=Positive url="https://experienceleague.adobe.com/es/docs/commerce/user-guides/product-solutions" tooltip="Solo se aplica a proyectos de Adobe Commerce as a Cloud Service (infraestructura de SaaS administrada por Adobe)."} Cada instancia incluye funciones predeterminadas. **[!UICONTROL Administrators (Default)]** y **[!UICONTROL Integrations (Default)]** tienen acceso a todos los recursos, incluido **[!UICONTROL Agentic Commerce]**. **[!UICONTROL Developers (Default)]** y **[!UICONTROL Users (Default)]** no incluyen los recursos de **[!UICONTROL Agentic Commerce]**. No puede cambiar el nombre de las funciones predeterminadas ni eliminarlas, pero puede editar sus recursos del mismo modo. Antes de hacer clic en **[!UICONTROL Save Role]**, abra la ficha **[!UICONTROL Role Info]** y haga clic en **[!UICONTROL Confirm Identity]** junto a **[!UICONTROL Verify Identity with Adobe IMS]**. La función no se guardará hasta que se haya comprobado su identidad de Adobe.

| Recurso | Concede acceso a | ID de recurso |
| --- | --- | --- |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL OAuth 2.0 Clients]** | La página **[!UICONTROL OAuth 2.0 Clients]** | `AdobeCommerce_Oauth2Server::clients` |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** | La página **[!UICONTROL Shopper MCP]** y **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL Shopper MCP]** | `AdobeCommerce_ShopperMcpEnablement::shopper_mcp` |
| **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Configuration]** | **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL OAuth2]** | `AdobeCommerce_Oauth2Server::config` |

Los recursos **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** y **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Configuration]** muestran las secciones MCP del comprador y OAuth2 en la página de configuración de Commerce, pero no conceden acceso a la propia página. Para abrir la página de configuración (**[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]**), el rol también necesita el recurso principal del mismo nombre. Select en el árbol de recursos de roles.

Los cambios de función entrarán en vigor la próxima vez que un usuario inicie sesión. Después de cambiar una función, pida a los usuarios con esa función que cierren sesión y vuelvan a iniciarla.

Las páginas se encuentran en diferentes menús, según la IU de administración:

| IU de administración | Clientes de OAuth 2.0 | MCP de comprador |
| --- | --- | --- |
| IU de Unified Shell [!BADGE solo SaaS]{type=Positive tooltip="Solo se aplica a los proyectos de Adobe Commerce as a Cloud Service y Adobe Commerce Optimizer (infraestructura de SaaS administrada por Adobe)."} | **[!UICONTROL System]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL System]** > **[!UICONTROL Shopper MCP]** |
| IU clásica | **[!UICONTROL System]** > **[!UICONTROL Agentic Commerce]** > **[!UICONTROL OAuth 2.0 Clients]** | **[!UICONTROL System]** > **[!UICONTROL Agentic Commerce]** > **[!UICONTROL Shopper MCP]** |

## Paso 1: Registro de un cliente de OAuth 2.0 {#register-client}

Un cliente OAuth 2.0 identifica la aplicación que solicita acceso para el comprador.

1. En el Administrador de Commerce, abra la página **[!UICONTROL OAuth 2.0 Clients]**. Consulte [Permisos de administración](#admin-permissions) para ver la ruta de acceso del menú.

1. Haga clic en **[!UICONTROL New Client]**.

1. Escriba un **[!UICONTROL Name]**. Hay nuevos clientes activos.

1. En **[!UICONTROL Redirect URIs]**, escriba un URI por línea. El URI de redireccionamiento de cada solicitud debe coincidir exactamente con uno de estos valores.

   Cada URI debe ser absoluto y no tener ningún fragmento (`#`). Use `https`, `http` en `localhost`, `127.0.0.1` o `[::1]` para pruebas locales, o un esquema de uso privado como `com.example.app:` para aplicaciones nativas.

1. En **[!UICONTROL Allowed Scopes]**, seleccione los ámbitos que el cliente puede solicitar. Ver [ámbitos](#scopes).

1. Haga clic en **[!UICONTROL Save Client]**.

   ![Formulario de cliente de OAuth 2.0](assets/oauth2-client-form.png){width="500" zoomable="yes"}

1. Copie **[!UICONTROL Client ID]** y el secreto de cliente del mensaje de confirmación.

>[!WARNING]
>
>El secreto del cliente se muestra solo una vez. Guárdalo en un administrador de secretos. Nunca lo coloque en código de tienda, encabezados de solicitud MCP o control de código fuente.

>[!IMPORTANT]
>
>No se pide a los compradores que aprueben al cliente en una pantalla de consentimiento cuando inician sesión a través de una tienda sin encabezado. Al registrar un cliente, se aprueba para cada comprador que inicia sesión. Registre sólo los clientes en los que confía y conceda sólo los ámbitos que necesitan.

<!-- TBD (SME): How the client ID, client secret, and redirect URI are provided to Shopper MCP Server (MCP Registry), and which redirect URI Shopper MCP Server requires. -->

### Ámbitos {#scopes}

| Ámbito | Permite al agente |
| --- | --- |
| `cart_read` | Leer el carro de compras |
| `cart_write` | Agregar, actualizar y quitar elementos del carro de compras y desprotegerlos |
| `customer_orders_read` | Lea las órdenes del comprador |
| `customer_profile_read` | Leer la información de la cuenta del comprador |
| `customer_profile_write` | Actualizar la información de la cuenta del comprador |
| `customer_addresses_read` | Leer las direcciones del comprador |
| `customer_addresses_write` | Añadir, actualizar y eliminar las direcciones del comprador |
| `wishlist_read` | Leer la lista de deseos del comprador |

Un token de acceso solo puede llamar a las operaciones de GraphQL enlazadas a sus ámbitos. Se rechaza cualquier otra operación con un error `graphql-authorization`. Las consultas de catálogo, tienda y CMS no necesitan un ámbito.

## Paso 2: Configurar los ajustes de la tienda {#storefront-settings}

El servidor MCP del comprador recibe la dirección URL de la tienda y las direcciones URL de la directiva para cada vista de la tienda. Commerce utiliza la dirección URL de inicio de sesión para enviar a los compradores a la página de inicio de sesión correcta.

1. En el Administrador de Commerce, vaya a **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL Shopper MCP]**.

1. Select la vista de la tienda en el selector **[!UICONTROL Scope]**.

1. Expanda la sección **[!UICONTROL Storefront]** y revise los valores. Los campos vacíos muestran un valor sugerido.

   | Campo | Descripción |
   | --- | --- |
   | **[!UICONTROL Storefront URL]** | Página de inicio de la tienda donde los compradores continúan con el carro de compras. |
   | **[!UICONTROL Sign-in URL]** | Página de la tienda en la que los compradores inician sesión para vincular su cuenta con un agente de IA. Consulte [Paso 3](#sign-in-page). [!BADGE Solo PaaS]{type=Informative url="https://experienceleague.adobe.com/es/docs/commerce/user-guides/product-solutions" tooltip="Se aplica solo a proyectos de Adobe Commerce en la nube (infraestructura PaaS administrada por Adobe) y a proyectos locales."} El valor sugerido es la página de inicio de sesión nativa (`customer/account/login`) o `customer/login` cuando el módulo CDN [!DNL Fastly] está configurado con un ID de servicio y un token de API y el servicio [!DNL Fastly] enruta a [!DNL Edge Delivery Services]. |
   | **[!UICONTROL Privacy Policy URL]** | Página de política de privacidad de la tienda. |
   | **[!UICONTROL Terms of Service URL]** | Página de condiciones de servicio de la tienda. |

   Todos los valores deben ser `https` direcciones URL absolutas.

   ![Configuración de tienda MCP de comprador](assets/shopper-mcp-storefront-settings.png){width="500" zoomable="yes"}

1. Haga clic en **[!UICONTROL Save Config]**.

   Hasta que no guarde, la dirección URL de la tienda y la dirección URL de inicio de sesión utilizarán los valores sugeridos. La política de privacidad y las URL de los términos de servicio solo se publican después de guardar.

## Paso 3: Preparar la página de inicio de sesión {#sign-in-page}

La página de inicio de sesión es a donde el agente envía al comprador. La página recibe los parámetros de solicitud de OAuth 2.0 (`response_type`, `client_id`, `redirect_uri`, `scope`, `state`, `code_challenge`, `code_challenge_method`) en su cadena de consulta.

Sigue la guía de tu tienda:

| Tienda | Guía |
| --- | --- |
| Tienda Commerce con tecnología de [!DNL Edge Delivery Services] | [Preparar la página de inicio de sesión de Commerce Storefront](authentication/eds-storefront.md) |
| Otras tiendas sin encabezado | [Preparar una página de inicio de sesión de tienda sin encabezado](authentication/headless-storefront.md) |
| Tienda de Luma [!BADGE Solo PaaS]{type=Informative url="https://experienceleague.adobe.com/es/docs/commerce/user-guides/product-solutions" tooltip="Se aplica solo a proyectos de Adobe Commerce en la nube (infraestructura PaaS administrada por Adobe) y a proyectos locales."} | [Preparar la página de inicio de sesión en la tienda Luma](authentication/luma-storefront.md) |

### Enrutar las rutas de OAuth 2.0 en [!DNL Fastly] {#fastly}

[!BADGE Solo PaaS]{type=Informative url="https://experienceleague.adobe.com/es/docs/commerce/user-guides/product-solutions" tooltip="Se aplica solo a proyectos de Adobe Commerce en la nube (infraestructura PaaS administrada por Adobe) y a proyectos locales."}

Puede establecer el emisor del servidor de autorización en **[!UICONTROL Stores]** > **[!UICONTROL Settings]** > **[!UICONTROL Configuration]** > **[!UICONTROL Adobe Services]** > **[!UICONTROL OAuth2]** > **[!UICONTROL Issuer]**. Si deja el campo en blanco, el servidor utiliza la URL base segura de la vista de tienda.

Si [!DNL Fastly] sirve tanto la tienda [!DNL Edge Delivery Services] como [!DNL Adobe Commerce] en el mismo dominio, configure Fastly para enrutar solicitudes para las siguientes rutas a [!DNL Adobe Commerce]:

- `/oauth2ac/*`: extremo de autorización
- `/rest/V1/oauth2ac/*`: extremos de token, revocación e introspección
- `/.well-known/oauth-authorization-server`: metadatos del servidor de autorización
- `/.well-known/oauth2ac/jwks`: claves de firma

Si [!DNL Adobe Commerce] se ejecuta en un dominio diferente al de la tienda, establezca **[!UICONTROL Issuer]** en el dominio de la tienda y enrute las mismas rutas desde la CDN de la tienda a [!DNL Adobe Commerce]. Los metadatos generan cada extremo a partir del emisor.

Mantenga los encabezados de caché que envía [!DNL Adobe Commerce]: las respuestas de token no se pueden almacenar en caché, y los metadatos y las claves de firma se pueden almacenar en caché durante un corto tiempo.

## Paso 4: Activar el MCP del comprador {#activate}

Activation registra su tienda con el Shopper MCP Server, de modo que los agentes de IA puedan encontrar sus tiendas e iniciar sesión en sus compradores.

1. En el Administrador de Commerce, abra la página **[!UICONTROL Shopper MCP]**. Consulte [Permisos de administración](#admin-permissions) para ver la ruta de acceso del menú.

1. Haga clic en **[!UICONTROL Activate]**.

   **[!UICONTROL Status]** cambia a **[!UICONTROL Active]** y **[!UICONTROL Last published]** muestra la fecha y la hora de activación. **[!UICONTROL Registry entry]** enumera los extremos publicados y las vistas de la tienda.

   ![Página MCP del comprador](assets/shopper-mcp-activate.png){width="500" zoomable="yes"}

Para aplicar actualizaciones después de agregar o cambiar las vistas de la tienda o cambiar la configuración de la tienda, haz clic en **[!UICONTROL Republish]**.

Para desactivar el MCP del comprador, haga clic en **[!UICONTROL Deactivate]**.  La desactivación no quita el almacén del Registro.

El entorno de Commerce Services Connector determina el Registro: claves de producción publicadas en producción y claves de zona protegida publicadas en zona protegida. Para los extremos del Registro, vea [Extremos por región y entorno](connect.md#endpoints).

## Paso 5: Verificar la configuración {#verify}

1. Abra los metadatos del servidor de autorización y confirme que devuelve `200` con el emisor, los extremos y los ámbitos:

   | Implementación | URL de metadatos |
   | --- | --- |
   | [!DNL Adobe Commerce] en infraestructura en la nube o [!BADGE solo PaaS]{type=Informative url="https://experienceleague.adobe.com/es/docs/commerce/user-guides/product-solutions" tooltip="Se aplica solo a proyectos de Adobe Commerce en la nube (infraestructura PaaS administrada por Adobe) y a proyectos locales."} locales | `https://<store-domain>/.well-known/oauth-authorization-server` |
   | [!DNL Adobe Commerce as a Cloud Service] [!BADGE Solo SaaS]{type=Positive url="https://experienceleague.adobe.com/es/docs/commerce/user-guides/product-solutions" tooltip="Solo se aplica a proyectos de Adobe Commerce as a Cloud Service (infraestructura de SaaS administrada por Adobe)."} | `https://<tenant-base-url>/public/oauth2ac/metadata` |

   <!-- TBD (SME): Confirm the production public endpoint pattern for Adobe Commerce as a Cloud Service. -->

1. Confirme que la página MCP del comprador muestra **[!UICONTROL Active]**.

1. En un entorno que no sea de producción, conecte un agente de IA, pídale que muestre su carro de compras e inicie sesión cuando le envíe a la tienda. Confirme que el agente devolverá el carro de compras.

Los metadatos enumeran los extremos de token, revocación e introspección, las claves de firma (JWKS) y los métodos de autenticación de cliente admitidos (`client_secret_basic`, `client_secret_post`).

## Siguiente paso {#next-step}

[Conectar con el servidor MCP del comprador](connect.md)

---
title: Configuración de la autenticación de comprador para Adobe Commerce Optimizer
description: Registre el servidor de autorización y el cliente de OAuth 2.0 con el registro de MCP, reenvíe los resultados de inicio de sesión al servidor de autenticación de MCP y haga que las herramientas personalizadas soliciten el inicio de sesión de comprador en [!DNL Adobe Commerce Optimizer].
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 22fcfefc59f343a04e289023495023c6b877f90f
workflow-type: tm+mt
source-wordcount: '2542'
ht-degree: 0%
---

# Configurar la autenticación de comprador para [!DNL Adobe Commerce Optimizer]

La autenticación de comprador permite que los agentes de IA llamen a sus herramientas personalizadas en nombre de un comprador que ha iniciado sesión. El [!DNL Adobe Commerce Optimizer], el comprador inicia sesión en **su propio** servidor de autorización de OAuth 2.0:

- Adobe nunca ve la contraseña del comprador.
- Adobe obtiene, cifra, almacena y actualiza los tokens del comprador. Los agentes nunca reciben tokens de comprador. Solo reciben un vínculo de inicio de sesión.
- La herramienta personalizada recibe el token de acceso del comprador en el encabezado `X-Tool-Authorization` y lo valida como cualquier otra solicitud a las API.

Esta página es para comerciantes. Los generadores de agentes siguen a [Configurar un agente de IA para la autenticación de compradores](aco-agent.md).

## Componentes {#components}

| Componente | Propiedad de | Rol |
| --- | --- | --- |
| Servidor MCP de comprador | Adobe | Extremo `/mcp` al que llaman los agentes. Autentica a los agentes, llama a las herramientas personalizadas y pide al servidor de autenticación de MCP tokens de comprador. |
| Registro de MCP | Adobe | Almacena el registro de clientes y servidores de OAuth 2.0, el tiempo de ejecución de herramientas personalizadas y los registros de agentes. Llama a su API de GraphQL. |
| Servidor de autenticación MCP | Adobe | Ejecuta el flujo de código de autorización de OAuth 2.0 con PKCE en el servidor de autorización, almacena, cifra y actualiza los tokens de comprador y notifica a los agentes. |
| Servidor de autorización de OAuth 2.0 | Comerciante | Firma al comprador en y emite tokens al servidor de autenticación de MCP. |
| Su página de redirección (`redirect_uri`) | Comerciante | Recibe el código de autorización y el estado después de iniciar sesión, los reenvía al servidor de autenticación de MCP y comunica al comprador el resultado. |
| agente de IA | Generador de agentes | Llama al servidor MCP del comprador, envía al comprador a iniciar sesión, recibe la notificación y realiza reintentos. |

## Cómo funciona {#how-it-works}

1. El agente llama a una de sus herramientas personalizadas en `/mcp` con sus credenciales de agente y el identificador de sesión del comprador (`X-Session-Id`).
1. Shopper MCP Server llama al tiempo de ejecución de las herramientas personalizadas. La llamada no lleva token de comprador, por lo que el tiempo de ejecución responde a HTTP `401`.
1. El servidor MCP del comprador solicita al servidor de autenticación MCP un token para este inquilino, agente y sesión. Todavía no existe ninguna, por lo que la herramienta devuelve `auth_required` con un vínculo de inicio de sesión (`authorizationUrl`).
1. El agente muestra el vínculo al comprador, que inicia sesión y da su consentimiento en el servidor de autorización.
1. El servidor de autorización redirige al comprador a su `redirect_uri`. El servidor reenvía la cadena de consulta, sin cambios, a la llamada de retorno del servidor de autenticación de MCP.
1. El servidor de autenticación de MCP intercambia el código en su extremo de token, almacena los tokens y notifica al webhook del agente (`AUTHORIZED`).
1. El agente reintenta la misma llamada de herramienta con el mismo `X-Session-Id`. El servidor MCP de comprador vuelve a llamar al tiempo de ejecución con `X-Tool-Authorization: Bearer <shopper-access-token>`. El motor en tiempo de ejecución valida el token y devuelve el resultado.

Las llamadas posteriores con el mismo ID de sesión reutilizan el token. Cuando el servidor emite tokens de actualización, el servidor de autenticación de MCP actualiza el token de acceso automáticamente para que el comprador no tenga que volver a iniciar sesión.

>[!NOTE]
>
>Los tokens de comprador están enlazados a un inquilino, un agente y una sesión de comprador.

## Antes de empezar {#before-you-begin}

- La instancia de [!DNL Adobe Commerce Optimizer] está integrada al servidor MCP de comprador. Ver [acceso anticipado](../early-access.md).
- Tiene un servidor de autorización OAuth 2.0 para sus compradores que admite la concesión de código de autorización con PKCE (`S256`) y clientes confidenciales (autenticación de cliente HTTP Basic).
- Tiene un sitio web HTTPS público en el que puede alojar la página de redirección.
- Tiene implementado el tiempo de ejecución de las herramientas personalizadas. Ver [Crear un servidor de herramientas personalizado](../custom-tools/create-server.md).
- Tiene las credenciales de servidor a servidor de OAuth que proporciona Adobe para obtener un token de servicio de IMS. Este token se envía al Registro de MCP y a la devolución de llamada del servidor de autenticación de MCP.

### Información requerida {#required-information}

| Información | Descripción | Ejemplo |
| --- | --- | --- |
| ID de inquilino | El identificador de instancia de su instancia [!DNL Adobe Commerce Optimizer], que los agentes envían en `X-Environment-Id`. Utilice el mismo valor en cada registro. | `89136eae-ac79-40d7-984c-39baa7dd4e9f` |
| Ver ID | Su identificador de vista [!DNL Adobe Commerce Optimizer] (`X-View-Id`). | `<your-view-id>` |
| URL de tienda | URL HTTPS pública de la tienda (`websiteUrl`). | `https://www.example.com` |
| Extremo de autorización | URL HTTPS en la que los compradores inician sesión. | `https://login.example.com/oauth2/authorize` |
| Extremo de token | Dirección URL HTTPS que emite tokens, accesibles desde Internet. | `https://login.example.com/oauth2/token` |
| ID de cliente y secreto de cliente | Un cliente confidencial que crea en su servidor de autorización para Shopper MCP Server. | `smcp-client` |
| URI de redirección | La página del sitio que recibe al comprador después de iniciar sesión. Consulte [Paso 6](#redirect-page). | `https://www.example.com/oauth/smcp-callback` |
| Ámbitos (opcional) | Ámbitos de OAuth 2.0 que necesitan las herramientas personalizadas. | `openid orders:read` |
| URL de tiempo de ejecución | Extremo de MCP del tiempo de ejecución de las herramientas personalizadas en [!DNL Adobe I/O Runtime]. Consulte [Paso 2](#custom-tools). | `https://<namespace>.adobeioruntime.net/api/v1/web/<package>/<action>` |
| Credenciales del servicio IMS | Credenciales de servidor a servidor OAuth para llamar al Registro de MCP y a la devolución de llamada del servidor de autenticación MCP. | Proporcionado por Adobe |

### Extremos por entorno {#endpoints}

| Servicio | Producción | Zona protegida |
| --- | --- | --- |
| Servidor MCP de comprador (agentes) | `https://commerce-storefront.adobe.io/mcp` | `https://commerce-storefront-sandbox.adobe.io/mcp` |
| API de GraphQL del registro MCP | EU: `https://eu1.api.commerce.adobe.com/mcp-registry/api/graphql`<br>NO: `https://na1.api.commerce.adobe.com/mcp-registry/api/graphql` | `https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Llamada de retorno del servidor MCP Auth | `https://commerce-merchandising-mcp-auth-server.adobe.io/oauth2/callback` | `https://commerce-merchandising-mcp-auth-server-sandbox.adobe.io/oauth2/callback` |

>[!TIP]
>
>Comience en el entorno de zona protegida. Los registros son por entorno. Repita estos pasos en producción cuando esté listo para su lanzamiento.

## Paso 1: Obtención de un token de servicio de IMS {#ims-token}

Solicite un token con las credenciales de servidor a servidor de OAuth que proporciona Adobe en [!DNL Adobe Developer Console]:

```bash
curl -X POST 'https://ims-na1.adobelogin.com/ims/token/v3' \
  --data-urlencode 'grant_type=client_credentials' \
  --data-urlencode 'client_id=<your-client-id>' \
  --data-urlencode 'client_secret=<your-client-secret>' \
  --data-urlencode 'scope=<your-adobe-scopes>'
```

Envíe cada solicitud del Registro de MCP como un GraphQL `POST` al Registro de su entorno, con el token en el encabezado `Authorization: Bearer`. Para comprobar su acceso, ejecute:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "query { getOAuth2ServerTenant(tenantId: \"<tenant-id>\") { tenantId } }"}'
```

La respuesta devuelve `null` hasta que registre su servidor de autorización en [Paso 3](#register-server). Pase secretos como variables de GraphQL en lugar de en línea.

## Paso 2: Registrar las herramientas personalizadas {#custom-tools}

Solo las herramientas personalizadas pueden solicitar el inicio de sesión de comprador en [!DNL Adobe Commerce Optimizer]. Registre primero el extremo MCP del tiempo de ejecución de las herramientas personalizadas:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: CustomToolsInput!) { onboardCustomTools(input: $input) { success error } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "runtimeUrl": "https://<namespace>.adobeioruntime.net/api/v1/web/<package>/<action>",
        "createdBy": "<your-name>"
      }
    }
  }'
```

El Registro utiliza la dirección URL exacta que ha proporcionado y no anexa `/mcp`. Después de implementar los cambios de la herramienta, llame a `refreshCustomTools(tenantId: "<tenant-id>")`.

<!-- TBD (SME): Link the ACO custom tools setup guide when it is published. -->

## Paso 3: Preparar su servidor de autorización de OAuth 2.0 {#prepare-server}

Cree un **cliente confidencial** para Shopper MCP Server en su servidor de autorización y compruebe los siguientes requisitos:

| Requisito | Detalles |
| --- | --- |
| Extremo de autorización | Dirección URL `https://` absoluta que admite `response_type=code` con PKCE `S256`. No debe contener ya ningún parámetro que agregue el servidor de autenticación MCP (`response_type`, `client_id`, `redirect_uri`, `state`, `code_challenge`, `code_challenge_method`, `scope`) y no debe contener un fragmento (`#`). |
| URI de redirección | Su página de redirección ([Paso 6](#redirect-page)), exactamente como la registró en [Paso 5](#register-client). |
| Extremo de token | Dirección URL `https://` absoluta en un host público. Se rechazan los hosts que se resuelven en direcciones privadas, de bucle invertido, locales de vínculo u otras direcciones reservadas. Acepta autenticación de cliente HTTP Basic (`client_secret_basic`) con un cuerpo de formulario para `grant_type=authorization_code` (con `code`, `redirect_uri` y `code_verifier`) y `grant_type=refresh_token`. Respuestas en 5 segundos. |
| Respuesta de token | Contiene un(a) `access_token` y `token_type` `Bearer` que no están vacíos. `expires_in` debe tardar más de 5 minutos, ya que los tokens se actualizan 5 minutos antes de que caduquen. Sin `expires_in`, se supone que serán 30 minutos. `refresh_token` es opcional pero recomendado: sin ella, el comprador inicia sesión de nuevo cuando caduca el token de acceso. `scope` es opcional y, cuando está presente, debe ser una cadena separada por espacios. Los ámbitos concedidos se leen desde él o desde la notificación `scope` del token de acceso (JWT). Si el servidor concede menos ámbitos que los solicitados, el inicio de sesión se realiza correctamente sólo con los ámbitos concedidos. |
| Ámbitos (opcional) | Publicar metadatos del servidor de autorización (RFC 8414) en `https://<storefront-host>/.well-known/oauth-authorization-server` con `scopes_supported`. El Registro lo lee cuando registra ámbitos ([Paso 5](#register-client)). Si el servidor de autorización se ejecuta en un dominio diferente al de la tienda, enrute `/.well-known/oauth-authorization-server` desde la red de distribución de contenido (CDN) de la tienda al servidor de autorización. |

## Paso 4: Registro del servidor de autorización de OAuth 2.0 {#register-server}

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: OAuth2ServerTenantInput!) { registerOAuth2ServerTenant(input: $input) { tenantId authorizationEndpoint tokenEndpoint createdAt lastModifiedAt } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "authorizationEndpoint": "https://login.example.com/oauth2/authorize",
        "tokenEndpoint": "https://login.example.com/oauth2/token",
        "type": "ACO",
        "storefronts": [
          {
            "viewId": "<view-id>",
            "locale": "en_US",
            "websiteUrl": "https://www.example.com",
            "privacyPolicyUrl": "https://www.example.com/privacy",
            "termsOfServiceUrl": "https://www.example.com/terms"
          }
        ]
      }
    }
  }'
```

| Campo | Requerido | Notas |
| --- | --- | --- |
| `tenantId` | Sí | Su id. de inquilino (`X-Environment-Id`). |
| `authorizationEndpoint` | Sí | Dirección URL absoluta `https://`. Consulte [Paso 3](#prepare-server). |
| `tokenEndpoint` | Sí | Dirección URL `https://` absoluta en un host público. Consulte [Paso 3](#prepare-server). |
| `type` | Con `storefronts` | `ACO` |
| `storefronts` | Si usa ámbitos | Una entrada por vista de [!DNL Adobe Commerce Optimizer]. Cada entrada necesita `viewId`. Todas las direcciones URL son `https://` direcciones URL absolutas. La primera tienda con un `websiteUrl` se usa para leer los metadatos de los ámbitos. |
| `customerAccountType` | No | `GLOBAL` o `WEBSITE`: cómo se comparten las cuentas de cliente. |

>[!CAUTION]
>
>Si se vuelve a registrar para el mismo inquilino, se reemplazarán todos los campos excepto `createdAt`. Los campos que no desee incluir se borran, por lo que debe enviar siempre el registro completo.

## Paso 5: Registro de su cliente de OAuth 2.0 {#register-client}

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($input: OAuth2ClientTenantInput!) { registerOAuth2ClientTenant(input: $input) { tenantId redirectUri clientId scopes secretRotatedAt previousSecretExpiresAt createdAt lastModifiedAt } }",
    "variables": {
      "input": {
        "tenantId": "<tenant-id>",
        "redirectUri": "<redirect-uri>",
        "clientId": "<client-id>",
        "clientSecret": "<client-secret>"
      }
    }
  }'
```

- `redirectUri` es **su página de redireccionamiento** ([Paso 6](#redirect-page)), no una URL de Adobe. Debe coincidir con el URI de redireccionamiento configurado para el cliente en el servidor de autorización.
- El secreto de cliente se cifra antes de almacenarse y nunca se devuelve ni se registra.
- `scopes` es opcional. Cada ámbito tiene entre 1 y 256 caracteres ASCII imprimibles, excepto el espacio, `"` y `\`. Puede registrar un máximo de 50 ámbitos distintos. Los duplicados se eliminan y los ámbitos distinguen entre mayúsculas y minúsculas. Registre primero el servidor ([Paso 4](#register-server)) con una tienda `websiteUrl`: cada ámbito debe estar enumerado en `scopes_supported` de `https://<websiteUrl-host>/.well-known/oauth-authorization-server`, que se lee con un tiempo de espera de 5 segundos y sin las siguientes redirecciones.
- Los ámbitos se corrigen por ID de cliente. Para cambiarlos, cree un nuevo cliente en el servidor de autorización y registre su ID de cliente y secreto.

### Errores de registro {#registry-errors}

| Código | Significado | Qué hacer |
| --- | --- | --- |
| `BAD_REQUEST` | Falta un campo o no es válido; por ejemplo, no es una dirección URL `https`, un ámbito no válido o un ámbito no admitido. El mensaje nombra el campo, nunca el secreto. | Corrija el campo y envíe la solicitud de nuevo. No se ha almacenado nada. |
| `INTERNAL_ERROR` | `Secret encryption is temporarily unavailable, try again later` u otro error del servidor. | Vuelva a intentarlo más tarde. Es seguro volver a intentarlo. |

## Paso 6: Alojar la página de redirección {#redirect-page}

Tras iniciar sesión, el servidor de autorización redirige el explorador del comprador a su `redirect_uri` con `code` y `state`, o con `error` y `state`. En **su servidor**, la página debe:

1. Reenvíe la cadena de consulta **sin modificar** a la devolución de llamada del servidor de autenticación de MCP, `GET https://<mcp-auth-server-host>/oauth2/callback?<original-query-string>`, con `Authorization: Bearer <ims-service-token>`.
1. Redirija el explorador (`302`) a una página de resultados cuya dirección URL tenga **no** `code` o `state` y muestre un mensaje basado en el resultado. Ver [mensajes para el comprador](#shopper-messages). Si el comprador actualiza la página de resultados, la llamada de retorno no se vuelve a enviar.

Ejemplo de controlador de redirección (Node.js y Express):

```javascript
// Your redirect_uri, for example https://www.example.com/oauth/smcp-callback
app.get("/oauth/smcp-callback", async (req, res) => {
  const queryStart = req.originalUrl.indexOf("?");
  const query = queryStart >= 0 ? req.originalUrl.slice(queryStart) : "";
  const response = await fetch(`https://<mcp-auth-server-host>/oauth2/callback${query}`, {
    headers: { Authorization: `Bearer ${await getImsServiceToken()}` },
  });
  const result = await response.json();
  const outcome =
    result.status === "AUTHORIZED" ? "signed-in"
    : result.status === "DENIED" ? "declined"
    : result.error === "invalid_state" ? "expired"
    : "failed";
  // The result page URL carries no code or state, so a refresh does not repeat the callback.
  res.redirect(302, `/oauth/smcp-result?outcome=${outcome}`);
});
```

### Respuestas de devolución de llamada {#callback-responses}

| Situación | HTTP | Respuesta | Lo que significa |
| --- | --- | --- | --- |
| Sesión iniciada | `200` | `{"status":"AUTHORIZED"}` | Los tokens se almacenan y se notifica al agente. |
| El comprador o su servidor de autorización denegaron la solicitud | `200` | `{"status":"DENIED","error":"access_denied"}` (ejemplo) | No se almacena nada y se notifica al agente. `error` es el código de error de OAuth 2.0 que devolvió su servidor. Se omite cuando el código no es un error estándar de OAuth 2.0. |
| El servidor concede menos ámbitos que los solicitados | `200` | `{"status":"AUTHORIZED"}` | Los tokens se almacenan únicamente con los ámbitos concedidos y se notifica al agente. La herramienta personalizada administra las llamadas que necesitan un ámbito que falta ([Paso 7](#custom-tool-responses)). Compruebe los ámbitos que el servidor concede a este cliente. |
| Faltan `code`, se repitieron o se agregaron `error` | `400` | `invalid_request` | Reenviar la cadena de consulta original sin cambiar. |
| Estado desconocido, caducado o utilizado | `400` | `invalid_state` | Los vínculos de inicio de sesión son válidos durante 10 minutos y se pueden usar una vez. Iniciar una nueva sesión. |
| El extremo del token rechazó el código | `400` | `invalid_grant` | Iniciar una nueva sesión. |
| Cliente mal configurado | `502` | `server_error` | Corrija el registro o el servidor de autorización y, a continuación, inicie una nueva sesión. Ver [Solución de problemas](#troubleshooting). |
| Dependencia no disponible | `503` | `temporarily_unavailable` | Iniciar una nueva sesión. Si el reintento devuelve `invalid_state`, ya se ha hecho uso del intento. |

Las respuestas de error (`4xx` y `5xx`) son JSON, `{"error": "<code>", "error_description": "..."}`. La tabla muestra el código `error`.

### Mensajes para el comprador {#shopper-messages}

Muestre al comprador un mensaje para cada resultado:

| Resultado | Respuesta de llamada de retorno | Mensaje sugerido |
| --- | --- | --- |
| Sesión iniciada | `"status": "AUTHORIZED"` | Ha iniciado sesión. Puedes volver a la conversación. |
| Rechazado | `"status": "DENIED"` | Se rechazó el acceso. Puede intentarlo de nuevo desde la conversación. |
| Vínculo caducado o ya utilizado | `"error": "invalid_state"` | Este vínculo ha caducado o ya se ha utilizado. Solicita uno nuevo en la conversación. |
| Cualquier otro error o ninguna respuesta | Cualquier otro error o tiempo de espera | No se pudo completar el inicio de sesión. Inténtelo de nuevo desde la conversación. |

## Paso 7: Hacer que las herramientas personalizadas soliciten el inicio de sesión del comprador {#custom-tool-responses}

Responda a cada solicitud del servidor MCP del comprador de la siguiente manera:

| Solicitud | Responder con |
| --- | --- |
| `initialize`, `tools/list` | Una respuesta normal. Nunca responda a `401` aquí para un comprador que falta: un `401` en `initialize` significa que se rechazaron las credenciales de servicio del servidor MCP del comprador. |
| `tools/call` para una herramienta que necesita un comprador, sin `X-Tool-Authorization` o con un token que no es válido o que ha caducado | Estado HTTP `401`. A continuación, el servidor MCP de comprador inicia el inicio de sesión del comprador. |
| `tools/call` con `X-Tool-Authorization: Bearer <shopper-access-token>` | Valide el token con el servidor de autorización (firma o introspección, caducidad, audiencia y ámbitos), identifique al comprador a partir de él y devuelva el resultado. |
| `tools/call` con un token válido que carece del ámbito que necesita la herramienta | Resultado normal de la herramienta que explica el permiso que falta. No responda `401`, ya que al iniciar sesión de nuevo se concederán los mismos ámbitos. |
| `tools/call` para una herramienta que no necesita un comprador | Un resultado normal. |

>[!IMPORTANT]
>
>Identifique al comprador solo a partir del token validado, nunca a partir de los argumentos de la herramienta. Si el tiempo de ejecución sigue respondiendo a `401` en el reintento con un token, el agente recibirá `auth_unavailable`, no un nuevo vínculo de inicio de sesión.

## Paso 8: Verificar la configuración {#verify}

1. Consulte el registro del servidor y compruebe los puntos finales y las tiendas:

   ```bash
   curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
     -H 'Content-Type: application/json' \
     -H 'Authorization: Bearer <ims-service-token>' \
     -d '{
       "query": "query($tenantId: String!) { getOAuth2ServerTenant(tenantId: $tenantId) { tenantId authorizationEndpoint tokenEndpoint type storefronts { viewId websiteUrl } } }",
       "variables": { "tenantId": "<tenant-id>" }
     }'
   ```

1. Si usa ámbitos, compruebe que `https://<storefront-host>/.well-known/oauth-authorization-server` los enumera.

1. Con el generador del agente, ejecute la prueba de extremo a extremo en la zona protegida:

   1. Llame a una herramienta personalizada que necesite un comprador, con un(a) nuevo(a) `X-Session-Id`. Se espera `auth_required`.
   1. Abra `authorizationUrl` en un explorador e inicie sesión con un comprador de prueba.
   1. Confirme que la página de redireccionamiento muestra el mensaje de confirmación y que la devolución de llamada devolvió `AUTHORIZED`.
   1. Confirme que el webhook del agente recibe `{"status": "AUTHORIZED"}` con el mismo `state`.
   1. Vuelva a intentar la llamada de herramienta con el mismo `X-Session-Id`. Se esperan los datos del comprador.
   1. Vuelva a llamar a la herramienta más tarde con el mismo `X-Session-Id`. No se necesita un nuevo inicio de sesión.

   El motor en tiempo de ejecución solo recibe `X-Tool-Authorization` en el reintento y el agente nunca ve un token de comprador.

## Mantener su registro {#maintain}

| Tarea | Cómo |
| --- | --- |
| Rotar el secreto de cliente (recomendado una vez al año) | &#x200B;1. Agregue un nuevo secreto al cliente en el servidor de autorización y conserve el antiguo.<br>2. Llame a `rotateOAuth2ClientSecret`, como se muestra después de esta tabla. El secreto anterior se sigue usando como alternativa durante 7 días.<br>3. Elimine el secreto antiguo del servidor de autorización en esos 7 días. |
| Cambiar ámbitos | Cree un nuevo cliente en el servidor de autorización y registre su ID de cliente y secreto ([Paso 5](#register-client)). Los tokens emitidos al cliente antiguo siguen funcionando hasta que caducan. |
| Actualizar extremos o tiendas | Regístrese de nuevo con la entrada completa ([Paso 4](#register-server)). |
| Quitar autenticación de comprador | Llame a las mutaciones de eliminación, como se muestra después de esta tabla. |

Rotar el secreto del cliente:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{
    "query": "mutation($secret: String!) { rotateOAuth2ClientSecret(input: { tenantId: \"<tenant-id>\", clientSecret: $secret }) { tenantId clientId secretRotatedAt previousSecretExpiresAt } }",
    "variables": { "secret": "<new-client-secret>" }
  }'
```

Elimine la autenticación del comprador y el registro de herramientas personalizadas:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { deleteOAuth2ClientTenant(tenantId: \"<tenant-id>\") deleteOAuth2ServerTenant(tenantId: \"<tenant-id>\") deleteCustomTools(tenantId: \"<tenant-id>\") { success error } }"}'
```

## Límites y tiempos de espera {#limits}

| Elemento | Valor |
| --- | --- |
| Vínculo de inicio de sesión (`state`) | Válido durante 10 minutos. Se puede utilizar una vez. |
| Actualización de token de acceso | 5 minutos antes de la caducidad. Se supone que 30 minutos sin `expires_in`. |
| Actualizar retención de token | 365 días después de la última vez que se almacenó. |
| Extremo de token | 5 segundos por solicitud. Debe estar en un host público. |
| Secreto de cliente después de la rotación | El secreto anterior se guarda como reserva durante 7 días. |
| Ámbitos | Como máximo 50 ámbitos distintos, cada uno de 1-256 caracteres. |
| Detección de herramientas personalizadas | 15 segundos, 4 MB por respuesta, 8 MB en total y 1000 herramientas. |

## Resolución de problemas {#troubleshooting}

| Problema | Solución |
| --- | --- |
| Error al registrar ámbitos con `BAD_REQUEST`. | Registre primero el servidor, con una tienda que tenga `websiteUrl`. `https://<websiteUrl-host>/.well-known/oauth-authorization-server` debe responder en 5 segundos, sin redirecciones, y enumerar todos los ámbitos de `scopes_supported`. Se rechaza el registro del mismo ID de cliente con ámbitos diferentes. Utilice un cliente nuevo. |
| La devolución de llamada devuelve `502` `server_error`. | El registro de cliente o el servidor de autorización están mal configurados. Compruebe que el ID de cliente y el secreto coincidan con el servidor de autorización y que el extremo del token sea público y responda con `access_token`, `token_type` `Bearer` y un `expires_in` durante más de 5 minutos. |
| El agente obtiene `auth_unavailable` en lugar de un vínculo de inicio de sesión. | Compruebe que el servidor de autorización ([Paso 4](#register-server)) y el cliente ([Paso 5](#register-client)) estén registrados para este inquilino, y que el extremo de autorización no tenga fragmento (`#`) y no contenga ya parámetros OAuth 2.0 como `client_id` o `scope`. Compruebe también que el motor en tiempo de ejecución acepta el token de comprador en el reintento. |
| La llamada de retorno devuelve `invalid_state`. | El vínculo ha caducado (10 minutos), ya se ha utilizado o la solicitud se ha reenviado dos veces. Deje que el agente vuelva a llamar a la herramienta para obtener un nuevo vínculo. |

### FAQ {#faq}

**¿Alguna vez ven los agentes la contraseña o los tokens del comprador?**

No. El comprador inicia sesión en el servidor de autorización. Adobe almacena los tokens cifrados y los envía únicamente a las herramientas personalizadas.

**¿Qué herramientas solicitan el inicio de sesión de comprador?**

Solo las herramientas personalizadas que responden a HTTP `401` en `tools/call`. Consulte [Paso 7](#custom-tool-responses).

**¿Necesito tokens de actualización?**

No, pero sin ellos, el comprador inicia sesión de nuevo cada vez que caduca el token de acceso.

**¿Puede mi extremo de token estar en una red privada?**

No. Debe resolverse solo en direcciones públicas, usar `https://` y ser accesible desde Internet.

## Siguiente paso {#next-step}

Comparta su ID de inquilino, ID de vista y el extremo del servidor MCP de Shopper con los creadores de agentes, que siguen a [Configurar un agente de IA para la autenticación de compradores](aco-agent.md).

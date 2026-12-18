---
title: Configuración de un agente de IA para la autenticación de comprador en Adobe Commerce Optimizer
description: Incorpore su agente de IA con el registro de MCP, envíe las credenciales de agente y una sesión de comprador al servidor MCP de comprador, gestione las solicitudes de inicio de sesión, reciba notificaciones de ganchos web y reintente las llamadas de herramientas para [!DNL Adobe Commerce Optimizer] comerciantes.
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '1091'
ht-degree: 0%
---

# Configuración de un agente de IA para la autenticación de compradores

Utilice esta guía para agregar el inicio de sesión de comprador a un agente de IA que llame al servidor MCP de comprador para un comerciante de [!DNL Adobe Commerce Optimizer]. Aprenderá a incorporar el agente e incluir sus credenciales y un ID de sesión del comprador en las solicitudes. La guía también explica cómo gestionar las solicitudes de inicio de sesión, recibir notificaciones y reintentar las llamadas

Para saber cómo funciona el flujo y lo que configura el comerciante, consulte [Cómo funciona](aco-merchant.md#how-it-works).

## Antes de empezar {#before-you-begin}

- Tiene las credenciales de servidor a servidor de OAuth que proporciona Adobe para obtener un token de servicio de IMS para la API del Registro de MCP. Consulte [Obtener un token de servicio de IMS](aco-merchant.md#ims-token).
- Tiene un extremo HTTPS público que puede recibir notificaciones de ganchos web.
- Tiene un lugar para almacenar un secreto (la clave de API del agente), como un administrador de secretos.
- El comerciante le proporcionó el identificador de inquilino (`X-Environment-Id`) y el identificador de vista (`X-View-Id`).

Para las direcciones URL de registro de MCP y servidor MCP de Shopper, consulte [Obtener el extremo](../connect.md#get-endpoint) y [Extremos por región y entorno](../connect.md#endpoints).

## Paso 1: Registro del agente {#register-agent}

Llame a `onboardAgent` en el registro de MCP con la dirección URL de su webhook:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { onboardAgent(input: { webhookUrl: \"https://agent.example.com/smcp/webhook\" }) { agentId apiKey } }"}'
```

- `webhookUrl` es una dirección URL `https://` absoluta en un host público, con un máximo de 2048 caracteres. Consulte [Paso 4](#webhook).
- La respuesta contiene `agentId` y `apiKey` (64 caracteres hexadecimales en minúsculas). Envíe siempre la clave exactamente como se devuelve.
- Un registro de agente no está vinculado a un comerciante. Use las mismas credenciales para cada inquilino de [!DNL Adobe Commerce Optimizer].

>[!WARNING]
>
>La clave API solo se muestra una vez. Guárdalo en un administrador de secretos. Nunca lo ponga en el control de código fuente, las direcciones URL o los registros.

## Paso 2: Enviar credenciales de agente y una sesión de comprador {#headers}

Envíe estos encabezados en cada llamada al servidor MCP de comprador:

| Header | Requerido | Valor |
| --- | --- | --- |
| `X-Agent-ID` | Siempre | Su `agentId`. |
| `X-Agent-Key` | Siempre | Su `apiKey`, exactamente como fue devuelto al registrarse. |
| `X-Environment-Id` | Siempre | ID de inquilino del comerciante. |
| `X-View-Id` | Siempre | ID de vista [!DNL Adobe Commerce Optimizer] del comerciante. Requerido para enrutar la llamada como [!DNL Adobe Commerce Optimizer]. |
| `X-Session-Id` | Cuando una herramienta necesita un comprador | Su ID para la conversación del comprador: al menos 32 caracteres de `A-Z`, `a-z`, `0-9`, `.`, `_` y `-`. Envíalo en cada llamada de esa conversación. |
| `X-Mcp-Registry` | Siempre | `true`. A continuación, el servidor MCP del comprador lee el registro del comerciante desde el registro MCP. Sin este encabezado, las herramientas personalizadas del comerciante no se cargan y el inicio de sesión del comprador no está disponible. |

```bash
curl -X POST 'https://commerce-storefront-sandbox.adobe.io/mcp' \
  -H 'Content-Type: application/json' \
  -H 'Accept: application/json, text/event-stream' \
  -H 'X-Agent-ID: <agent-id>' \
  -H 'X-Agent-Key: <agent-api-key>' \
  -H 'X-Environment-Id: <merchant-tenant-id>' \
  -H 'X-View-Id: <merchant-view-id>' \
  -H 'X-Session-Id: <shopper-session-id>' \
  -H 'X-Mcp-Registry: true' \
  -d '{
    "jsonrpc": "2.0",
    "method": "tools/call",
    "params": { "name": "<custom-tool-name>", "arguments": {} },
    "id": 1
  }'
```

- Genere los identificadores de sesión con un generador aleatorio seguro, por ejemplo `python3 -c "import secrets; print(secrets.token_urlsafe(32))"` (43 caracteres).
- Trate el ID de sesión como una cookie de sesión: inimaginable, nunca en direcciones URL o registros y nunca compartida entre compradores.
- Un ID de sesión pertenece a su agente. Si otro agente envía el mismo ID de sesión, obtiene una sesión independiente y su propio inicio de sesión.
- Reutilice el mismo ID de sesión para reutilizar el inicio de sesión del comprador. Cuando el token de acceso se encuentra en los 5 minutos siguientes a la caducidad, la siguiente llamada lo actualiza o solicita al comprador que vuelva a iniciar sesión si no hay ningún token de actualización utilizable. Utilice un nuevo ID de sesión para volver a empezar, por ejemplo, cuando el comprador cierre la sesión o cuando otro comprador utilice el agente.
- Las credenciales del agente que faltan o son incorrectas devuelven el código HTTP `401` con `{"error": "unauthorized", "message": "Invalid agent credentials."}`.

## Paso 3: Administrar solicitudes de inicio de sesión {#sign-in-requests}

Cuando una herramienta no se puede ejecutar sin un comprador que ha iniciado sesión, el resultado de la herramienta tiene `isError: true` y su contenido de texto es un objeto JSON:

```json
{
  "error": "auth_required",
  "authorizationUrl": "https://login.example.com/oauth2/authorize?response_type=code&client_id=...&redirect_uri=...&state=Qm9...&code_challenge=E9M...&code_challenge_method=S256",
  "state": "Qm9...",
  "expiresAt": "2026-01-15T10:10:00.000Z",
  "hint": "The shopper must log in. Send the shopper to authorizationUrl, then retry this tool call with the same X-Session-Id after your webhook is notified for this state."
}
```

| `error` | Cuándo | Qué hacer |
| --- | --- | --- |
| `auth_required` | El comprador aún no ha iniciado sesión o debe volver a iniciarla. | Mostrar `authorizationUrl` al comprador. Caduca a las `expiresAt`, después de 10 minutos. Recuerda `state` para esta conversación y espera el webhook ([Paso 4](#webhook)). |
| `session_id_required` | `X-Session-Id` falta o tiene un formato incorrecto. | Envíe un `X-Session-Id` válido e inténtelo de nuevo. |
| `auth_unavailable` | El inicio de sesión no está disponible temporalmente o el tiempo de ejecución del comerciante rechazó el token del comprador. | Vuelva a intentarlo más tarde. Si el error persiste, póngase en contacto con el comerciante. |

>[!NOTE]
>
>Nunca pase tokens de comprador usted mismo. Las herramientas no aceptan un argumento `auth_token` y el encabezado `Authorization` que envía nunca se reenvía a [!DNL Adobe Commerce] ni a las herramientas personalizadas.

## Paso 4: Recibir notificaciones de ganchos web {#webhook}

Cuando termina el inicio de sesión, el servidor de autenticación de MCP envía:

```http
POST https://agent.example.com/smcp/webhook
Content-Type: application/json

{"tenantId": "<merchant-tenant-id>", "state": "Qm9...", "status": "AUTHORIZED"}
```

| `status` | Cuándo | `error` |
| --- | --- | --- |
| `AUTHORIZED` | El comprador ha iniciado sesión y se almacenan los tokens. | Ausente |
| `DENIED` | El comprador o el servidor de autorización del comerciante denegaron la solicitud. | Código de error de OAuth 2.0, por ejemplo `access_denied` o `invalid_scope`. Ausente cuando el servidor de autorización devolvió un código no estándar. |
| `FAILED` | No se pudo completar el inicio de sesión. | `invalid_grant`, `temporarily_unavailable` o `server_error` |

- Responda con `2xx` en un plazo de 5 segundos. Se vuelven a intentar `5xx` respuestas, tiempos de espera y errores de conexión, con 3 intentos en total y un retroceso exponencial de 0,5 segundos. Las respuestas `3xx` y `4xx` no se vuelven a intentar y no se siguen las redirecciones.
- El envío es el mejor esfuerzo. Si no llega ninguna notificación, deje que el comprador le indique que ha finalizado y vuelva a intentarlo de todos modos.
- Use `tenantId` y `state` para encontrar la conversación.

>[!IMPORTANT]
>
>Las notificaciones no están firmadas y nunca contienen tokens ni el ID de sesión. Trátelos como una señal para reintentar, no como una prueba de inicio de sesión.

## Paso 5: Reintentar la llamada de herramienta {#retry}

| Notificación | Siguiente paso |
| --- | --- |
| `AUTHORIZED` | Vuelva a intentar la misma llamada de herramienta con los mismos `X-Session-Id` y encabezados. Shopper MCP Server ahora pasa el token del comprador a la herramienta personalizada. |
| `DENIED` | Marque `error`. Para `access_denied` o ningún error, informe al comprador de que se ha cancelado el inicio de sesión. Volver a llamar a la herramienta inicia un nuevo inicio de sesión. Para `temporarily_unavailable`, inténtelo más tarde. Para cualquier otro código, por ejemplo `invalid_scope`, `unauthorized_client` o `server_error`, el comerciante debe corregir primero su configuración. No lo intente de nuevo en un bucle. |
| `FAILED` | Para `invalid_grant` o `temporarily_unavailable`, vuelva a llamar a la herramienta para iniciar un nuevo inicio de sesión. Para `server_error`, el comerciante debe corregir su configuración primero. |

## Administrar credenciales de agente {#manage}

Gire la clave de API:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { rotateAgentApiKey(agentId: \"<agent-id>\") { agentId apiKey } }"}'
```

La nueva clave se muestra solo una vez. La clave anterior sigue funcionando hasta que las validaciones en caché caducan durante un máximo de 2 minutos (120 segundos).

Elimine el agente:

```bash
curl -X POST 'https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql' \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer <ims-service-token>' \
  -d '{"query": "mutation { deleteAgent(agentId: \"<agent-id>\") }"}'
```

## Resolución de problemas {#troubleshooting}

| Problema | Solución |
| --- | --- |
| El agente obtiene HTTP `401` `Invalid agent credentials.` | Compruebe `X-Agent-ID` y `X-Agent-Key`, y compruebe que la clave no se haya girado y que el agente no se haya eliminado. |
| `onboardAgent` o `rotateAgentApiKey` produce un error con `Agent key generation is temporarily unavailable`. | No se ha creado ni cambiado ningún agente ni clave. Vuelva a intentar la llamada más tarde. |
| Faltan las herramientas personalizadas del comerciante en `tools/list`. | Enviar `X-Mcp-Registry: true`. Las herramientas personalizadas solo se cargan desde el Registro de MCP. |
| El agente obtiene `auth_unavailable` en lugar de un vínculo de inicio de sesión. | Compruebe que envía `X-Mcp-Registry: true`. Si lo hace, el registro o tiempo de ejecución del comerciante está mal configurado. Consulte la [solución de problemas del comerciante](aco-merchant.md#troubleshooting). |
| El webhook nunca llega. | Compruebe que la dirección URL del gancho web sea una dirección URL pública `https://`, responda `2xx` en un plazo de 5 segundos y no se redirija. El envío es el mejor esfuerzo, así que vuelve a intentar la llamada de herramienta de todos modos. |

## Límites {#limits}

| Elemento | Valor |
| --- | --- |
| Vínculo de inicio de sesión (`state`) | Válido durante 10 minutos. Se puede utilizar una vez. |
| `X-Session-Id` | Al menos 32 caracteres de `A-Z`, `a-z`, `0-9`, `.`, `_` y `-`. |
| Webhook | 3 intentos, 5 segundos cada uno, retroceso exponencial desde 0,5 segundos. |
| URL de webhook | `https://`, host público, con un máximo de 2048 caracteres. |

## Siguiente paso {#next-step}

[Conéctese al servidor MCP del comprador](../connect.md) y compruebe que las herramientas personalizadas del comerciante aparecen en `tools/list`.

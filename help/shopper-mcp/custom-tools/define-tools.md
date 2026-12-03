---
title: Definir herramientas personalizadas
description: Defina herramientas personalizadas para su servidor de herramientas personalizadas del servidor MCP de Shopper, incluido el esquema de herramientas, el indicador autenticado, las herramientas de ejemplo y las directrices.
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '464'
ht-degree: 0%
---

# Definir herramientas personalizadas

Defina cada herramienta personalizada en `actions/mcp-tool/tools.js` con un esquema y un controlador, y después agréguela a la matriz `TOOLS`. Antes de comenzar, [cree un servidor de herramientas personalizado](create-server.md).

## Campos de definición de herramienta {#fields}

| Campo | Tipo | Requerido | Descripción |
| --- | --- | --- | --- |
| `name` | cadena | Sí | Nombre utilizado por `tools/call`. |
| `title`, `description` | cadena | No | Se muestra al modelo de IA y al cliente. Una descripción clara ayuda al modelo a elegir la herramienta. |
| `inputSchema` | Forma Zod raw | No | Argumentos de herramienta. SDK los valida y publica el esquema como esquema JSON. |
| `annotations` | objeto | No | Sugerencias de MCP estándar, como `readOnlyHint`. |
| `authenticated` | booleano | No (el valor predeterminado es `false`) | Cuando `true`, el controlador recibe `{ token, clientId, scopes }` del llamador como `auth`. Ver [El indicador autenticado](#authenticated). |
| `handler` | función | Sí | `({ args, auth, logger }) => CallToolResult` |

## Ejemplo: llamar a un backend personalizado {#example}

La siguiente herramienta busca un atributo comercial personalizado para un SKU de producto. Reemplace la llamada back-end con su propia lógica.

```js
const { z } = require('zod')

const getCustomAttribute = defineTool({
  name: 'getCustomAttribute',
  title: 'Get custom product attribute',
  description: 'Returns our custom loyalty-tier eligibility for a product SKU.',
  inputSchema: {
    sku: z.string().describe('Product SKU')
  },
  annotations: { readOnlyHint: true, openWorldHint: true },
  authenticated: true,
  handler: async ({ args, auth, logger }) => {
    // auth.token is the caller's IMS access token. Never log or return it.
    const res = await fetch(`https://api.example.com/skus/${encodeURIComponent(args.sku)}`, {
      headers: { Authorization: `Bearer ${auth.token}` }
    })
    if (!res.ok) {
      logger.warn(`lookup failed: ${res.status}`)
      return textResult('Lookup failed.', true)
    }
    return textResult(JSON.stringify(await res.json()))
  }
})

// Register the tool.
const TOOLS = [currentDate, whoAmI, getCustomAttribute]
```

Después de agregar la herramienta a `TOOLS`, `tools/list` la publica en este formato:

```json
{
  "name": "getCustomAttribute",
  "description": "...",
  "inputSchema": {
    "type": "object",
    "properties": { "sku": { "type": "string", "description": "Product SKU" } },
    "required": ["sku"]
  },
  "_meta": { "authenticated": true }
}
```

## El indicador autenticado {#authenticated}

El campo `authenticated` controla si el controlador recibe el contexto de autenticación del llamador:

- Cuando `authenticated` tiene `true`, el servidor de herramientas personalizadas pasa `{ token, clientId, scopes }` del llamador al controlador como `auth`.
- Cuando `authenticated` es `false` o se omite, el controlador no recibe contexto de autenticación.
- El servidor rechaza cualquier valor no booleano cuando carga la definición.

El servidor de herramientas personalizadas siempre publica la marca en `tools/list` como `_meta.authenticated`, con un valor de `true` o `false`. Esto indica al servidor MCP del comprador qué herramientas necesitan que se reenvíe el encabezado de autorización del llamador. El SDK de MCP reserva `_meta` para datos personalizados, por lo que los clientes de SDK como `client.listTools()` conservan el campo.

>[!IMPORTANT]
>
>Si se establece el indicador `authenticated` de una herramienta en `false`, su controlador no recibe el contexto de autenticación del llamador. No hace que la herramienta sea pública: cada solicitud POST de MCP sigue requiriendo autenticación IMS.

## Herramientas de ejemplo {#example-tools}

El archivo `tools.js` generado incluye dos ejemplos que puede usar como modelos y destinos de prueba de humo:

| Herramienta | `authenticated` | Descripción |
| --- | --- | --- |
| `currentDate` | `false` | Devuelve la fecha y la hora actuales del reloj Runtime, con formato opcional para una zona horaria IANA como `Europe/Bucharest`. La zona horaria predeterminada es UTC. |
| `whoAmI` | `true` | Devuelve el ID de cliente IMS, el ID de usuario, el tipo de token y la caducidad del llamador. Nunca devuelve el token en sí. Se incluye cuando los ejemplos están habilitados. |

## Directrices {#guidelines}

- Establezca `authenticated: true` solo para las herramientas que necesitan la identidad del llamador, como las herramientas que reenvían `auth.token` a otra API.
- Nunca registrar ni devolver `auth.token`.
- Para usar un secreto de tiempo de ejecución en un controlador, agréguelo como una entrada de acción en `app.config.yaml` y léalo desde los parámetros de acción.

## Proteger otra acción {#protect-action}

Para aplicar la misma protección de IMS a otra acción del proyecto, envuelva su controlador con la cadena de middleware:

```js
const { withMiddleware } = require('../middleware')
const { cors } = require('../middleware/cors')
const { imsAuth } = require('../middleware/ims-auth')

async function handler (params, ctx) { /* ... */ }

exports.main = withMiddleware(handler, [cors(), imsAuth()])
```

## Prueba y reimplementación {#redeploy}

1. Agregue una prueba unitaria para la herramienta en `test/`, utilizando las pruebas generadas como modelo.
1. Ejecutar `npm test` y `npm run lint`.
1. Ejecutar `aio app deploy`.
1. Si su servidor ya está registrado, [actualice el registro](register.md#manage) para que el servidor MCP del comprador recoja las definiciones de herramientas modificadas.

## Siguiente paso {#next-step}

[Registrar herramientas personalizadas](register.md)

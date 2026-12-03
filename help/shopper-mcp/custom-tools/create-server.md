---
title: Crear un servidor de herramientas personalizado
description: Genere, configure, pruebe e implemente un servidor MCP autenticado por IMS para las herramientas personalizadas del servidor MCP del comprador con la plantilla [!DNL Adobe App Builder].
role: Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 62592cc7a81ed0c52f9b675f069a1401e60645d6
workflow-type: tm+mt
source-wordcount: '822'
ht-degree: 0%
---

# Creación de un servidor de herramientas personalizado

Las herramientas personalizadas agregan funcionalidad específica de la empresa al servidor MCP de Shopper cuando sus necesidades van más allá de las [herramientas predeterminadas](../tools-reference.md). Los genera en su propio servidor MCP en [!DNL Adobe App Builder], los implementa en [!DNL Adobe I/O Runtime] y [lo registra](register.md), de modo que Shopper MCP Server enumera sus herramientas junto con las suyas.

Esta página le guía a través de la generación del servidor a partir de la plantilla [!DNL Adobe App Builder], la configuración de la autenticación y su implementación con las herramientas de ejemplo. Para agregar sus propias herramientas, vea [Definir herramientas personalizadas](define-tools.md).

La compatibilidad con herramientas personalizadas está en [acceso anticipado](../early-access.md) para [!DNL Adobe Commerce] en la infraestructura en la nube y en línea, y [!DNL Adobe Commerce as a Cloud Service]. Se ha planificado la compatibilidad con [!DNL Adobe Commerce Optimizer].

<!-- TBD (SME): Confirm current Adobe Commerce Optimizer support for custom tools with Codrina. The previous draft said "planned for the first half of 2027," which might come from an outdated wiki page. -->

## Lo que proporciona la plantilla {#template}

La plantilla está disponible en el catálogo de plantillas [!DNL Adobe App Builder] como `@adobe/generator-app-commerce-merchandising-mcp-custom-tools`. Proporciona lo siguiente:

- Una aplicación [!DNL Adobe App Builder] con una acción en tiempo de ejecución, `mcp-tool`, que utiliza HTTP transmisible sin estado para MCP. Devuelve respuestas JSON y no utiliza sesiones.
- Validación de token de [!DNL Adobe Identity Management Services] (IMS) en cada solicitud.
- Un asistente de `defineTool()` para declarar herramientas con un esquema de entrada Zod y un controlador, además de dos herramientas de ejemplo.
- Pruebas unitarias, configuración de pelusa y una prueba de humo de extremo a extremo para el extremo implementado.

## Requisitos previos {#prerequisites}

- Su organización está conectada al servidor MCP de Shopper y tiene acceso anticipado a las herramientas personalizadas. Las herramientas personalizadas amplían una conexión existente. No proporcionan acceso al servidor MCP del comprador. Ver [acceso anticipado](../early-access.md#request).
- Los datos del catálogo están disponibles a través de [!DNL Catalog Service] o del [módulo de habilitación del catálogo MCP del comprador](../install-enablement-module.md).
- [!DNL Node.js] 22 o posterior está instalado.
- Tiene [!DNL Adobe I/O CLI] (`aio`), un proyecto de [!DNL Adobe Developer Console] con acceso de [!DNL Adobe App Builder] y un área de trabajo en tiempo de ejecución (fase o producción).
- Opcional: un cliente compatible con MCP para realizar pruebas, como cURL, [!DNL MCP Inspector], [!DNL Cursor] o [!DNL Claude Desktop].

Para obtener información general, consulte [[!DNL Adobe App Builder] descripción general](https://developer.adobe.com/app-builder/docs/intro_and_overview/) y [guía de introducción](https://developer.adobe.com/app-builder/docs/get_started/app_builder_get_started/app-builder-intro).

## Creación del proyecto {#create-project}

1. Inicie sesión y cree una carpeta de proyecto:

   ```bash
   aio login
   mkdir my-commerce-tools
   cd my-commerce-tools
   ```

1. Inicialice la aplicación desde la plantilla:

   ```bash
   aio app init --template @adobe/generator-app-commerce-merchandising-mcp-custom-tools
   ```

1. Responda a las indicaciones del generador.

   El nombre del proyecto (`--project-name`, predeterminado `commerce-merchandising-mcp`) debe contener de 1 a 64 letras minúsculas, dígitos o guiones, y debe comenzar con una letra o dígito.

1. Instale las dependencias, cree el archivo de entorno local y vincule el proyecto al espacio de trabajo en tiempo de ejecución:

   ```bash
   npm install
   cp .env.example .env
   aio app use
   ```

### Generación de un proyecto independiente {#standalone}

Para generar un proyecto sin `aio app init`, instale el paquete y [Yeoman](https://yeoman.io/learning/){target="_blank"} y, a continuación, ejecute el generador:

```bash
npm install -g yo @adobe/generator-app-commerce-merchandising-mcp-custom-tools
yo @adobe/app-commerce-merchandising-mcp-custom-tools --skip-prompt \
  --project-name my-commerce-tools --ims-env prod
```

La opción `--skip-prompt` utiliza los valores proporcionados en lugar de solicitar información.

### Agregar la plantilla a un proyecto existente {#existing-project}

También puede agregar la plantilla a un proyecto [!DNL Adobe App Builder] existente. La plantilla agrega la acción `mcp-tool`runtime, que administra las solicitudes MCP y sirve como extremo del servidor. Combina las dependencias necesarias en el proyecto y conserva las acciones y la configuración existentes. Si ya existe una acción denominada `mcp-tool`, el generador se detiene en lugar de reemplazarla. El generador también admite las opciones de carpeta de acciones, ruta de configuración y clave completa a manifiesto de [!DNL Adobe App Builder].


## Revisar los archivos generados {#generated-files}

```text
actions/mcp-tool/      MCP HTTP action, tool definitions, server
actions/middleware/    CORS, IMS authentication, middleware chain
actions/utils.js       Shared action utilities
test/                  Action and middleware unit tests
e2e/                   Deployed-endpoint smoke tests
app.config.yaml        Runtime web action configuration (nodejs:22, raw-http)
.env.example           Environment variable names and IMS defaults; no credentials
README.md              Deployment, client configuration, and custom-tool guide
```

El directorio `actions/mcp-tool/` contiene:

| Archivo | Responsabilidad |
| --- | --- |
| `index.js` | Enrutamiento HTTP, tiempo de ejecución de E/S a conversión de solicitud/respuesta web y la cadena de software intermedio |
| `server.js` | `createMcpServer()`, que registra herramientas |
| `tools.js` | Definiciones de herramientas (`defineTool()`) y `registerTools()` |

### Cómo gestiona el servidor las solicitudes {#server-behavior}

El servidor usa el SDK TypeScript oficial de MCP (`McpServer` con `WebStandardStreamableHTTPServerTransport`). No tiene estado: cada solicitud crea un nuevo servidor y transporte, las respuestas siempre son JSON y el servidor no utiliza secuencias o sesiones SSE. La acción se implementa con `raw-http: true`, por lo que el cuerpo de la solicitud no cambia de alcance al transporte.

| Método | Comportamiento | Autenticación |
| --- | --- | --- |
| `POST` | Administra un mensaje JSON-RPC de MCP o un lote a través de SDK. | Token de IMS obligatorio |
| `GET` | Devuelve una comprobación de estado, como `{ "status": "healthy", ... }`. Una solicitud con `Accept: text/event-stream` devuelve `405`. | Ninguno |
| `OPTIONS` | Controla una solicitud de verificación previa CORS y devuelve `204`. | Ninguno |
| `DELETE` | Devuelve `200`. No hay ninguna sesión para finalizar. | Token de IMS obligatorio |

Como el servidor no tiene estado, no confíe en el estado en memoria entre las llamadas.

## Configurar autenticación {#authentication}

Cada solicitud de MCP `POST` debe incluir un encabezado `Authorization` con un token de acceso IMS. Solo la comprobación de estado `GET` y la solicitud de verificación previa `OPTIONS` son públicas.

Establecer el entorno de IMS en `.env`:

```bash
IMS_ENV=prod
```

<!-- TBD (SME): The previous draft said both "Choose the IMS environment that matches the environment that issues your tokens" and "Set IMS_ENV to prod in all cases." Confirm whether any other value is ever valid. -->

El servidor almacena en caché los resultados de validación de tokens durante un máximo de 5 minutos. Puede seguir aceptando un token revocado mientras su resultado de validación se almacena en caché. El servidor siempre rechaza los tokens caducados.

## Probar localmente {#test}

Ejecute las pruebas unitarias y el filtro:

```bash
npm test
npm run lint
```

`npm test` ejecuta las pruebas unitarias de acción y middleware y escribe la cobertura de `actions/` a `coverage/` en los formatos de resumen de texto y LCOV. `npm run lint` ejecuta ESLint.

De forma opcional, ejecute la acción localmente:

```bash
aio app dev
```

Con `aio app dev`, las acciones se ejecutan localmente en `localhost:9080` de manera predeterminada. Con `aio app run`, las acciones se implementan y sirven desde [!DNL Adobe I/O Runtime] mientras la interfaz de usuario se ejecuta localmente. Para obtener más información, consulte [desarrollo de aplicación aio frente a ejecución de aplicación aio](https://developer.adobe.com/app-builder/docs/guides/development/#aio-app-dev-vs-aio-app-run) y [depuración en [!DNL Visual Studio Code]](https://developer.adobe.com/app-builder/docs/guides/development/#debugging).

## Implementar {#deploy}

Genere e implemente la aplicación:

```bash
aio app build
aio app deploy
```

`aio app deploy` implementa todas las acciones en [!DNL Adobe I/O Runtime] y cualquier archivo estático en la CDN. La salida muestra la URL de acción web, que es el punto final de MCP:

```text
https://<namespace>.adobeioruntime.net/api/v1/web/<runtime-package>/mcp-tool
```

Guarde esta dirección URL. Lo necesita para [registrar su servidor](register.md).

Para quitar la implementación más adelante, ejecute `aio app undeploy`.

## Siguiente paso {#next-step}

[Definir herramientas personalizadas](define-tools.md)

## Referencias {#references}

- [Origen de plantilla](https://github.com/adobe/commerce-merchandising-mcp-custom-tools-template)
- [TypeScript SDK del protocolo de contexto del modelo](https://github.com/modelcontextprotocol/typescript-sdk)

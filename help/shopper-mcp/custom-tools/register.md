---
title: Registrar herramientas personalizadas
description: Registre el servidor de herramientas personalizadas implementado con Shopper MCP Server utilizando el script de herramientas personalizadas integradas y, a continuación, actualice o elimine el registro.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: f23549f512134e441113cd8ac96480d5cc1cada4
workflow-type: tm+mt
source-wordcount: '381'
ht-degree: 2%
---

# Registrar herramientas personalizadas

Después de [implementar su servidor de herramientas personalizado](create-server.md#deploy), registre su extremo MCP con el servidor MCP de Shopper. El registro agrega el extremo al registro de servidor MCP de Commerce Shopper para la instancia [!DNL Adobe Commerce]. A continuación, Shopper MCP Server enumera las herramientas junto con sus herramientas predeterminadas y llama al punto de conexión cuando un agente utiliza una herramienta personalizada.

El extremo se registra con el script `bin/onboard-custom-tools` proporcionado por Adobe, que se ejecuta desde la instancia de Commerce.

## Antes de empezar {#before-you-begin}

- Implemente el servidor de herramientas personalizadas y anote su dirección URL de extremo MCP. El extremo debe utilizar HTTPS en `<namespace>.adobeioruntime.net` o `runtime.adobe.io`. La secuencia de comandos rechaza otros hosts.
- Cargue el script `onboard-custom-tools` en la carpeta `bin` de la carpeta raíz [!DNL Adobe Commerce].
- Confirme que Commerce Services Connector usa [!DNL Adobe Commerce] credenciales JWT (modo `Magento_JWT`). El script firma las solicitudes con estas credenciales. Si el conector utiliza credenciales de cuenta técnica de IMS, la secuencia de comandos advierte que el registro puede rechazar la solicitud.

<!-- TBD (SME): Say where to get the onboard-custom-tools script (for example, from your Adobe Commerce representative or a repository). -->

## Registrar el punto de conexión {#register}

Ejecute estos comandos desde la carpeta raíz [!DNL Adobe Commerce]. Reemplace la URL por el punto final de su propia implementación. El Registro utiliza la dirección URL exacta que ha proporcionado y no anexa `/mcp`.

1. Previsualice la solicitud de registro sin enviarla:

   ```bash
   php bin/onboard-custom-tools onboard --dry-run \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<package>/mcp-tool
   ```

1. Registre el extremo:

   ```bash
   php bin/onboard-custom-tools onboard --env=production --created-by="<your-name>" \
     --runtime-url=https://<namespace>.adobeioruntime.net/api/v1/web/<package>/mcp-tool
   ```

   Para agregar el servidor de herramientas personalizadas al registro de la zona protegida, use `--env=sandbox`.

1. Confirme el registro y las herramientas descubiertas:

   ```bash
   php bin/onboard-custom-tools get
   ```

1. En su cliente MCP, llame a `tools/list` y confirme que aparecen las herramientas personalizadas.

## Administrar el registro {#manage}

| Tarea | Comando |
| --- | --- |
| Actualizar definiciones de herramientas después de implementar los cambios de la herramienta | `php bin/onboard-custom-tools refresh` |
| Mostrar el registro actual y las herramientas almacenadas | `php bin/onboard-custom-tools get` |
| Reemplazar el extremo registrado | Volver a ejecutar `onboard` con el nuevo `--runtime-url` |
| Eliminar el registro | `php bin/onboard-custom-tools delete` |

## Referencia de comando {#reference}

### Comandos {#commands}

| Comando | Descripción |
| --- | --- |
| `onboard` | Registra o reemplaza la URL de tiempo de ejecución y recupera sus herramientas. Requiere `--runtime-url`. |
| `refresh` | Obtiene definiciones de herramienta actualizadas del motor en tiempo de ejecución registrado. |
| `get` | Muestra el registro actual y las herramientas almacenadas. |
| `delete` | Quita el registro. |

### Opciones {#options}

| Opción | Descripción |
| --- | --- |
| `--env=production\|sandbox` | Selecciona las claves de Services Connector y el Registro. El valor predeterminado es `magento_saas/environment`, luego `production`. |
| `--runtime-url=<url>` | Dirección URL de extremo MCP completo usada por `onboard`. El script no anexa `/mcp`. |
| `--created-by=<text>` | Nombre de autor opcional almacenado con el registro. |
| `--tenant-id=<id>` | Anula el ID de inquilino. El valor predeterminado es el ID de entorno de Services Connector. |
| `--registry-url=<url>` | Anula el extremo de GraphQL del Registro. |
| `--dry-run` | Muestra los encabezados de extremo, carga útil y enmascarado sin enviar una solicitud. |
| `-h`, `--help` | Muestra el uso. |

### Extremos del Registro {#registry-endpoints}

| Entorno | Extremo de GraphQL |
| --- | --- |
| Producción | `https://commerce-storefront.adobe.io/mcp-registry/graphql` |
| Zona protegida | `https://commerce-storefront-sandbox.adobe.io/mcp-registry/graphql` |

## Temas relacionados {#related}

- [Resolución de problemas](../troubleshooting.md#custom-tools)

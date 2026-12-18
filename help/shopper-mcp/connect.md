---
title: Conectar con el servidor MCP del comprador
description: Conecte un cliente MCP al servidor MCP del comprador identificando su entorno, configurando los encabezados necesarios, inicializando una sesión y comprobando las herramientas.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 857146011e06d8c810072e2811dbf4a3a79c82c7
workflow-type: tm+mt
source-wordcount: '823'
ht-degree: 1%
---

# Conectar con el servidor MCP del comprador

Conecte su cliente MCP al punto final de Shopper MCP Server asignado a su entorno, envíe los encabezados necesarios y compruebe que se devuelven las herramientas y los datos de catálogo esperados.

## Antes de empezar {#before-you-begin}

- Compruebe que su implementación cumple con los [requisitos previos](prerequisites.md).
- Para las herramientas de carro de compras, pedido y cuenta, [configure la autenticación de comprador](authentication.md). El [!DNL Adobe Commerce Optimizer], [configuró la autenticación de comprador para las herramientas personalizadas](authentication/aco-merchant.md).
- Utilice un cliente MCP compatible con HTTP POST y JSON-RPC 2.0.
- Comience en un entorno que no sea de producción.

## Paso 1: Identificar el entorno {#identify-environment}

Busque el identificador de la instancia y el entorno de Commerce que desea conectar. Los espacios de datos y los inquilinos están aislados, por lo que no reutilice un identificador entre entornos.

| Implementación | Identificador | ¿Dónde lo encuentro? |
| --- | --- | --- |
| [!DNL Adobe Commerce] en infraestructura en la nube o local | ID de entorno o ID de espacio de datos SaaS (un UUID) | En el Administrador de Commerce, vaya a **[!UICONTROL System]** > **[!UICONTROL Services]** > **[!UICONTROL Commerce Services Connector]** y, a continuación, seleccione el espacio de datos de producción o de no producción. |
| [!DNL Adobe Commerce as a Cloud Service] | ID de inquilino o ID de instancia (un valor corto no UUID) e ID de celda | En [!DNL Commerce Cloud Manager] o en el segmento de inquilino del extremo de GraphQL de tienda o `config.json`. El ID de celda es su región. Por ejemplo, en Norteamérica es `na1` y en Europa es `eu1`. |
| [!DNL Adobe Commerce Optimizer] | Se asignó el identificador de instancia o inquilino, y el identificador de vista (`X-View-Id`) | Confirme ambos valores con su representante de [!DNL Adobe Commerce]. |

## Paso 2: Obtener el punto final {#get-endpoint}

Utilice el punto de conexión asignado a su inquilino y entorno. Los siguientes patrones son solo de referencia. El extremo asignado es autoritativo.

| Implementación | Patrón de extremo |
| --- | --- |
| [!DNL Adobe Commerce] en infraestructura en la nube o local (producción) | `https://commerce-storefront.adobe.io/mcp` |
| [!DNL Adobe Commerce] en infraestructura en la nube o local (zona protegida) | `https://commerce-storefront-sandbox.adobe.io/mcp` |
| [!DNL Adobe Commerce as a Cloud Service] (`<cell-id>` es su región, como `na1`) | `https://<cell-id>[-sandbox].api.commerce.adobe.com/<tenant-id>/storefront/mcp` |
| [!DNL Adobe Commerce Optimizer] (producción) | `https://commerce-storefront.adobe.io/mcp` |
| [!DNL Adobe Commerce Optimizer] (zona protegida) | `https://commerce-storefront-sandbox.adobe.io/mcp` |

### Extremos por región y entorno {#endpoints}

[!DNL Adobe Commerce as a Cloud Service] y [!DNL Adobe Commerce Optimizer] utilizan los siguientes extremos de servidor de autenticación MCP y registro MCP para la autenticación de compradores. Para ver el extremo del servidor MCP de comprador, consulte la tabla de este paso.

| Servicio | Producción | Zona protegida |
| --- | --- | --- |
| API de GraphQL del registro MCP | `https://<region>1.api.commerce.adobe.com/mcp-registry/api/graphql`, donde `<region>` es el código de dos letras de su región. Ver [extremos del Registro MCP por región](#registry-endpoints). | `https://na1-sandbox.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Llamada de retorno del servidor MCP Auth | `https://commerce-merchandising-mcp-auth-server.adobe.io/oauth2/callback` | `https://commerce-merchandising-mcp-auth-server-sandbox.adobe.io/oauth2/callback` |

Los entornos de espacio aislado solo están disponibles en Norteamérica (NA), por lo que todas las regiones utilizan los extremos de espacio aislado de Norteamérica.

#### Extremos del Registro de MCP por región {#registry-endpoints}

Utilice el punto final de producción para la región de su inquilino:

| Región | API de GraphQL del registro de MCP de producción |
| --- | --- |
| América del Norte (NA) | `https://na1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Unión Europea (UE) | `https://eu1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Reino Unido (UK) | `https://uk1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Singapur (SG) | `https://sg1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Australia (AU) | `https://au1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| India (IN) | `https://in1.api.commerce.adobe.com/mcp-registry/api/graphql` |
| Japón (JP) | `https://jp1.api.commerce.adobe.com/mcp-registry/api/graphql` |

## Paso 3: Recopilar los valores del encabezado {#headers}

Busque códigos de vista de sitio web, tienda y tienda en el administrador de Commerce en **[!UICONTROL Stores]** > **[!UICONTROL All Stores]**. Copie cada valor exactamente como está configurado.

Si usa el servidor MCP de comprador con [!DNL Adobe Brand Concierge], los códigos de vista del sitio web, la tienda y la tienda se recuperan automáticamente.

| Header | Descripción | Se aplica a |
| --- | --- | --- |
| `X-Environment-Id` | El identificador del [Paso 1](#identify-environment). | Necesario para todas las implementaciones |
| `X-Website-Code` | Sitio web para destinatario. Un valor predeterminado común es `base`. | Necesario para todas las implementaciones |
| `X-Store-Code` | Grupo de almacenamiento a destino. | Necesario para todas las implementaciones |
| `X-Store-View-Code` | Vista de tienda que determina la configuración regional devuelta y los datos de vista de tienda relacionados. | Necesario para todas las implementaciones |
| `X-View-Id` | Identificador de vista utilizado para el enrutamiento de inquilinos. | Solo [!DNL Adobe Commerce Optimizer] |
| `X-Api-Key` | Clave de API del conector de servicios públicos de Commerce para el entorno de producción o de zona protegida. | [!DNL Adobe Commerce] solo en infraestructura en la nube o local |
| `X-Magento-Admin-Endpoint` | URL de Commerce GraphQL, normalmente la URL de base de almacén más `/graphql`. Enruta las solicitudes de carro y cierre de compra al servidor de Commerce. | [!DNL Adobe Commerce] solo en infraestructura en la nube o local |
| `X-Customer-Group` | ID del grupo de clientes. Si se omite, el valor predeterminado es `0`. | Opcional |
| `X-Agent-ID`, `X-Agent-Key`, `X-Session-Id`, `X-Mcp-Registry` | Credenciales del agente, sesión del comprador y búsqueda en el Registro. `X-Mcp-Registry: true` es necesario para cargar las herramientas personalizadas del comerciante. Consulte [Configuración de un agente de IA para la autenticación de compradores](authentication/aco-agent.md#headers). | [!DNL Adobe Commerce Optimizer] solo autenticación de comprador |

>[!WARNING]
>
>`X-Api-Key` es la clave pública, no la mitad privada del par de claves del Conector de servicios de Commerce. No coloque claves privadas u otros secretos en encabezados de solicitud MCP.

## Paso 4: Inicializar la conexión {#initialize}

Envíe una solicitud `initialize` con los encabezados requeridos. Reemplace los marcadores de posición por los valores de su entorno y agregue `X-Api-Key`, `X-Magento-Admin-Endpoint` o `X-View-Id` si su implementación los requiere.

```http
POST /mcp HTTP/1.1
Content-Type: application/json
Accept: application/json, text/event-stream
X-Environment-Id: <environment-or-tenant-id>
X-Website-Code: <website-code>
X-Store-Code: <store-code>
X-Store-View-Code: <store-view-code>

{
  "jsonrpc": "2.0",
  "id": 1,
  "method": "initialize",
  "params": {
    "protocolVersion": "2024-11-05",
    "capabilities": {},
    "clientInfo": {
      "name": "your-agent-name",
      "version": "1.0.0"
    }
  }
}
```

Almacene el(la) `Mcp-Session-Id` devuelto(a) e inclúyalo(a) en solicitudes posteriores, según lo requiera su cliente MCP.

## Paso 5: Verificar la conexión {#verify}

1. Llame a `tools/list` y confirme que aparecen las herramientas esperadas.

   El conjunto de herramientas varía según la implementación, la habilitación de características y la configuración del inquilino. Ver [Disponibilidad por implementación](overview.md#availability).

1. Enviar una solicitud `product_search` básica.
1. Confirme que la respuesta contiene productos de la vista de tienda o de catálogo esperada para [!DNL Adobe Commerce Optimizer].

Confirme también lo siguiente:

- El ID de entorno o inquilino y los códigos de vista de sitio web, tienda y tienda coinciden con el almacén deseado.
- Se ha completado la sincronización del catálogo.
- Si [!DNL Product Recommendations] está habilitado, `product_recommendations` devuelve resultados.
- Las herramientas de carro de compras y cierre de compra solo se prueban en un entorno que no es de producción.

Si falla una comprobación, consulte [Solución de problemas](troubleshooting.md).

## Opcional: enrute a través de un dominio personalizado {#custom-domain}

Puede utilizar un proxy inverso de CDN para exponer el extremo de MCP en un dominio que controla, como `https://yourdomain.com/mcp`. Configure el proxy para enrutar la ruta de acceso `/mcp` al extremo asignado por Adobe y para pasar o establecer los encabezados requeridos.

Coordine la configuración con su proveedor de CDN y el representante de [!DNL Adobe Commerce] y, a continuación, verifique el punto de conexión, los encabezados y la configuración TLS.

## Pasos siguientes {#next-steps}

- Revise la [referencia de herramientas](tools-reference.md).
- [Crear herramientas personalizadas](custom-tools/create-server.md) para la funcionalidad específica de la empresa.

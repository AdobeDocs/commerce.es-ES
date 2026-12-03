---
title: Preparar una página de inicio de sesión de tienda sin encabezado
description: Implemente el traspaso OAuth 2.0 para agentes de IA en las páginas de inicio de sesión y creación de cuenta de una tienda personalizada sin encabezado con la API de GraphQL [!DNL Adobe Commerce].
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: df4bb2d3f11d1dcae60c8eeb33108b4584601b3a
workflow-type: tm+mt
source-wordcount: '292'
ht-degree: 0%
---

# Preparar una página de inicio de sesión de tienda sin encabezado

Si su tienda no está basada en Commerce Storefront con tecnología de [!DNL Edge Delivery Services], implemente este contrato en sus páginas de inicio de sesión y de creación de cuenta. Las páginas completan la solicitud OAuth 2.0 con la API GraphQL [!DNL Adobe Commerce].

1. Lea los parámetros de solicitud de la cadena de consulta de la página de inicio de sesión:

   | Parámetro | Requerido | Descripción |
   | --- | --- | --- |
   | `response_type` | Sí | Debe ser `code`. |
   | `client_id` | Sí | ID del cliente OAuth 2.0 registrado en el administrador de Commerce. |
   | `redirect_uri` | Sí | Debe coincidir exactamente con un URI de redirección registrado para el cliente. |
   | `code_challenge` | Sí | reto de código PKCE. |
   | `code_challenge_method` | Sí | Debe ser `S256`. |
   | `scope` | No | Ámbitos separados por espacios. Sin ella, se aplican los ámbitos permitidos del cliente. |
   | `state` | No | Devuelto sin cambios al cliente. |

1. Mantenga los parámetros mientras el comprador inicia sesión o crea una cuenta, por ejemplo, en `sessionStorage` para la pestaña del explorador actual. No contienen ningún secreto.

1. Inicie sesión como de costumbre, por ejemplo, con la mutación `generateCustomerToken`.

1. Llame a la mutación `issueOauthAuthorizationCode` a través de HTTPS, con el token de cliente en el encabezado `Authorization: Bearer`:

   ```graphql
   mutation {
     issueOauthAuthorizationCode(input: {
       client_id: "<client_id>"
       redirect_uri: "<redirect_uri>"
       scope: "<scope>"
       state: "<state>"
       code_challenge: "<code_challenge>"
       code_challenge_method: "S256"
     }) {
       redirect_url
     }
   }
   ```

1. Envíe el explorador a `redirect_url`, por ejemplo, con `window.location.assign()`. La dirección URL lleva `code`, `state` y `iss`, o un OAuth 2.0 `error` que administra el agente. El código puede utilizarse una vez y caduca pasados cinco minutos.

Si la mutación devuelve un error de GraphQL, no lo redirija. En su lugar, mostrar el error al comprador. Esto sucede cuando el cliente o el URI de redireccionamiento no son válidos, la solicitud no utiliza HTTPS o el token no es un token de cliente.

Para permitir que los compradores vean y eliminen los agentes que vincularon, por ejemplo, en la página de la cuenta, use la consulta `customerOauthAuthorizations` y la mutación `revokeOauthAuthorization(client_id)`.

## Siguiente paso {#next-step}

Vuelva a [Configurar la autenticación de comprador](../authentication.md#activate) y activar el MCP de comprador.

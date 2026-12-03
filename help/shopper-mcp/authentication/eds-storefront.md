---
title: Preparar la página de inicio de sesión de Commerce Storefront
description: Agregue el envío de OAuth 2.0 para los agentes de IA a los bloques de inicio de sesión y creación de cuenta de Commerce Storefront con tecnología [!DNL Edge Delivery Services].
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: df4bb2d3f11d1dcae60c8eeb33108b4584601b3a
workflow-type: tm+mt
source-wordcount: '135'
ht-degree: 0%
---

# Preparar la página de inicio de sesión de Commerce Storefront

La página de inicio de sesión es a donde el agente envía al comprador. La página recibe los parámetros de solicitud de OAuth 2.0 (`response_type`, `client_id`, `redirect_uri`, `scope`, `state`, `code_challenge`, `code_challenge_method`) en su cadena de consulta.

En Commerce Storefront con tecnología [!DNL Edge Delivery Services], el traspaso de OAuth 2.0 se ejecuta en los bloques `commerce-login` y `commerce-create-account`. Si su tienda está basada en [Commerce boilerplate](https://github.com/hlxsites/aem-boilerplate-commerce/tree/agentcom-2491), siga [Inicie sesión o cree una cuenta para agentes de IA con OAuth 2.0](https://experienceleague.adobe.com/en/tools/commerce-storefront/how-tos/sign-in-or-create-account-for-ai-agents/) para actualizar estos bloques.

## Siguiente paso {#next-step}

Vuelva a [Configurar la autenticación de comprador](../authentication.md#activate) y activar el MCP de comprador.

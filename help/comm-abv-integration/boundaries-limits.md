---
title: Límites y límites
description: Descubra qué automatiza la integración de [!DNL Adobe Brand Visibility] para cada origen de catálogo, dónde sigue siendo responsable su equipo y qué limita la cobertura.
role: Admin, User, Leader
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '233'
ht-degree: 1%
---
# Límites y límites

Utilice esta página para comprender qué se automatiza la integración de [!DNL Adobe Brand Visibility] y dónde sigue siendo responsable su equipo.

## Qué cambia Adobe y qué no cambia {#responsibilities}

| Origen del catálogo | controladores de Adobe | Su equipo se encarga |
| --- | --- | --- |
| [!DNL Adobe Commerce] en infraestructura en la nube o local, o [!DNL Adobe Commerce as a Cloud Service] | Aplica el enriquecimiento de catálogo aprobado a los campos de producto. | Resolución de conflictos con otros procesos de ingesta. Ver [Anulaciones e ingesta de catálogo](enrich-products/enrich-product-catalog.md#overrides-ingestion). |
| [!DNL Adobe Commerce Optimizer] | Almacena el enriquecimiento de catálogo aprobado como una capa. El catálogo base no se ha modificado. | Configurando vistas de catálogo que incluyen la capa [!DNL Adobe Brand Visibility]. |
| Plataforma de comercio de terceros | Almacena el enriquecimiento de catálogo aprobado en [!DNL Adobe Commerce Optimizer] y emite eventos de actualización. Adobe nunca escribe directamente en su plataforma. | Ingresando el catálogo en [!DNL Adobe Commerce Optimizer] y generando la integración de sincronización-retorno que decide qué se escribe, cuándo y en qué campos. |

Para cada fuente, el enriquecimiento de PDP se sirve solo a los agentes de IA en el perímetro de CDN y no cambia el catálogo, el código de tienda o el backend comercial.

## Rastrear y legibilidad de bots {#crawling}

Las perspectivas de catálogo y PDP suponen que los bots relevantes para LLM pueden acceder a las URL que le interesan y que las páginas están estructuradas para que el análisis automatizado sea fiable. Estos factores pueden reducir la cobertura:

- Reglas de robots que bloquean los rastreadores de IA
- Muros de autenticación o inicio de sesión
- Bloqueo geográfico
- Personalización completa

## Escala {#scale-limits}

Los catálogos grandes y los recuentos altos de URL pueden sobrecargar la rastrea, el análisis y la implementación de Edge.

<!-- TBD (SME): Add specific limits, such as maximum SKUs, URLs per store view, store views per brand, or ingestion rate limits. If none apply, remove this section. -->

## Temas relacionados {#related-topics}

- [Resumen de integración](overview.md)
- [Requisitos previos](prerequisites.md)
- [Resumen de enriquecimiento](enrich-products/overview.md)

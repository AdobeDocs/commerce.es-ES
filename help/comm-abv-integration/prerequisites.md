---
title: Requisitos previos para la integración de [!DNL Adobe Brand Visibility]
description: Revise los requisitos de acceso, entorno y tienda para conectar un catálogo comercial a [!DNL Adobe Brand Visibility].
role: Admin, Developer
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '234'
ht-degree: 0%
---
# Requisitos previos para la integración de [!DNL Adobe Brand Visibility]

Confirme estos requisitos antes de conectar un catálogo. Para acceder a la integración del catálogo comercial, póngase en contacto con el administrador de cuentas técnico.

## Todos los orígenes de catálogo {#all-sources}

- **Aprovisionamiento:** Su organización está aprovisionada para [!DNL Adobe Brand Visibility] y tiene permiso para administrar conexiones de marca.
- **Ámbito:** Sabe qué marca y vista de tienda conectar, incluida la dirección URL de la tienda y cualquier configuración regional o prefijo de ruta.
- **Entorno:** Sabe si está configurando una zona protegida o un entorno de producción. No conecte proyectos de zonas protegidas a datos de producción de Commerce a menos que sea intencional.
- **Roles:** Los roles de usuario en [!DNL Adobe Experience Cloud] y Commerce otorgan a las personas que aprueban implementaciones los permisos que necesitan en ambos sistemas.
- **Rastreabilidad:** los bots agénticos y orientados a LLM pueden rastrear las direcciones URL de la tienda que desee analizar. Las reglas, la autenticación, el bloqueo geográfico y la personalización avanzada de los robots pueden reducir la cobertura. Consulte [Límites y límites](boundaries-limits.md#crawling).

## Requisitos específicos de Source {#source-specific}

| Origen del catálogo | Requisitos adicionales |
| --- | --- |
| [!DNL Adobe Commerce] en infraestructura en la nube o local, o [!DNL Adobe Commerce as a Cloud Service] | Los servicios de Commerce y la conectividad del catálogo requeridos están habilitados y en buen estado. Un administrador de Commerce puede proporcionar el ID de entorno, el sitio web, el almacén y los códigos de vista del almacén, así como una clave de API. |
| [!DNL Adobe Commerce Optimizer] | El catálogo está disponible y sincronizado en [!DNL Adobe Commerce Optimizer]. El administrador de cuentas técnico está disponible para completar la conexión del inquilino. |
| Plataforma de comercio de terceros | Un inquilino de [!DNL Adobe Commerce Optimizer], un proyecto de [!DNL Adobe Developer Console] y los servicios de API necesarios. Ver [requisitos previos de terceros](connect-to-abv/third-party/overview.md#prerequisites). |

## Siguiente paso {#next-step}

[Elija una ruta de conexión](connect-to-abv/overview.md).

---
title: Conectar un catálogo [!DNL Adobe Commerce] a [!DNL Adobe Brand Visibility]
description: Conecte un catálogo de Adobe Commerce en la infraestructura de la nube, de forma local o Adobe Commerce as a Cloud Service a [!DNL Adobe Brand Visibility] antes de revisar las oportunidades.
role: Admin, User
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '251'
ht-degree: 0%
---
# Conectar un catálogo [!DNL Adobe Commerce] a [!DNL Adobe Brand Visibility]

Configure una conexión de vista de tienda para que [!DNL Adobe Brand Visibility] pueda acceder a su catálogo [!DNL Adobe Commerce]. El enriquecimiento del catálogo aprobado se aplica a los campos de producto de este catálogo.

Estos pasos son los mismos para [!DNL Adobe Commerce] en la infraestructura en la nube o de forma local y para [!DNL Adobe Commerce as a Cloud Service].

<!-- TBD (SME): Confirm which values Adobe Commerce as a Cloud Service users enter for Environment ID (for example, the tenant ID), API Key, Host Name, and Adobe Commerce Endpoint, and where they find them. -->

<!-- TBD (SME): The previous draft of this page said approved catalog enrichments are "stored in Adobe Commerce Optimizer as a layer" for this source. Other pages say they are applied to the Commerce catalog. Confirm which is correct. -->

## Antes de empezar {#before-you-begin}

Complete [los requisitos previos](../prerequisites.md) y obtenga lo siguiente de su administrador de Commerce:

- URL de vista de tienda
- ID de entorno
- Código de sitio web, código de tienda y código de vista de tienda
- Clave de API
- Nombre de host y extremo [!DNL Adobe Commerce], si su entorno los requiere

<!-- TBD (SME): Explain when Host Name and Adobe Commerce Endpoint are required, and where an administrator creates or finds the API key. -->

## Agregar una vista de tienda {#add-store-view}

1. En [!DNL Adobe Brand Visibility], en el carril izquierdo, vaya a **[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**.
1. Busque la marca que desee configurar y, a continuación, haga clic en su icono de lápiz.

   ![Tarjeta de marca en la administración de marcas con el icono de edición de lápiz resaltado](../assets/brand-management-edit-icon.png)

1. Haga clic en **[!UICONTROL Manage connections]**.
1. Seleccione la ficha **[!UICONTROL Commerce]** y luego haga clic en **[!UICONTROL Add Store View]**.

   ![Formulario de configuración de Commerce con los campos URL de vista de tienda, ID de entorno, código de sitio web, código de tienda y código de vista de tienda](../assets/abv-commerce-paas-config.png) necesarios

1. Complete los campos. Consulte [Descripciones de los campos](#commerce-connection-fields).
1. Haga clic en **[!UICONTROL Save]**.

Para quitar una configuración de vista de tienda, abra su entrada y haga clic en **[!UICONTROL Delete]**.

## Descripciones de campos {#commerce-connection-fields}

| Campo | Requerido | Descripción |
| --- | --- | --- |
| [!UICONTROL Store View URL] | Sí | URL de tienda para la vista de tienda, incluido cualquier prefijo de configuración regional o de ruta, como `https://brand.example.com/fr/`. |
| [!UICONTROL Environment ID] | Sí | Identifica el entorno [!DNL Adobe Commerce] al que se conecta [!DNL Adobe Brand Visibility]. |
| [!UICONTROL Website Code] | Sí | Código para el sitio web [!DNL Adobe Commerce]. |
| [!UICONTROL Store Code] | Sí | Código para el almacén [!DNL Adobe Commerce]. |
| [!UICONTROL Store View Code] | Sí | Código para la vista del almacén [!DNL Adobe Commerce]. |
| [!UICONTROL Host Name] | No | Nombre de host de su instancia [!DNL Adobe Commerce]. |
| [!UICONTROL Adobe Commerce Endpoint] | No | URL de su instancia [!DNL Adobe Commerce]. |
| [!UICONTROL API Key] | Sí | Autentica solicitudes a [!DNL Adobe Commerce] API. Haga clic en **[!UICONTROL Copy]** para copiar la clave guardada. |

## Siguiente paso {#next-steps}

[Revisar oportunidades de enriquecimiento](../enrich-products/overview.md).

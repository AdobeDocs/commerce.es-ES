---
title: Conectar un catálogo [!DNL Adobe Commerce Optimizer] a [!DNL Adobe Brand Visibility]
description: Conecte un catálogo de Adobe Commerce Optimizer, incluido uno que contenga un catálogo comercial de terceros, a [!DNL Adobe Brand Visibility].
role: Admin, User
recommendations: noCatalog
source-git-commit: 804a514d75227867c7f7b25fda62e8b67a35e732
workflow-type: tm+mt
source-wordcount: '287'
ht-degree: 0%
---
# Conectar un catálogo [!DNL Adobe Commerce Optimizer] a [!DNL Adobe Brand Visibility]

Agregue una vista de tienda en [!DNL Adobe Brand Visibility] y, a continuación, trabaje con su administrador de cuentas técnico para conectar su inquilino de [!DNL Adobe Commerce Optimizer]. El enriquecimiento de catálogo aprobado se almacena en [!DNL Adobe Commerce Optimizer] como una capa denominada [!DNL Adobe Brand Visibility]. El catálogo base no ha cambiado.

>[!IMPORTANT]
>
>Si el catálogo proviene de una plataforma de comercio de terceros, este es el último paso de la [configuración de terceros](third-party/overview.md#implementation-lifecycle). Complete [Paso 1: ingrese el catálogo](third-party/ingest-catalog.md) y [Paso 2: sincronice primero los datos enriquecidos](third-party/sync-back.md).

## Antes de empezar {#before-you-begin}

- Complete [requisitos previos](../prerequisites.md).
- Confirme que el catálogo está disponible y sincronizado en [!DNL Adobe Commerce Optimizer].
- Tenga su ID de inquilino [!DNL Adobe Commerce Optimizer], región y tipo de entorno (zona protegida o producción) de [!DNL Commerce Cloud Manager].

<!-- TBD (SME): Confirm whether the catalog view ID is entered anywhere in Adobe Brand Visibility or provided to the Technical Account Manager. -->

## Agregar una vista de tienda {#add-store-view}

1. En [!DNL Adobe Brand Visibility], en el carril izquierdo, vaya a **[!UICONTROL Configuration]** > **[!UICONTROL Brands management]**.
1. Busque la marca que desee configurar y, a continuación, haga clic en su icono de lápiz.

   ![Tarjeta de marca en la administración de marcas con el icono de edición de lápiz resaltado](../assets/brand-management-edit-icon.png)

1. Haga clic en **[!UICONTROL Manage connections]**.
1. Seleccione la ficha **[!UICONTROL Commerce]** y luego haga clic en **[!UICONTROL Add Store View]**.

   ![Formulario de configuración de Commerce](../assets/abv-commerce-config.png)

1. Complete los campos. Consulte [Descripciones de los campos](#field-descriptions).
1. Haga clic en **[!UICONTROL Save]**.

Para quitar una configuración de vista de tienda, abra su entrada y haga clic en **[!UICONTROL Delete]**.

## Conecte su inquilino {#connect-tenant}

1. Trabaje con el administrador de cuentas técnico para conectar el catálogo [!DNL Adobe Commerce Optimizer] a su inquilino [!DNL Adobe Brand Visibility].
1. Espere a que finalice el trabajo de sincronización o validación inicial antes de confiar en los resultados del catálogo o auditoría para la vista de tienda.
1. Compruebe que los datos del catálogo y la tienda estén disponibles en [!DNL Adobe Brand Visibility].

<!-- TBD (SME): Describe how Adobe Brand Visibility shows that the connection is active. -->

## Descripciones de campos {#field-descriptions}

| Campo | Requerido | Descripción |
| --- | --- | --- |
| [!UICONTROL Store View URL] | Sí | URL de tienda para la vista de tienda, incluido cualquier prefijo de configuración regional o de ruta, como `https://brand.example.com/` o `https://brand.example.com/fr/`. [!DNL Adobe Brand Visibility] trata esta dirección URL como si estuviera en el ámbito de los flujos de trabajo de catálogo y auditoría. |
| [!UICONTROL Environment ID] | Sí | Identifica el entorno [!DNL Adobe Commerce Optimizer] al que se conecta [!DNL Adobe Brand Visibility]. |
| [!UICONTROL Limit maximum characters for product name] | No | Recuento máximo de caracteres para las sugerencias de nombres de productos generadas. |
| [!UICONTROL Limit maximum characters for product description] | No | Recuento máximo de caracteres para las sugerencias de descripción de producto generadas. |

<!-- TBD (SME): Confirm that Environment ID here refers to the Adobe Commerce Optimizer environment (the previous draft said "Adobe Commerce on Cloud or on-premises"). Also confirm whether the character-limit options are available only for Adobe Commerce Optimizer. -->

## Siguiente paso {#next-steps}

[Revisar oportunidades de enriquecimiento](../enrich-products/overview.md).

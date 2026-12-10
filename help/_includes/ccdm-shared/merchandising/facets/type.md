---
source-git-commit: 09c4e7afffa9cc12bcd7b61bd0678815093d43e6
workflow-type: tm+mt
source-wordcount: '235'
ht-degree: 0%
---
<!--
SOURCE OF TRUTH: Edit this file in the commerce.en repo:
https://github.com/Adobe-Enterprise-Docs/commerce.es-ES/blob/main/help/_includes/ccdm-shared/merchandising/facets/type.md

This content is shared by the Adobe Commerce Optimizer Guide (commerce.en) and the
Merchandising Services with CCDM Guide (commerce-admin.en). Changes made in commerce.en
are synced automatically to commerce-admin.en, so do not edit the copy in that repo.
This includes related images in help/assets/ccdm-shared/.
-->

# Tipos de facetas

Las facetas vienen en una variedad de tipos y aparecen en la lista *Filtros* solo cuando son relevantes. La lista de facetas disponibles cambia según los productos devueltos. Las siguientes características afectan su presentación y comportamiento:

- Facetas ancladas: las facetas más utilizadas se pueden anclar en la parte superior de la lista. Las facetas restantes se enumeran en *Tipo de orden* después de las facetas ancladas.
- Facetas dinámicas: atributos de producto que [Adobe AI](https://business.adobe.com/es/ai.html) encuentra más relevantes para un conjunto de productos y una consulta. El cálculo tiene en cuenta los metadatos de atributos de todo el catálogo y determina, en el momento de la consulta, las facetas más relevantes para la misma.
- Facetas de precio: devuelven productos por rango de precios. En el área de trabajo [*Configuración*](https://experienceleague.adobe.com/es/docs/commerce/optimizer/settings), especifique el número de selecciones y el valor de intervalo para cada rango de precios. Los valores predeterminados son 8 selecciones con un valor de intervalo de 5. La configuración actualizada tarda unos 15 minutos en aparecer en la tienda.

## Etiquetas de faceta

Puede editar etiquetas de faceta desde el [espacio de trabajo de facetas](https://experienceleague.adobe.com/es/docs/commerce/optimizer/merchandising/facets/workspace).

## Tipo de orden

Todas las facetas representadas para la tienda se ordenan alfabéticamente o por recuento.

| Tipo de orden | Descripción |
|--- |--- |
| Alfabético | En la lista de la tienda *Filtros*, las facetas se ordenan alfabéticamente. |
| Recuento | Las facetas también se pueden ordenar por el número de valores encontrados por faceta en el conjunto actual de productos devueltos. |

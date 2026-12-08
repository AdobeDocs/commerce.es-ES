---
title: Notas de la versión [!DNL Adobe Commerce Optimizer Connector]
description: Obtenga información acerca de las notas de la versión de [!DNL Adobe Commerce Optimizer Connector], incluidas las nuevas funciones, las correcciones de errores y los problemas conocidos de la sincronización y exportación del catálogo.
autotag-review: '2026-06-17T15:08:59.000Z'
feature: Release Notes
TQID: 'https://experienceleague.adobe.com/6NeLAfThvIWIyV4Y6OWtL8V9mC7lPy7UH-Zli8E-WEk'
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
  - id: b974b164-8a4e-43b8-a9e2-8e67ec131677
    internal-label: Commerce on Prem
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: f08fa0de-a550-4acd-b570-f81cf1d03aaf
    internal-label: Commerce ecosystem
  - id: e7dae43f-215c-4cdf-90d3-c5a461a6e669
    internal-label: Admin tools and workspace
  - id: adedf70c-c1e1-5734-acdc-c5c43b114964
    internal-label: Release Notes
subfeature_v2:
  - id: dad884f1-e840-49a1-970e-2f965bdbc410
    internal-label: Extensions
  - id: a40ebd6b-b542-4432-a730-1803ef74518d
    internal-label: Data Transfer
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: aa2f3246-cb95-4b30-8899-fdf7d73550cc
    internal-label: Reporting
  - id: b5ce8718-c3af-4fdb-a1a9-fca32f83a87c
    internal-label: Implementation
source-git-commit: d5196ad9e89d07f203b04e5a376c57ba7b18ce77
workflow-type: tm+mt
source-wordcount: '672'
ht-degree: 0%
---
# Notas de la versión de Adobe Commerce Optimizer Connector

Estas notas de la versión describen todas las versiones para [!DNL Adobe Commerce Optimizer Connector] e incluyen:

![Nuevas](../assets/new.svg) nuevas características
![Se corrigió el problema](../assets/fix.svg) Correcciones y mejoras
![Problema conocido](../assets/bug.svg) Problemas conocidos

## Versiones de 2026

### Versión 1.2.2

_4 de diciembre de 2026_

![Corrección](../assets/fix.svg) **Se mejoró la validación de URL para las solicitudes de API.** Esta corrección reduce el riesgo de que las credenciales estén expuestas a destinos no deseados. <!--MDEE-1495-->

### Versión 1.2.1

_19 de octubre de 2026_

![Corrección](../assets/fix.svg) **Se ha conservado el comportamiento de sincronización de categorías**: Adobe Commerce Optimizer Connector conserva la ruta de acceso de la URL y almacena el código de vista como identificadores de fuentes de categorías, lo que mantiene la sincronización correcta. Cuando las categorías se mueven dentro de un árbol de categorías, se sincronizan las nuevas rutas y se eliminan las rutas anteriores.<!--MDEE-1473-->

### Versión 1.2.0

_13 de octubre de 2026_

![Corrección](../assets/fix.svg) Habilitar la fuente de tiendas para el servicio de pago. <!--MDEE-1459-->
![Corregir](../assets/fix.svg) Los vídeos del producto ahora se sincronizan con [!DNL Adobe Commerce Optimizer], conservando su orden configurado. <!--DATA-7320-->

### Versión 1.1.1

_30 de septiembre de 2026_

![Corregir](../assets/fix.svg) El orden de las imágenes de producto se conserva en las experiencias de comercio. El [!DNL Adobe Commerce Optimizer Connector] ahora sincroniza el orden de clasificación de cada imagen de producto con Adobe Commerce Optimizer, de modo que las imágenes de producto se muestran en la secuencia deseada.<!--MDEE-1468-->

### Versión 1.1.0

_2 de septiembre de 2026_

![Nuevos](../assets/new.svg) **atributos de categoría ahora incluidos en la sincronización de catálogos**- [!DNL Adobe Commerce Optimizer Connector] ahora sincroniza los atributos de categoría y sus metadatos con [!DNL Adobe Commerce Optimizer], por lo que los atributos de categoría personalizados están disponibles para la comercialización. <!--MDEE-1373-->

### Versión 1.0.17

_1 de septiembre de 2026_

![Corregir](../assets/fix.svg) **Sincronización de catálogo más rápida para tiendas con múltiples vistas de tiendas**- [!DNL Adobe Commerce Optimizer Connector] ahora filtra productos y categorías por vista de tienda antes de extraer datos de fuente, en lugar de extraer cada vista de tienda y descartar los resultados irrelevantes posteriormente. Esta actualización reduce significativamente el tiempo de sincronización y resincronización de los catálogos con muchas vistas de tiendas. <!--MDEE-1441-->

### Versión 1.0.16

_7 de agosto de 2026_

![Corrección](../assets/fix.svg) **La sincronización del catálogo ya no se detiene en una configuración no válida**-Se ha corregido un problema por el que la sincronización del catálogo podría ejecutarse indefinidamente si faltaba la configuración de [!DNL Adobe Commerce Optimizer Connector] o no era válida. La sincronización ahora se completa y registra una advertencia en lugar de seguir ejecutándose. <!--MDEE-1413-->

![Corregir](../assets/fix.svg) **Solicitudes de administrador [!DNL Adobe Commerce Optimizer] más confiables**-Se corrigió un problema en el que [!DNL Adobe Commerce Optimizer Connector] podría usar una dirección URL incorrecta para [!DNL Adobe Commerce Optimizer] solicitudes de administrador, lo que podría provocar que esas solicitudes no se completen correctamente. <!--COMOPT-2288-->

![Corrección](../assets/fix.svg) **Operaciones de actualización y revisión más fiables**: se ha corregido un problema por el que las operaciones de actualización y revisión podrían dirigirse al entorno incorrecto, lo que podría provocar un error en las solicitudes. <!--COMOPT-2288-->

### Versión 1.0.15

_10 de julio de 2026_

![Corrección](../assets/fix.svg) Se agregó compatibilidad de ordenación a la fuente Categorías. <!--MDEE-1409-->

### Versión 1.0.14

_11 de junio de 2026_

![Corrección](../assets/fix.svg) **Compatibilidad con PHP 8.5** - [!DNL Adobe Commerce Optimizer Connector] ahora es compatible con PHP 8.5, por lo que puede actualizar su entorno [!DNL Adobe Commerce] sin interrumpir la funcionalidad del conector o la sincronización del catálogo. <!--MDEE-1388-->

![Corrección](../assets/fix.svg) **Los libros de precios se actualizan después de cambiar de divisa** - Los precios actualizados se reflejan automáticamente en Adobe Commerce Optimizer después de cambiar de divisa. <!--MDEE-1384-->

![Corrección](../assets/fix.svg) **La navegación respeta las categorías principales deshabilitadas u ocultas**: los productos de las jerarquías de categorías deshabilitadas u ocultas ya no aparecen inesperadamente en las experiencias de navegación.<!--MDEE-1385-->

![Corregir](../assets/fix.svg) **URL de categoría coherentes después de las actualizaciones de ensayo**: los vínculos de categoría y la navegación siguen siendo precisos después de aplicar las actualizaciones de ensayo. <!--MDEE-1395-->

### Versión 1.0.13

_6 de mayo de 2026_

![Corrección](../assets/fix.svg) **Se mejoraron las instrucciones de configuración de [!DNL Adobe Commerce Optimizer Connector]** - Se ha actualizado la página de configuración de [!DNL Adobe Commerce Optimizer] en el administrador de Commerce para vincular a la guía de integración de _[!DNL Adobe Commerce Optimizer Connector]_.
<!--COMOPT-1922-->

![Corrección](../assets/fix.svg) **[!DNL Adobe Commerce Optimizer Connector]mejora de metadatos**: [!DNL Adobe Commerce Optimizer Connector] ahora incluye su versión instalada en el encabezado de metadatos. Esta mejora permite a los equipos identificar rápidamente qué versión del conector se está usando durante la solución de problemas o las contrataciones de soporte técnico.<!--MDEE-1323-->

### Versión 1.0.12

_2 de abril de 2026_

![Nuevo](../assets/new.svg) **Se ha agregado compatibilidad con la fuente Categorías en el comando `saas:resync`**. Ahora puede actualizar y ver fácilmente los datos de categoría más recientes mediante el comando CLI `saas:resync`:

```shell
bin/magento saas:resync --feed=categories
```

### Versión 1.0.11

_10 de marzo de 2026_

![Se ha corregido un problema](../assets/fix.svg) que bloqueaba el acceso a la página de configuración de [!DNL Commerce Services Connector] desde los menús de administración de Commerce **[!UICONTROL System]** y **[!UICONTROL Configuration]** cuando [!DNL Adobe Commerce Optimizer Connector] estaba instalado en una instancia de [!DNL Adobe Commerce].  Ahora puede acceder a la página de configuración de [!DNL Commerce Services Connector] cuando ambas extensiones estén instaladas. <!--MDEE-1322-->


### Versión 1.0.10

_9 de marzo de 2026_

![Corrección](../assets/fix.svg) Si accede a la página **[!UICONTROL Data Feed Sync Status]** antes de completar la configuración del conector, ahora se le redirigirá automáticamente a la página de configuración del conector. Este flujo guiado garantiza que la instalación del conector se complete y ayuda a evitar errores causados por la falta de opciones de configuración que podrían dar como resultado elementos de estado incompletos o con errores.<!--MDEE-1296-->

### Versión v1.0.9

_1 de marzo de 2026_

Versión de disponibilidad general de [!DNL Adobe Commerce Optimizer Connector].

>[!NOTE]
>
>Si ha participado en el programa Beta para [!DNL Adobe Commerce Optimizer Connector] y tiene instalada una versión anterior de la extensión, actualice a la versión de disponibilidad general para recibir las actualizaciones más recientes.

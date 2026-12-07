---
source-git-commit: ff83b664230fa36678279aca122f82b2dbbc7f2d
workflow-type: tm+mt
source-wordcount: '1388'
ht-degree: 0%
---
<!--
SOURCE OF TRUTH: Edit this file in the commerce.en repo:
https://github.com/Adobe-Enterprise-Docs/commerce.es-ES/blob/main/help/_includes/ccdm-shared/merchandising/rules/workspace.md

This content is shared by the Adobe Commerce Optimizer Guide (commerce.en) and the
Merchandising Services with CCDM Guide (commerce-admin.en). Changes made in commerce.en
are synced automatically to commerce-admin.en, so do not edit the copy in that repo.
This includes related images in help/assets/ccdm-shared/.
-->

# Workspace de reglas de comercialización

El área de trabajo *Reglas de comercialización* enumera la selección actual de reglas y su estado, y proporciona acceso a las herramientas que necesita para crear y administrar reglas. Puede asignar el ámbito de las reglas a todas las [vistas de catálogo](https://experienceleague.adobe.com/es/docs/commerce/optimizer/setup/catalog-view) (globales) o a una sola vista de catálogo. Consulte [Vista de catálogo de Select](#select-catalog-view) para ver cómo filtrar por vista de catálogo y crear reglas por vista de catálogo. Desde el espacio de trabajo puede:

- Buscar reglas
- Ver detalles de la regla
- Activar/desactivar reglas
- Eliminar reglas
- Acceso al editor de reglas

El área de trabajo también incluye **[reglas de supresión de búsqueda](https://experienceleague.adobe.com/es/docs/commerce/optimizer/merchandising/rules/overview#search-suppression-rules)**. Utilice los mismos controles de administración de reglas para editar, programar, habilitar o deshabilitar estas reglas. Para configurar las condiciones de consulta y publicar cambios, vea [Crear y administrar reglas de supresión de búsqueda](https://experienceleague.adobe.com/es/docs/commerce/optimizer/merchandising/rules/add#search-suppression-rules). No se muestra una vista previa de las reglas de supresión de búsqueda.

![Workspace de reglas de comercialización](/help/assets/ccdm-shared/rules/rules-workspace.png)

## Administrar la regla de categoría predeterminada {#default-category-rule}

La **regla de categoría predeterminada** es un tipo de regla independiente de **regla de categoría** y **regla de búsqueda predeterminada**. Proporciona lógica de clasificación y comercialización para todas las categorías sin una regla de categoría específica. Puede definir una única regla de categoría predeterminada; no necesita seleccionar categorías ni una categoría raíz de Adobe Commerce.

En el área de trabajo, busque **Categoría predeterminada** en la columna **Condiciones** para identificar la regla de categoría predeterminada. Las reglas específicas de la categoría muestran **Categoría**, mientras que la regla de búsqueda predeterminada muestra **Predeterminado**.

1. Para crear la regla, haga clic en **[!UICONTROL Create rule]** y seleccione **Regla de categoría predeterminada** en **[!UICONTROL Rule type & conditions]**. Siga [Crear y administrar una regla de categoría predeterminada](https://experienceleague.adobe.com/es/docs/commerce/optimizer/merchandising/rules/add#default-category-rule).
1. Para actualizar el valor predeterminado existente, busque la fila marcada **Categoría predeterminada** y seleccione **Más** (...) > **Editar**. Revise su clasificación, sus acciones de comercialización y sus detalles. Luego, haga clic en **Guardar y publicar**.
1. Después de la publicación, compruebe las páginas de categoría sin una regla específica para comprobar el comportamiento predeterminado. Compruebe también una categoría con su propia regla para confirmar que la comercialización existente permanece sin cambios.

Una regla específica de categoría tiene prioridad sobre la regla de categoría predeterminada. Solo se aplica una regla a cada categoría; las reglas no se apilan. Para ver el comportamiento de reserva, consulte [Regla de categoría predeterminada](https://experienceleague.adobe.com/es/docs/commerce/optimizer/merchandising/rules/overview#default-category-rule).

## Mostrar u ocultar columnas

1. En la esquina superior derecha, haga clic en **Mostrar/ocultar** ![Selector de columna](/help/assets/ccdm-shared/rules/btn-show-hide-columns.png) columnas.

1. En el menú, realice una de las acciones siguientes:

   - Para mostrar una columna oculta, haga clic en cualquier nombre de columna sin marca de verificación.
   - Para ocultar una columna visible, haga clic en cualquier nombre de columna con una marca de verificación.

## Filtrado de reglas por estado

1. Si la tienda tiene muchas reglas, puede filtrarlas por estado para acortar la lista. De forma predeterminada, la lista Reglas muestra todas las reglas.

1. Para enumerar sólo las reglas con una configuración de estado específica, establezca **Estado** en uno de los siguientes:

   - Todo
   - Activo
   - Inactivo
   - Programado
   - Borrador

   También puede filtrar por **Condiciones**, **Fecha de inicio**, **Fecha de finalización** y **Última actualización**.

## Ver detalles

El panel de detalles muestra el nombre de la regla, el estado, las condiciones y los eventos, la fecha de inicio y finalización, la descripción y la fecha de la última edición. Las reglas se pueden habilitar, editar y eliminar desde el panel de detalles.

1. En el área de trabajo *Reglas de comercialización*, busque la regla en la cuadrícula que desee ver y haga clic en el icono (![Selector de más](/help/assets/ccdm-shared/recommendations/btn-more.png)).

   Puede realizar cualquiera de las siguientes acciones desde el menú:

   - Editar regla
   - Eliminar regla
   - Activar/Desactivar regla

## Habilitar o deshabilitar una regla {#enable-disable-rule}

1. Busque la regla en el área de trabajo de *Reglas de comercialización*.
1. Abrir **Más** (...) y seleccione **Habilitar regla** o **Deshabilitar regla**. También puede usar el control **Enabled** en el panel de detalles.
1. Confirme el estado actualizado. Una regla habilitada con una fecha de inicio futura permanece programada hasta esa fecha.

Para una **regla de supresión de búsqueda**, al deshabilitar la regla se impide que esa regla bloquee consultas coincidentes sin eliminar sus condiciones. Otras reglas de supresión activas pueden seguir bloqueando esas consultas. Para cambiar las condiciones o fechas de la regla, selecciona **Editar**, revisa los cambios y haz clic en **Guardar y publicar**.

## Descripciones de columna

| Columna | Descripción |
|--- |--- |
| Nombre | Nombre de la regla. |
| Condiciones | Identifica el tipo de regla: **categoría predeterminada**, **categoría**, **búsqueda**, **predeterminada** (regla de búsqueda predeterminada) o **supresión** (regla de supresión de búsqueda). |
| Última actualización | La fecha en la que se actualizó la regla por última vez. |
| Fecha de inicio | La fecha de inicio de una regla programada. |
| Fecha de finalización | La fecha de finalización de una regla programada. |
| Estado | El estado codificado por colores indica el estado actual de la regla. Utilice el control Estado situado encima de la cuadrícula para filtrar las reglas por estado. Valores:<br />Todos los estados: muestra todas las reglas independientemente del estado.<br />Activo (azul): solo muestra las reglas activas.<br />Programado (naranja): solo muestra las reglas programadas.<br />Inactivo (gris): solo muestra las reglas inactivas. |

## Controles

| Control | Descripción |
|--- |--- |
| Añadir regla | Abre el [editor de reglas](add.md). |
| Vista de catálogo | Filtra la tabla a las reglas que se aplican a la vista de catálogo seleccionada. También establece el ámbito cuando [crea una regla](add.md). Opciones: *Todas las vistas* o una [vista de catálogo](https://experienceleague.adobe.com/es/docs/commerce/optimizer/setup/catalog-view) específica. Ver [vista de catálogo de Select](#select-catalog-view). |
| Estado | Filtra la lista de reglas por estado. Opciones: Todo, Activo, Inactivo, Programado |
| ![Selector de columna](/help/assets/ccdm-shared/rules/btn-show-hide-columns.png) | Especifica las columnas visibles en la cuadrícula. Opciones: Última actualización, Fecha de inicio, Fecha de finalización, Estado |
| Buscar | Busca una regla por nombre completo o coincidencia parcial. |
| ![Selector de más](/help/assets/ccdm-shared/recommendations/btn-more.png) | Muestra un menú de más acciones que se pueden aplicar a la regla seleccionada. Opciones: Editar, Ver detalles, Eliminar |

## Detalles de regla

| Campo | Descripción |
|--- |--- |
| Estado | El estado actual de la regla. |
| Condiciones | La consulta de búsqueda que describe las condiciones asociadas con la regla. |
| Fecha de inicio | La fecha en la que la regla entra en vigor, si está programada. |
| Fecha de finalización | La fecha en la que caduca la regla, si está programada. |
| Descripción | Breve descripción de la regla. |
| Última actualización | La fecha y la hora de la última actualización de la regla. |
| Habilitado | Control que cambia el estado de la regla. Opciones: Habilitado / Deshabilitado |

## Vista de catálogo de Select

El selector **[!UICONTROL Catalog view]** de la página Reglas de comercialización hace dos cosas:

1. **Filtra la tabla**: muestra solo las reglas (y sus detalles) que se aplican a la vista de catálogo seleccionada.
1. **Establece el ámbito de las nuevas reglas**: cuando [crea una regla](add.md), la vista de catálogo seleccionada se usa como ámbito de la regla. Las opciones son *Todas las vistas* o una [vista de catálogo](https://experienceleague.adobe.com/es/docs/commerce/optimizer/setup/catalog-view) específica.

   - **Todas las vistas** - La regla se aplica a todas las vistas del catálogo. El comportamiento de búsqueda y clasificación es el mismo en todas las tiendas que usan el catálogo.
   - **Vista de catálogo**: la regla se aplica solamente a la vista de catálogo seleccionada (por ejemplo, una tienda, región, concesionario o marca). Utilícelo cuando las distintas vistas de catálogo necesiten lógicas de comercialización diferentes.

Para obtener más información sobre cómo crear una regla y establecer su ámbito, consulte [Crear y administrar reglas](add.md).

### ¿Por qué crear una regla por vista de catálogo?

Cree reglas por vista de catálogo cuando diferentes tiendas, regiones o marcas necesiten un comportamiento diferente de búsqueda y clasificación. Ejemplos:

- **Redes de distribuidores o distribuidores**: cada distribuidor tiene su propia vista de catálogo; quiere diferentes productos anclados, ampliados o enterrados por distribuidor.
- **Varias regiones**: vistas de catálogo por separado para la UE, EE. UU. u otras regiones con reglas de comercialización específicas de la región.
- **Varias marcas**: cada marca tiene su propia vista de catálogo y usted desea reglas específicas de la marca (por ejemplo, diferentes productos promocionados o de clasificación predeterminada por cada marca).

Los datos de comportamiento que alimentan la [clasificación inteligente](add.md#intelligent-ranking) (como los más vistos, los más comprados y las tendencias) se calculan por vista de catálogo de forma predeterminada. Por lo tanto, las reglas que utilizan la clasificación inteligente reflejan el comportamiento del comprador en la vista de catálogo. Cuando su cuenta tiene un gran número de vistas de catálogo, el sistema puede acumular datos de comportamiento globalmente para mantener el rendimiento; en ese caso, la clasificación puede verse más afectada por las vistas de catálogo de alto tráfico, y la relevancia para las vistas de poco tráfico puede reducirse. Consulte [Límites y límites](https://experienceleague.adobe.com/es/docs/commerce/optimizer/boundaries-limits) para conocer los límites actuales.

### Configuración de una regla por vista de catálogo

1. En el área de trabajo *Reglas de comercialización*, use la lista desplegable **[!UICONTROL Catalog view]** para seleccionar la vista de catálogo donde se debe aplicar la regla.
1. Haga clic en **[!UICONTROL Create rule]**.

   La regla que cree se aplicará a la vista de catálogo seleccionada.
1. Genere la regla en el [editor de reglas](add.md).

   En el editor, defina las condiciones, los eventos y los detalles que se aplican al tipo de regla. Las reglas de supresión de búsqueda utilizan condiciones de consulta para bloquear los resultados solo en la vista de catálogo seleccionada. No cambian la visibilidad del producto a través de la navegación por categorías, páginas de comercialización, recomendaciones o direcciones URL directas del producto.

Una vez creada una regla, no se puede cambiar la vista de catálogo (ámbito). Para aplicar una lógica similar a otra vista de catálogo, cree una nueva regla y seleccione esa vista de catálogo antes de crear.

---
source-git-commit: ff83b664230fa36678279aca122f82b2dbbc7f2d
workflow-type: tm+mt
source-wordcount: '5284'
ht-degree: 0%
---
La creación de una regla requiere la selección de la vista de catálogo en la que se aplica la regla, la configuración de la descripción y el tipo de la regla (búsqueda, supresión de búsqueda, búsqueda predeterminada, categoría o categoría predeterminada), la definición de sus condiciones y clasificación cuando corresponda, la prueba de los resultados si hay una vista previa disponible y la publicación de la regla. Las reglas de supresión de búsqueda no muestran una previsualización.

## Crear una regla {#create-a-rule}

1. En el menú, vaya a _Reglas de comercialización_ > **Reglas de comercialización**.
1. (Opcional) Select muestra la vista de catálogo en la que se aplica la regla mediante la lista desplegable **Vista de catálogo**.
La regla que cree se vinculará a la vista seleccionada (o a todas las vistas de catálogo si está seleccionada la opción **Todas las vistas**). Consulte [Vista de catálogo de Select](workspace.md#select-catalog-view) para ver cómo funciona el ámbito de la vista de catálogo.

1. Haga clic en **[!UICONTROL Create rule]** para iniciar el editor de reglas.

   ![Crear regla](/help/assets/ccdm-shared/rules/create-rule.png){zoomable="yes"}

### Tipos de reglas

Cada tipo de regla tiene un icono de información en el editor con una breve explicación. Utilice el tipo que coincida con el lugar donde los compradores ven la lógica de comercialización:

| Tipo de regla | Finalidad |
| --- | --- |
| **Regla de búsqueda predeterminada** | Clasificación y comercialización predeterminadas para la búsqueda cuando no se aplica una regla de búsqueda más específica. Solo puede crear una de estas reglas; no puede contener condiciones. |
| **Regla de categoría predeterminada** | Aplica la clasificación y comercialización predeterminadas a todas las categorías sin una regla de categoría específica. Puede definir una única regla de categoría predeterminada. No se requiere ningún selector de categorías ni condiciones de consulta de búsqueda. |
| **Regla de categoría** | Aplica la comercialización y la clasificación a las categorías seleccionadas y controla el orden de los productos en esas páginas de categorías. Tiene prioridad sobre la regla de categoría predeterminada sin combinar las dos reglas. |
| **Regla de búsqueda** | Aplica la comercialización y la clasificación cuando los compradores ejecutan una búsqueda que coincide con las condiciones de consulta de la regla. |
| **Regla de supresión de búsqueda** | Evita que las consultas de búsqueda coincidentes devuelvan productos, por lo que la tienda muestra una página de resultados de búsqueda con cero productos. La visibilidad del producto a través de la navegación de categorías, páginas de comercialización, recomendaciones y direcciones URL directas del producto no se ve afectada. |

En la sección **Genere su regla**, define el nombre de la regla, la programación, el tipo de regla y cualquier condición y clasificación aplicables. Las reglas de supresión de búsqueda bloquean las consultas de coincidencia en lugar de clasificar los productos.

1. En el campo **[!UICONTROL Name]**, escriba un nombre para la regla. Todos los nombres de reglas deben ser únicos.
1. En el campo **[!UICONTROL Description]**, escriba una descripción para la regla.
1. En el campo **[!UICONTROL Date range]**, especifique la fecha o el intervalo de fechas en que desea que la regla esté activa.
1. En la sección **[!UICONTROL Rule type & conditions]**, seleccione [tipo de regla](#rule-types) que desee usar.

>[!BEGINTABS]

>[!TAB Regla de búsqueda]

Una regla de búsqueda aplica lógica de comercialización y clasificación cuando los compradores realizan una búsqueda que coincide con las condiciones definidas.

Las condiciones son los requisitos para almacenar en déclencheur un evento. Una regla puede tener hasta diez condiciones y 25 eventos. Una regla predeterminada no puede tener ninguna condición.

![Condición de regla de Select](/help/assets/ccdm-shared/rules/rule-set-condition.png){zoomable="yes"}

**Condición única**

1. En *Generar la regla*, seleccione la **condición** que se debe cumplir y siga las instrucciones para completar la instrucción.

   - La consulta de búsqueda contiene: introduzca la cadena de texto que debe estar en la consulta del comprador. La configuración Coincidencia determina el grado de coincidencia de la consulta del comprador con el catálogo. Opciones:<br /> Cualquiera: cualquier parte del texto de consulta del comprador puede coincidir con la condición.<br />Todo: toda la consulta del comprador debe coincidir con la condición.
   - La consulta de búsqueda es: introduzca una cadena de texto que coincida exactamente con la consulta del comprador. Por ejemplo: &quot;pantalones de yoga&quot;. Las reglas con `Search query is` y Coincidencia `All` solo pueden tener una condición.
   - La consulta de búsqueda comienza por: introduzca un carácter o cadena de texto que debe estar al principio de la consulta del comprador.
   - La consulta de búsqueda termina con: introduzca un carácter o cadena de texto que debe estar al final de la consulta del comprador.

   El panel *Probar la regla* muestra los resultados inmediatamente, numerados por prioridad. Puede usar el control deslizante *Resultados por fila* en la esquina superior derecha para cambiar el número de productos en cada fila.

1. Para probar otras consultas, cambia el texto de la consulta en el cuadro de búsqueda *Probar la regla* y pulsa **Devolver**.
Inicialmente, el panel de prueba procesa la consulta desde el cuadro de búsqueda Condiciones. Sin embargo, ahora está procesando la consulta desde el cuadro de consulta de prueba. El panel de prueba procesa solo una consulta a la vez.
1. Si te gusta el resultado, actualiza el texto en el cuadro de búsqueda *Condiciones*. A continuación, haga clic en cualquier lugar de la página para actualizar los resultados en el panel de pruebas.
1. De manera opcional, establezca [Clasificación inteligente](#intelligent-ranking), [Clasificación manual](#manual-ranking) o [Clasificación de atributos](#attribute-ranking) tal como se describe en las secciones siguientes. Los mismos controles se aplican a las páginas de categorías, con todas las diferencias.

**Varias condiciones**

1. Para generar una regla con varias condiciones, haga clic en **Agregar condición**.
Una regla puede tener hasta diez condiciones. El operador lógico que une dos condiciones se basa en la configuración actual de *Match*. De manera predeterminada, *Match* es `All` y el operador lógico es `AND`.

1. Select la segunda condición e introduzca el texto de consulta requerido.

1. Para cambiar la lógica de la regla, cambie la configuración **Match** para determinar en qué medida los criterios de búsqueda del comprador deben coincidir con la condición de consulta. Establezca **Match** en una de las siguientes opciones:

   - Cualquiera: (predeterminado) todos los operadores lógicos de la regla se establecen en `OR` y los resultados aparecen en el panel de prueba.
   - Todos: todos los operadores lógicos de la regla se establecen en `AND` y los resultados aparecen en el panel de prueba.

   El valor *Match* determina el operador lógico que se usa para unir varias condiciones. Si se cambia la configuración *Match*, se cambiarán todos los operadores lógicos de la regla. No es posible combinar `AND` y `OR` en la misma regla.

   En este ejemplo, en lugar de buscar &quot;pantalones de yoga&quot;, hay dos consultas independientes que buscan &quot;yoga&quot; o &quot;pantalones&quot;. Esta regla es menos específica y se activa con más frecuencia en la tienda que la otra regla.

1. Para agregar otra condición, haga clic en **Agregar condición** y repita el proceso.
1. De manera opcional, establezca [Clasificación inteligente](#intelligent-ranking), [Clasificación manual](#manual-ranking) o [Clasificación de atributos](#attribute-ranking) tal como se describe en las secciones siguientes. Los mismos controles se aplican a las páginas de categorías, con todas las diferencias.

>[!TAB Regla de supresión de búsqueda]

Una regla de supresión de búsqueda bloquea los resultados de las consultas que cumplen sus condiciones. No requiere acciones de clasificación a nivel de producto. Las consultas coincidentes no devuelven ningún producto y la tienda muestra una página de resultados de búsqueda sin ningún producto.

>[!NOTE]
>
>No se muestra una vista previa de las reglas de supresión de búsqueda. Revise las condiciones de la consulta antes de publicar y, a continuación, compruebe las búsquedas coincidentes y no coincidentes en la tienda después de que la regla se active.

1. En **[!UICONTROL Rule type & conditions]**, seleccione **regla de supresión de búsqueda**.
1. Select una condición de consulta e introduzca el texto que desea que coincida:

   | Condición | Cuando la consulta está bloqueada | Ejemplo |
   | --- | --- | --- |
   | **La consulta es** | Toda la consulta coincide con el texto especificado. | `restricted item` bloquea esa consulta exacta. |
   | **La consulta contiene** | La consulta incluye el texto especificado. | `restricted brand` bloques `buy restricted brand shoes`. |
   | **La consulta comienza con** | La consulta comienza con el texto especificado. | `restricted brand` bloques `restricted brand accessories`. |
   | **La consulta finaliza con** | La consulta finaliza con el texto especificado. | `restricted item` bloques `discount restricted item`. |

1. Complete [los pasos de programación y publicación](#schedule-publish-search-suppression).

Para ver el ámbito y las interacciones con otras reglas, consulte [Reglas de supresión de búsqueda](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/overview#search-suppression-rules).

>[!TAB Regla de categoría]

Las reglas de categoría controlan cómo se ordenan los productos en **páginas de categoría**. Combine **reglas de categoría** con **clasificación inteligente** y **acciones manuales** para revisar la detección, ejecutar promociones y alinear páginas de categoría con su estrategia.

**Categorías de Select**

En **Categorías**, seleccione una o más categorías para la regla. Las categorías seleccionadas aparecen debajo del control para que pueda confirmar el ámbito. Categorías de Select de cualquiera de las siguientes maneras:

- **Examine el árbol de categorías**: para cargar categorías secundarias inmediatas, expanda una categoría. Para ir a un nivel más profundo, expanda la categoría secundaria. El árbol carga un nivel a la vez.
- **Buscar por nombre de categoría**: escriba un nombre de categoría en el campo **Buscar y seleccionar categorías**. Los resultados de búsqueda incluyen nombres de categoría coincidentes de todo el catálogo, incluidas las categorías fuera de la rama expandida actualmente. La búsqueda no coincide con el texto de ruta de categoría.

Cuando varias categorías tengan nombres similares, utilice la ruta de acceso a la categoría mostrada con cada resultado (por ejemplo, `brakes/aurora`) para seleccionar la categoría correcta.

>[!NOTE]
>
>Al expandir una categoría, solo se cargan sus categorías secundarias para su exploración. No selecciona la categoría ni aplica la regla a sus subcategorías. Select una categoría para añadirla a la regla. Para aplicar la regla a las subcategorías de una categoría, use **Aplicar a las subcategorías** del menú de acción de la categoría, que se describe a continuación.

>[!TIP]
>
>Si una categoría secundaria no está visible, expanda su categoría principal para cargar el siguiente nivel. Si conoce el nombre de la categoría, utilice el campo de búsqueda en lugar de navegar por el árbol. Este comportamiento es útil para catálogos grandes, ya que los niveles de categoría se cargan bajo demanda.

1. En la lista de categorías seleccionadas, haga clic en los tres puntos junto a una categoría y seleccione:

   - **Eliminar**: elimina la categoría de la regla.
   - **Aplicar a subcategorías**: aplica la regla a subcategorías que aún no tienen definida una regla de comercialización activa.
   - **Vista previa**: muestra cómo aparece la página de la categoría en tu tienda.

1. De manera opcional, establezca [Clasificación inteligente](#intelligent-ranking), [Clasificación manual](#manual-ranking) o [Clasificación de atributos](#attribute-ranking) tal como se describe en las secciones siguientes. Los mismos controles se aplican a las reglas de búsqueda, con cualquier diferencia destacada.

   ![Menú de acción de categoría](/help/assets/ccdm-shared/rules/category-action-menu.png){zoomable="yes"}

>[!TAB Regla de categoría predeterminada]

Una regla de categoría predeterminada proporciona lógica de clasificación y comercialización para todas las categorías sin una regla de categoría específica. A diferencia de una regla específica de la categoría, no muestra un selector de categoría. No es necesario seleccionar una categoría raíz ni aplicar la regla a las subcategorías.

En **[!UICONTROL Rule type & conditions]**, seleccione **Regla de categoría predeterminada** y, a continuación, configure la lógica de clasificación y comercialización. Siga [Crear y administrar una regla de categoría predeterminada](#default-category-rule) para publicar y comprobar la regla.

Solo se aplica una regla por categoría. Una regla de categoría explícita reemplaza la regla de categoría predeterminada para esa categoría; sus acciones no se apilan con las acciones de la regla predeterminada.

>[!ENDTABS]

### Crear y administrar una regla de categoría predeterminada {#default-category-rule}

Use una sola **regla de categoría predeterminada** para establecer una estrategia de comercialización compartida sin mantener una regla para cada categoría. La información sobre herramientas del tipo de regla dice: &quot;Aplica una lógica de clasificación y comercialización global predeterminada a todas las categorías cuando no coincide ninguna regla de categoría más específica&quot;.

1. Abra **Reglas de comercialización** > **Reglas de comercialización**.
1. Select **Todas las vistas** o la **vista de catálogo** específica donde se debe aplicar la regla.
1. Haga clic en **[!UICONTROL Create rule]**.
1. Escriba un **Nombre** único y una **Descripción** que identifique la regla como la categoría predeterminada.
1. En **[!UICONTROL Rule type & conditions]**, seleccione **Regla de categoría predeterminada**.

   No se muestra ningún selector de categoría. La regla cubre automáticamente las categorías sin una regla de categoría específica; no se requiere selección de categoría raíz ni exportación.

1. Configure la lógica de clasificación y comercialización, como una estrategia de [clasificación inteligente](#intelligent-ranking) o acciones de [clasificación manual](#manual-ranking) para impulsar los productos en todas las categorías.
1. Establezca **Intervalo de fechas**, revise la configuración y haga clic en **Guardar y publicar**.
1. Una vez que la regla se active, compruebe una categoría sin una regla explícita y una categoría con su propia regla en la tienda. El primero utiliza la regla de categoría predeterminada; el segundo utiliza únicamente su regla específica de categoría. Espere hasta 15 minutos para que se actualicen los resultados en caché.

Por ejemplo, use la regla de categoría predeterminada para clasificar los productos por **Más visitados**, mientras que una categoría de temporada usa su propia regla para promocionar los productos de campaña. La categoría de temporada no recibe también la clasificación o las acciones de comercialización de la regla predeterminada.

Para actualizar la regla de categoría predeterminada, localícela en el área de trabajo y seleccione **Más** (...) > **Editar**. Cambie su clasificación, acciones de comercialización o detalles y, a continuación, haga clic en **Guardar y publicar**. Edite el valor predeterminado existente en lugar de crear otro. Las reglas específicas de categoría existentes y su comportamiento no se ven afectados.

### Crear y administrar reglas de supresión de búsqueda {#search-suppression-rules}

Utilice este flujo de trabajo para bloquear los términos de búsqueda sin cambiar la visibilidad del producto en ninguna otra parte de la tienda.

1. Abra **Reglas de comercialización** > **Reglas de comercialización**.
1. Select **Todas las vistas** o la **vista de catálogo** específica donde la restricción es necesaria.
1. Haga clic en **[!UICONTROL Create rule]**.
1. Escriba un **Nombre** único y una **Descripción** que explique la restricción.
1. En **[!UICONTROL Rule type & conditions]**, seleccione **regla de supresión de búsqueda**.
1. Configurar **La consulta es**, **La consulta contiene**, **La consulta comienza con** o **La consulta termina con**, como se describe en la ficha **Regla de supresión de búsqueda** anterior.
1. Complete [los pasos de programación y publicación](#schedule-publish-search-suppression).

#### Programar y publicar una regla de supresión de búsqueda {#schedule-publish-search-suppression}

1. En **[!UICONTROL Date range]**, establezca la fecha de inicio y, si es necesario, la fecha de finalización de la restricción. Utilice una fecha de inicio futura para programar la regla.
1. Revise las condiciones de la consulta.
1. Haga clic en **Guardar y publicar**.
1. Busque la regla en el área de trabajo de *Reglas de comercialización* y confirme su estado y fechas. Una regla programada surte efecto durante su intervalo de fechas configurado cuando está habilitada.
1. Una vez que la regla se active, confirme que la búsqueda de tienda coincidente muestre una página de resultados de búsqueda con cero productos. Los resultados de las consultas en caché pueden tardar hasta 15 minutos en actualizarse.

#### Editar una regla de supresión de búsqueda

1. En el área de trabajo *Reglas de comercialización*, busque la regla y abra **Más** (...) > **Editar**.
1. Actualice las condiciones, el nombre, la descripción o el intervalo de fechas de la consulta según sea necesario.
1. Revise las condiciones de consulta actualizadas.
1. Haga clic en **Guardar y publicar** para publicar los cambios.
1. Una vez que la regla actualizada se active, comprueba las búsquedas coincidentes y no coincidentes en la tienda. Los resultados de las consultas en caché pueden tardar hasta 15 minutos en actualizarse.

El ámbito de la vista de catálogo no se puede cambiar después de crearlo. Para aplicar la restricción a otro ámbito, cree una regla en esa vista de catálogo.

#### Habilitar o deshabilitar una regla de supresión de búsqueda

1. En el área de trabajo *Reglas de comercialización*, busque la regla y abra **Más** (...) menú.
1. Select **Deshabilite la regla** para detener la aplicación de la restricción de búsqueda o **Habilite la regla** para aplicarla según sus fechas configuradas.
1. Confirme el estado de la regla en el espacio de trabajo.

Al deshabilitar una regla se conserva su configuración. Para cambiar sus condiciones o programación, edite y publique la regla. Consulte [Workspace de reglas de comercialización](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/workspace) para obtener más información.

### Clasificación inteligente {#intelligent-ranking}

La clasificación inteligente ordena los productos mediante **señales de comportamiento** y, cuando corresponde, IA. Se aplica a **reglas de búsqueda**, **reglas de búsqueda predeterminadas**, **reglas de categoría** y **regla de categoría predeterminada** (páginas de categoría). Para las **búsquedas** del comprador, la clasificación también pesa **relevancia textual** para la consulta; las **páginas de categoría** no utilizan el texto de consulta de la misma manera: el editor se centra en estrategias de comportamiento.

Los propietarios de tiendas pueden definir estrategias como las siguientes. Las etiquetas exactas y las ventanas de tiempo coinciden con el editor de reglas y difieren ligeramente por tipo de regla.

![Clasificaciones inteligentes](/help/assets/ccdm-shared/rules/rule-intelligent-ranking.png){zoomable="yes"}

- **Más comprados** / **Más comprados**: Clasifica por frecuencia de compra por SKU en una ventana reciente (por ejemplo, los 7 días anteriores para contextos de búsqueda).
- **Más añadidos al carro**: se clasifica por actividad total de complemento al carro en una ventana reciente (por ejemplo, los 7 días anteriores para contextos de búsqueda).
- **Más visitados**: clasifica por vistas por SKU en una ventana reciente (por ejemplo, los 7 días anteriores para contextos de búsqueda).
- **Recomendado para usted**—Utiliza la señal `viewed-viewed`: los compradores que vieron este SKU también vieron otros SKU; admite pedidos personalizados en páginas de categoría donde estén disponibles.
- **Tendencia**: Enfatiza la popularidad reciente (para búsquedas, vistas de página de las últimas 72 horas para eventos en segundo plano y 24 horas para eventos en primer plano).
- **Ninguno**: para búsquedas y listados predeterminados, los productos se ordenan por **Relevancia**. Para **reglas de categoría**, utiliza el orden de comercialización predeterminado para la categoría cuando no elige otra estrategia inteligente.

Select define la estrategia para la regla. El panel **[!UICONTROL Test your rule]** muestra los resultados esperados para las reglas orientadas a la búsqueda; **reglas de categoría** utilizan la vista previa de categoría.

#### Señales de comportamiento para productos y variantes configurables {#behavioral-signals-variants}

La clasificación inteligente recopila señales de comportamiento contra el producto específico con el que interactúa un comprador. Para un producto configurable, esto significa que las señales se registran en el nivel **variante** (producto simple), no contra el elemento principal configurable.

Al clasificar un producto configurable, la clasificación inteligente agrega las señales de comportamiento recopiladas de todas sus variantes y las desplaza hasta el elemento principal configurable. La puntuación de clasificación de un producto configurable refleja las señales combinadas de cada variante.

Esta agregación se produce dentro del ámbito de la categoría que se está explorando. Una variante solo contribuye con sus señales de comportamiento a la puntuación de clasificación del elemento principal configurable para las categorías a las que está asignada esa **variante**. Si falta una variante en una categoría, sus señales no se contabilizan en la clasificación del elemento principal en esa categoría, incluso cuando el elemento principal configurable en sí mismo está asignado allí.

**Práctica recomendada:** Revisar asignaciones de categoría para todas las variantes de producto. Confirme que cada variante se asigna a cada categoría en la que influye en la clasificación.

**Ejemplo:**

Un comerciante organiza un catálogo en subcategorías según el tamaño, como **200g** y **500g**. Un producto configurable tiene dos variantes, una para cada tamaño. Si solo se asigna la variante 200g a la categoría 200g, las compras y vistas de la variante 500g no contribuyen a la puntuación de clasificación del producto configurable en esa página. Este comportamiento es cierto incluso si la variante 500g se vende bien en otros lugares. El producto configurable puede clasificarse por debajo de lo esperado o ser incoherente con el rendimiento de ventas real en la página de categoría 200g. Asignar ambas variantes a sus respectivas categorías resuelve la discrepancia.

#### Aumento de clasificación inteligente {#intelligent-ranking-boost}

Para **Recomendado para ti**, **Más visitado**, **Más comprado**, **Más añadido al carro** y **Tendencia**, el editor muestra **[!UICONTROL Intelligent Ranking Boost]** (el factor de ampliación). No se usa al seleccionar **Ninguno**.

Use este control para equilibrar la influencia de las **señales de comportamiento** en el orden en relación con la **relevancia textual** en la búsqueda y en relación con otras señales de clasificación en las **páginas de categoría** y **listados predeterminados**. El aumento está disponible para **reglas de búsqueda**, **regla de todos los productos** y **reglas de categoría**; cada regla almacena su propio valor.

| Comportamiento | Detalle |
| --- | --- |
| Predeterminado | `50`. |
| Intervalo | Desde `1` (influencia de comportamiento más suave) hasta `1000` (influencia más fuerte). |
| Ámbito | Solo se aplica a consultas o listados a los que se dirige la regla. Otras reglas conservan sus propios valores de ampliación. |
| Vista previa | La previsualización de regla utiliza el mismo aumento que los resultados en directo para esa regla. |
| Indexación | Aplicado a las **consultas**; no necesita una resincronización del catálogo ni una reindexación completa solamente porque ha cambiado esta configuración. |

**Cuándo aumentar o disminuir el aumento**

- **Aumente** el impulso cuando estrategias como **Más visitados** deberían aparecer SKU de alta participación de forma más agresiva para consultas ambiguas o amplias, sin tener que fijar manualmente cada ranura.
- **Reduzca** el aumento cuando desee que la calidad de coincidencia textual impulse la lista de forma más estricta y que los datos de comportamiento solo reduzcan ligeramente el orden.

**Cuándo usar la clasificación manual en su lugar**

Use **pin**, **boost** o **bury** para colocar los productos en posiciones exactas o garantizar la visibilidad, independientemente de las señales de todo el catálogo. **[!UICONTROL Intelligent Ranking Boost]** ajusta un peso de comportamiento **global** para esa regla, pero no reemplaza el control de nivel SKU.

>[!NOTE]
>
> Un **[!UICONTROL Intelligent Ranking Boost]** alto puede pesar más que un **aumento manual** en el mismo producto. Si un SKU potenciado se ubica por debajo de lo esperado en la vista previa de la regla o en la tienda, baja **[!UICONTROL Intelligent Ranking Boost]** o **fija** el producto a una posición específica. Cualquier cambio hace que el producto clasificado manualmente pase a ocupar un puesto superior en el listado.

#### Funcionamiento de la puntuación de clasificación inteligente (búsqueda)

Para **resultados de búsqueda** (y la consulta de prueba en el editor de reglas), la clasificación inteligente determina el orden final del producto combinando dos factores clave: **relevancia textual** y **señales de comportamiento**. Comprender cómo interactúan estos factores le ayuda a establecer expectativas realistas en los resultados de búsqueda.

**Componentes de puntuación:**

- **Relevancia textual**: El factor dominante en la puntuación. Esto mide en qué medida coinciden el nombre, la descripción y los atributos de un producto con la consulta de búsqueda. La puntuación de relevancia del texto es ilimitada (no tiene un límite superior específico) y factores como estos influyen en ella:

  - Frecuencia de aparición de palabras coincidentes.
  - Longitud (en palabras) de los nombres y descripciones de los productos.

- **Señales de comportamiento**: un aumento limitado aplicado sobre la puntuación de relevancia de texto. Al seleccionar una estrategia de clasificación inteligente como &quot;Más visitados&quot; o &quot;Más comprados&quot;, los productos con señales de comportamiento más altas reciben un peso relativo mayor. La intensidad de ese peso está controlada por **[!UICONTROL Intelligent Ranking Boost]** (consulte [Aumento de clasificación inteligente](#intelligent-ranking-boost)). El impulso sigue estando limitado, pero puede aumentar el desplazamiento del orden.

**Es posible que el producto más visitado no aparezca primero:**

La relevancia textual a menudo domina la clasificación porque su puntuación es ilimitada, mientras que el modelo de impulso limita la influencia conductual. Los productos con coincidencias de texto muy sólidas aún pueden superar a las SKU con mayor participación a menos que suba **[!UICONTROL Intelligent Ranking Boost]** para esa regla. Incluso con valores de ampliación más altos, es posible que un espacio de relevancia de texto extremo no invierta completamente la lista; la calidad de coincidencia de texto sigue siendo un controlador principal. Confirme siempre en **[!UICONTROL Test your rule]** las consultas que le interesen.

**Ejemplo:**

Un comerciante usa la estrategia de clasificación inteligente &quot;Más vistos&quot; y busca **vela**. Se espera que el SKU del producto YAN-K-E-512 aparezca en la parte superior de los resultados porque tiene el recuento de vistas más alto. Sin embargo, otros productos tienen una clasificación más alta:

- **Vela de Texas** (primera posición): tiene un nombre de producto más corto y limpio que crea una puntuación de relevancia de texto alta. Aunque tiene menos vistas que **YAN-K-E-512**, su coincidencia de texto superior supera el impulso de comportamiento.

- **YAN-K-E-512** (posición inferior): a pesar de tener el percentil de vista más alto en los datos de comportamiento &quot;Más visitados&quot;, su nombre complejo basado en SKU genera una puntuación de relevancia de texto más baja. En el valor predeterminado **[!UICONTROL Intelligent Ranking Boost]** (`50`), es posible que la influencia de comportamiento no sea suficiente para superar ese espacio de texto. Si aumenta el aumento, se puede aumentar **YAN-K-E-512** entre los productos que ya coinciden con la consulta. **YAN-K-E-512** también debe coincidir con la consulta: al menos un atributo que se pueda buscar para ese SKU debe incluir **candle** o no aparecerá en los resultados y no se aplicará el aumento.

**Ejemplo (consulta amplia):**

Para una consulta como **wood**, varios productos pueden compartir una relevancia textual similar mientras que los recuentos de vistas son diferentes. Con **Más visitados** seleccionados, al aumentar **[!UICONTROL Intelligent Ranking Boost]** es más probable que el SKU relevante históricamente más visitado aparezca por encima de coincidencias más ligeras. Reducir el impulso mantiene los resultados más cerca del orden textual puro.

Para mejorar la búsqueda de productos mediante reglas, consulte [reglas de búsqueda](best-practice.md#tips-to-optimize-search-rules).

#### Advertencias

- Los apóstrofos y las citas en las consultas pueden llevar a algunos problemas menores con clasificación y relevancia en algunos idiomas.
- Si los resultados de clasificación inteligente no se correlacionan con las ventas reales o el rendimiento de visualización, confirme que todas las variantes de producto relevantes se asignan a la categoría que se está revisando. Las asignaciones de categoría de variante que faltan son una causa común y fácilmente ignorada de comportamiento de clasificación inesperado. Vea [Señales de comportamiento para productos y variantes configurables](#behavioral-signals-variants).
- Para garantizar que la clasificación inteligente funcione correctamente en **search**, asegúrate de que **Search Weight** para cualquier atributo que se use para la búsqueda o el filtrado (facetas) sea `5` o menos. (Esta guía se aplica a la indexación de búsqueda, no a los flujos de comercialización solo de categoría).

Para obtener información acerca de cómo establecer pesos de búsqueda:

- Para todas las implementaciones de Adobe Commerce, consulte [Resultados de búsqueda](https://experienceleague.adobe.com/en/docs/commerce-admin/catalog/catalog/search/search-results) en la _Guía de administración de catálogos_.
- Para implementaciones independientes de Adobe Commerce Optimizer, consulte la [API de REST de metadatos](https://developer.adobe.com/commerce/services/reference/rest/#operation/createProductMetadata) en la _Guía para desarrolladores de servicios de comercialización_.

### Clasificación manual {#manual-ranking}

**La clasificación manual** eventos ajusta el orden del producto para **resultados de búsqueda** (cuando se cumplen las condiciones de la regla), para **listados de productos predeterminados** y para **listados de páginas de categorías**. Una sola regla puede tener hasta 25 eventos.

- **[!UICONTROL Boost]**: mueve un SKU a una posición superior en el anuncio.
- **[!UICONTROL Bury]**: mueve un SKU a una posición inferior en el anuncio.
- **[!UICONTROL Pin a product]**: corrige un SKU en la posición seleccionada del anuncio.
- **[!UICONTROL Hide a product]**: excluye un SKU de los resultados (orientado a la búsqueda; confirme el comportamiento de las reglas de categoría en el editor).

La forma más sencilla de anclar un producto es arrastrando y soltando.

1. Haga clic y arrastre un producto en el panel Prueba. Arrástrela y suéltela en la posición deseada. Los campos Producto y Posición se rellenan automáticamente en el panel Eventos.

   Haga clic en el icono de anclaje para anclar un producto a su ubicación actual. Utilice el menú contextual de los tres puntos para &quot;Anclar al principio&quot; o &quot;Anclar al final&quot;.

>[!NOTE]
>
>**Reglas de búsqueda**: solo puede anclar productos que aparezcan en los resultados de búsqueda para las condiciones de consulta y regla configuradas. Los productos deben estar indexados, ser visibles, estar en stock y cumplir todos los filtros de regla para poder anclarlos. Si un producto no aparece en la vista previa o en los resultados de la regla, el anclaje no tiene ningún efecto.
>
>**Orden predeterminado**: las posiciones manuales se aplican cuando el comprador usa la ordenación predeterminada: **Ordenar por: Más relevante** para la búsqueda o **relevancia** / **posición** para los listados de categoría. Si el comprador cambia de orden, por ejemplo, por nombre, comportamiento anclado, aumentado, enterrado u oculto, puede que ya no coincida con la vista previa.

O los eventos se pueden configurar manualmente:

1. En *Eventos*, elija el **Evento** que se llevará a cabo cuando se cumplan las condiciones asociadas.

   Por ejemplo, elija **[!UICONTROL Hide a product]**. A continuación, introduzca la frase que coincida con parte o el nombre completo o SKU del producto que desea ocultar.

1. Para varios eventos, elija cualquier otro evento que desee almacenar en déclencheur cuando se cumplan las condiciones.

Cuando **[!UICONTROL Hide a product]** está configurado en la **regla de búsqueda predeterminada**, los productos excluidos también se eliminan de **sugerencias de búsqueda y autocompletar**. Para bloquear una consulta completa en lugar de los productos seleccionados, usa una [regla de supresión de búsqueda](#search-suppression-rules).

### Clasificación de atributos {#attribute-ranking}

>[!AVAILABILITY]
>
>Esta característica está en [beta](https://experienceleague.adobe.com/en/docs/commerce-operations/release/beta#attribute-ranking-public-beta).

**La clasificación de atributos** aplica automáticamente una acción **[!UICONTROL Boost]**, **[!UICONTROL Bury]** o **[!UICONTROL Hide]** a cada producto que coincide con una o más condiciones de atributo, sin que sea necesario seleccionar SKU individuales. La clasificación de atributos aparece en el editor de reglas junto con [Clasificación inteligente](#intelligent-ranking) y [Clasificación manual](#manual-ranking), y está disponible para la regla de **Todos los productos**, **reglas de búsqueda** y **reglas de categoría**. Utilícelo para escalar la comercialización en catálogos grandes, por ejemplo, impulsando cada producto de una marca determinada o enterrando cada producto en un color discontinuado.

![Clasificación de atributos](/help/assets/ccdm-shared/rules/attribute-rank-rule.png){zoomable="yes"}

1. En el editor de reglas, expanda **[!UICONTROL Attribute ranking]**.
1. Haga clic en **[!UICONTROL Add attribute]** para agregar una condición de atributo.
1. En el menú desplegable situado en la parte superior de la condición, seleccione la acción que se aplicará a los productos que coincidan: **[!UICONTROL Boost]**, **[!UICONTROL Bury]** o **[!UICONTROL Hide]**.
1. En **[!UICONTROL Attribute]**, seleccione el atributo de producto que coincida, como **Marca**, **Categoría**, **País**, **Fabricante** o **Modelo**. Solo están disponibles los atributos filtrables basados en texto.
1. En **[!UICONTROL Value]**, escriba un valor y presione **Devolver** para agregarlo. Para agregar más valores, repita el proceso. Cada valor aparece como una etiqueta extraíble en **[!UICONTROL Selected values]**. Un producto coincide con la condición si tiene cualquiera de los valores enumerados.

   >[!NOTE]
   >
   >El campo **[!UICONTROL Value]** acepta texto libre y distingue entre mayúsculas y minúsculas. Después de agregar un valor, compruebe el panel de prueba para confirmar que coincide con los productos esperados.

1. Para establecer la fuerza con la que la acción mueve los productos coincidentes, arrastre el control deslizante **[!UICONTROL Boost strength]** para **[!UICONTROL Boost]** y **[!UICONTROL Bury]**.
1. Para agregar otra condición, haga clic en **[!UICONTROL Add attribute]** y repita los pasos anteriores.

El anclaje no está disponible en la clasificación de atributos, ya que el anclaje asigna un producto a una posición exacta, mientras que una condición de atributo puede coincidir con muchos productos a la vez. Para fijar un producto específico, usa [la clasificación manual](#manual-ranking) directamente en ese SKU.

Las condiciones de clasificación de atributos también se denominan **Eventos de comercialización basados en atributos**. Los productos excluidos por una acción **[!UICONTROL Hide]** en la **regla de búsqueda predeterminada** también se excluyen de las **sugerencias de búsqueda y autocompletar**, al igual que las exclusiones manuales en esa regla. Estas exclusiones de nivel de producto difieren de la [supresión de búsqueda](#search-suppression-rules), que bloquea todos los resultados de una consulta coincidente.

#### Interacción de la clasificación de atributos con la clasificación inteligente

Cuando una regla combina una estrategia de clasificación inteligente con una o más condiciones de atributo, la acción de atributo tiene prioridad para cualquier producto que coincida. La clasificación inteligente sigue encargando el resto de los productos sin coincidencias.

#### Cuando las condiciones de atributo entran en conflicto entre sí

Un solo producto puede coincidir con más de una condición de atributo, ya sea dentro de la misma regla o entre reglas diferentes. Cuando las condiciones de coincidencia especifican acciones conflictivas para el mismo producto, **[!UICONTROL Hide]** tiene prioridad sobre **[!UICONTROL Boost]** y **[!UICONTROL Bury]**.

Por ejemplo, una condición aumenta todos los productos con `season = Christmas` y otra oculta todos los productos con `brand = Nike`. Un producto con `season = Christmas` y `brand = Nike` está oculto, porque **[!UICONTROL Hide]** tiene prioridad sobre **[!UICONTROL Boost]**.

#### Límites

Una sola regla puede tener hasta 25 condiciones de atributo, el mismo límite que los eventos de clasificación manuales.

### Finalización de la regla {#finalizing-the-rule}

Para las reglas de supresión de búsqueda, sigue [Programar y publicar una regla de supresión de búsqueda](#schedule-publish-search-suppression) en su lugar. Estas reglas no muestran una previsualización.

Para la regla de categoría predeterminada, siga [Crear y administrar una regla de categoría predeterminada](#default-category-rule), incluida la verificación en páginas de categoría con y sin una regla específica.

1. Examine los resultados de la regla en el panel de prueba.
1. Si la regla tiene varias consultas, pruebe cada una de ellas que pueda verse afectada por la regla.
1. Una vez finalizado, haga clic en **Guardar y publicar**.

   La regla se agrega a la lista del área de trabajo *Reglas*.

1. Aunque las reglas activas entran en vigor inmediatamente, es posible que tenga que esperar hasta 15 minutos para que se actualicen los resultados de la consulta en caché en la tienda.

>[!NOTE]
>
>Las reglas de clasificación y los productos clasificados manualmente se aplican a los resultados de **search** cuando se selecciona el criterio de ordenación predeterminado, &quot;Ordenar por: Más relevante&quot;. Si un comprador cambia el criterio de ordenación a algo como ordenar por nombre, las reglas de clasificación y las clasificaciones manuales ya no están en vigor. Este comportamiento de clasificación no permite que una consulta bloqueada omita la supresión de la búsqueda. Para los anuncios de **category**, el comportamiento de ordenación predeterminada se describe en [Clasificación manual](#manual-ranking).

## Editar, ver y eliminar reglas {#edit-view-and-delete-rules}

Para actualizar las propiedades de las reglas existentes, siga estas instrucciones. No se puede cambiar la vista de catálogo (ámbito) de una regla una vez creada; el ámbito se establece al crear la regla. Ver [vista de catálogo de Select](https://experienceleague.adobe.com/en/docs/commerce/optimizer/merchandising/rules/workspace#select-catalog-view).

### Editar regla

1. En el área de trabajo *Reglas de comercialización*, busque la regla en la cuadrícula que desea editar y haga clic en **Más** (...) opciones.
1. Haga clic en **Editar** para acceder al editor de reglas.
1. Actualice las condiciones, los operadores y los eventos según corresponda al tipo de regla. Las reglas de supresión de búsqueda utilizan condiciones de consulta en lugar de eventos de clasificación.
1. Actualice los campos Nombre, Fecha de inicio y finalización y Descripción según sea necesario. Todos los nombres de reglas deben ser únicos.
1. Prueba de la regla si hay una previsualización disponible. Para las reglas de supresión de búsqueda, revise las condiciones de consulta en su lugar y verifique las búsquedas de tienda una vez que la regla actualizada se haya activado.
1. Publique los cambios.
La regla se agrega a la lista del área de trabajo *Reglas*. Aunque las reglas activas entran en vigor inmediatamente, los resultados de las consultas en caché de la tienda pueden tardar hasta 15 minutos en actualizarse.

### Ver detalles

Esta opción proporciona una forma rápida de ver todos los parámetros de regla mientras se mantiene en la tabla *Rules*.

1. En el área de trabajo *Reglas de comercialización*, busque la regla en la cuadrícula que desea editar y haga clic en **Más** (...) opciones.
1. Haga clic en **Ver detalles** para ver los parámetros de la regla.
1. Elija **Editar** o **Eliminar**, o haga clic en la X para cerrar el panel.

### Eliminar regla

1. En el área de trabajo *Reglas*, busque la regla en la cuadrícula que desea editar y haga clic en **Más** (...) opciones.
1. Haga clic en **Eliminar**.

## Descripciones de campos {#field-descriptions}

### Condiciones (si)

| Condición | Descripción |
| --- | --- |
| La consulta de búsqueda contiene | Un carácter o cadena de texto que se incluye en la consulta del comprador. La consulta del comprador debe coincidir con un solo carácter para cumplir esta condición. |
| La consulta de búsqueda es | Carácter o cadena de texto que coincide exactamente con la consulta del comprador. Las consultas complejas con varias condiciones no se pueden crear cuando se utiliza esta condición. |
| La consulta de búsqueda comienza con | La consulta del comprador comienza con este carácter o cadena de texto. |
| La consulta de búsqueda termina con | La consulta del comprador termina con este carácter o cadena de texto. |

### Operadores lógicos

| Operador | Descripción |
| --- | --- |
| O | (Predeterminado) El operador lógico `OR` compara dos condiciones y cumple los requisitos para almacenar en déclencheur un evento si al menos una condición es verdadera. |
| Y | El operador lógico `AND` compara dos condiciones y cumple los requisitos para almacenar en déclencheur un evento si ambas condiciones son verdaderas. |

### Operadores de coincidencia

| Operador | Descripción |
| --- | --- |
| Cualquiera | Cambia todos los operadores lógicos de la regla a `OR` y devuelve el conjunto de productos coincidentes. |
| Todo | Cambia todos los operadores lógicos de la regla a `AND` y devuelve el conjunto de productos coincidentes. |

### Eventos de clasificación manual

| Evento | Descripción |
| --- | --- |
| [!UICONTROL Boost] | Sube un SKU o un rango de SKU en el anuncio (búsqueda o categoría). Cada uno está marcado con un distintivo de vista previa &quot;potenciado&quot; en los resultados de la prueba. |
| [!UICONTROL Bury] | Mueve un SKU o un rango de SKU a una posición inferior del anuncio. Cada una está marcada con un distintivo de vista previa &quot;enterrado&quot; en los resultados de la prueba. |
| [!UICONTROL Pin a product] | Adjunta un único SKU a una posición específica del anuncio. El producto está marcado con un distintivo de vista previa &quot;anclado&quot; en los resultados de la prueba. |
| [!UICONTROL Hide a product] | Excluye un SKU o un rango de SKU de los resultados (orientado a la búsqueda; confirme las reglas de categoría en el editor). |

### Condiciones de clasificación de atributos

| Campo | Descripción |
| --- | --- |
| Acción | La acción se aplicó a todos los productos que coinciden con la condición: **[!UICONTROL Boost]**, **[!UICONTROL Bury]** o **[!UICONTROL Hide]**. |
| [!UICONTROL Attribute] | El atributo de producto filtrable y basado en texto identifica los destinos de condición, como **Marca**, **Categoría**, **País**, **Fabricante** o **Modelo**. |
| [!UICONTROL Value] | Uno o más valores de atributo que un producto debe tener para coincidir con la condición. Escriba un valor y pulse Intro para añadirlo como etiqueta; un producto coincide si tiene alguno de los valores enumerados. |
| [!UICONTROL Boost strength] | Para **[!UICONTROL Boost]** y **[!UICONTROL Bury]**, un control deslizante que controla la intensidad con la que la acción mueve los productos coincidentes. Se muestra solo para **[!UICONTROL Boost]** y **[!UICONTROL Bury]**, no para **[!UICONTROL Hide]**. |

### Controles inteligentes de clasificación

| Campo | Descripción |
| --- | --- |
| [!UICONTROL Intelligent Ranking Boost] | Cuando se selecciona una estrategia inteligente distinta de **None**, esta opción controla la fuerza con que las señales de comportamiento influyen en la clasificación de esa regla. Predeterminado `50`; intervalo permitido `1`-`1000`. Se aplica en el momento de la consulta; la previsualización de regla coincide con el comportamiento en directo de la regla configurada. |

### Detalles

| Campo | Descripción |
| --- | --- |
| Nombre | Nombre de la regla. Los nombres de las reglas deben ser únicos. |
| Tipo de regla | **Regla de búsqueda predeterminada**, **Regla de categoría predeterminada** (categorías sin una regla específica), **Regla de búsqueda** (condiciones de búsqueda específicas), **Regla de supresión de búsqueda** (bloques que coinciden con las consultas) o **Regla de categoría** (páginas de categoría seleccionadas), seleccionadas en **Tipo de regla y condiciones**. |
| Fecha de inicio | La fecha de inicio de la regla, si está programada. |
| Fecha de finalización | La fecha de finalización de la regla, si está programada. |
| Descripción | Breve descripción de la regla. |

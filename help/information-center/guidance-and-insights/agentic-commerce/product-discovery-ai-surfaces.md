---
title: Descubrimiento de productos en superficies de IA
description: Descubra cómo los datos de productos de Adobe Commerce y el contenido centrado en el comprador ayudan a los sistemas de IA a descubrir, comprender y recomendar productos que coinciden con la intención del comprador.
role: Admin, Developer, Leader, User
product_v2:
  - id: eadea719-cf89-469b-a6fd-a236a7138047
    internal-label: Commerce
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
  - id: ff6a42d2-313e-452e-93a6-792e4fad9ff8
    internal-label: Developer
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
topic_v2:
  - id: bbbea26f-9621-49eb-9ab8-e06fb3bbce8c
    internal-label: Artificial intelligence
  - id: b4dd41a7-ccf8-4e9d-918e-acaab534a307
    internal-label: Data quality
  - id: cdd65e7e-8839-44a2-bc21-0e03623b5dd1
    internal-label: Optimization
  - id: e1e0219c-f879-479f-8427-888ed2a6e9c2
    internal-label: Insights
source-git-commit: 3d590bd443912e9986d5df3f89f8a25d969335de
workflow-type: tm+mt
source-wordcount: '2241'
ht-degree: 0%
---

# Descubrimiento de productos en superficies de IA

![Los hechos del catálogo de productos y las narrativas centradas en los compradores conectan el enriquecimiento de PDP y el enriquecimiento del catálogo con el descubrimiento asistido por IA](../../assets/guidance-and-insights/agentic-commerce-product-discovery-hero.svg "Descubrimiento de productos en superficies de IA"){width="800"}

<table style="table-layout:auto">
<tr style="border: 0;">
   <td valign="middle" style="vertical-align: middle;"><img alt="Retrato de Alex Jose" src="../../assets/guidance-and-insights/alex-jose-profile-pic.png" width="96"><br><strong>Alex Jose</strong><br><em>Responsable de producto sénior</em></td>
</tr>
</table>

## Convierta los datos del catálogo de productos en un recurso estratégico para la detección de IA y la adquisición de clientes

Imagina a un comprador buscando un sofá nuevo. En lugar de visitar varios sitios web de muebles, navegar por categorías y comparar especificaciones de productos, le preguntan a un asistente de IA:

>[!BEGINSHADEBOX]

&quot;Necesito un sofá cómodo y resistente a las manchas para un pequeño apartamento que pueda soportar dos perros, cueste menos de 1.500 dólares y esté disponible en gris claro&quot;.

>[!ENDSHADEBOX]

En cuestión de segundos, el comprador recibe un conjunto revisado de recomendaciones de productos.

Es posible que el catálogo contenga exactamente lo que necesita este comprador. Pero si el asistente de IA no accede a las características del producto o no comprende cómo satisfacen las necesidades del comprador, es posible que el producto nunca entre en el conjunto de consideraciones.

La oportunidad de influir en una decisión de compra se puede perder incluso antes de que el comprador visite su tienda.

La investigación de Adobe [octubre de 2026](https://business.adobe.com/es/blog/ai-traffic-higher-revenue-per-visit-retail-holiday) muestra que el tráfico referido por IA a sitios web de minoristas de EE. UU. creció un 71 % año tras año en septiembre de 2026. Estas visitas generaron un 83 % más de ingresos por visita que el tráfico de fuentes distintas de AI.

Para las empresas de comercio, esto representa más que una fuente emergente de tráfico. Presenta un nuevo entorno competitivo en el que la capacidad de los sistemas de IA para descubrir, comprender y recomendar productos cobra cada vez más importancia para la adquisición de clientes.

## Los compradores describen los problemas. IA descubre productos

El descubrimiento tradicional de productos suele requerir que los compradores traduzcan sus necesidades a la terminología del producto. Identifican una categoría, buscan palabras clave, aplican filtros y evalúan productos individuales.

La IA conversacional cambia esta dinámica. Los compradores pueden describir el resultado deseado, las circunstancias personales, las preferencias y las restricciones sin saber necesariamente qué productos o especificaciones técnicas los abordan.

![Una infografía de comparación de dos columnas contrasta el descubrimiento tradicional de productos basado en palabras clave con el descubrimiento impulsado por IA para zapatos impermeables. Los paneles azul y naranja muestran una comparación manual del producto en comparación con un filtro de asistente de IA para impermeabilización, idoneidad de la pista, soporte para el tobillo y un precio inferior a 150 $, con un titular inferior que señala la creciente responsabilidad por la idoneidad del producto.](../../assets/guidance-and-insights/agentic-commerce-keyword-vs-intent-discovery.png){width="800" zoomable="yes"}

*Figura 1. De la búsqueda de palabras clave a la detección por intención.*

Considere cómo se manifiesta esto en las diferentes industrias:

- Cada consulta combina varias dimensiones de intención: requisitos funcionales, uso previsto, condiciones ambientales, preferencias personales y restricciones comerciales.
- El comprador ya no necesita comprender el catálogo de productos para descubrir el producto adecuado. En su lugar, el asistente de IA debe comprender el catálogo de productos para servir al comprador.

Esto cambia una parte significativa de la evaluación del producto del comprador al asistente de IA.

## Descubrimiento de productos sin marca: ampliación de su audiencia direccionable

Una de las oportunidades comerciales más significativas en el descubrimiento de productos impulsados por IA reside en consultas sin marca.

Cuando un comprador busca una marca o un producto específico, ya ha establecido cierto nivel de reconocimiento. Cuando describen un problema sin especificar una marca, el conjunto de consideraciones permanece abierto.

Tenga en cuenta estas dos consultas:

- Marca: &quot;¿Qué sofá de la marca A es mejor para los dueños de mascotas?&quot;
- Sin marca: &quot;¿Cuál es el mejor sofá modular para una casa con dos perros grandes?&quot;

La segunda consulta crea una oportunidad para las marcas de las que el comprador puede no haber oído hablar nunca.

![La infografía compara el descubrimiento de marcas (azul) con el descubrimiento sin marcas (melocotón) para mostrar cómo las búsquedas en sofás amplios pueden ayudar a los compradores a encontrar opciones más allá de marcas familiares. Las flechas trazan cada ruta: las búsquedas de la marca A muestran tres sofás con un precio de entre 1.299 y 1.699 dólares, mientras que una consulta de sofá modular para un hogar con dos grandes superficies de perros admite mascotas con opciones de varias marcas, con un precio de entre 1.399 y 1.599 dólares.](../../assets/guidance-and-insights/agentic-commerce-branded-vs-unbranded-discovery.png){width="800" zoomable="yes"}

*Figura 2. Descubrimiento de marca frente a descubrimiento sin marca.*

Para las marcas emergentes, esto crea oportunidades para competir más allá del reconocimiento de marca establecido. Para las empresas establecidas, crea oportunidades para llegar a nuevos segmentos de clientes e introducir productos existentes en escenarios de compra a los que tradicionalmente no se han dirigido.

Un fabricante que vende equipos comerciales duraderos, por ejemplo, podría llegar a ser relevante para un propietario de una pequeña empresa que entiende sus requisitos operativos pero no está familiarizado con los fabricantes que sirven a ese mercado.

Las características del producto y su relevancia para la intención del comprador se convierten en importantes diferenciadores competitivos.

Sin embargo, para concretar esta oportunidad es necesario abordar dos brechas fundamentales en la forma en que se comunica la información del producto a la IA.

## Dos desafíos que limitan el descubrimiento de productos en superficies de IA

### La información del producto es visible para los compradores, pero no necesariamente para la IA

Las empresas de Commerce invierten mucho en crear experiencias de tienda interactivas y enriquecidas. Las páginas de detalles del producto suelen contener información extensa distribuida entre selectores de variantes, secciones ampliables, guías de tamaño, herramientas de configuración, ventanas emergentes y recursos vinculados.

Estas experiencias funcionan bien para los compradores humanos. Sin embargo, es posible que los rastreadores de IA no interactúen con estos componentes ni recuperen información cargada dinámicamente del mismo modo.

Considere un horno de convección comercial configurable.

Su página de detalles del producto contiene información sobre configuraciones eléctricas, tamaños compatibles de la bandeja, capacidad, dimensiones y accesorios disponibles. Parte de la información solo se muestra después de seleccionar una configuración, mientras que otras especificaciones están disponibles a través de secciones ampliables.

Un rastreador de IA puede recuperar el nombre, la descripción y el precio del producto sin acceder a los detalles específicos de la configuración.

![Una maqueta que compara información de productos visible para los compradores con datos que un rastreador de IA puede recuperar para un horno de convección comercial de $1,499. La vista de comprador enumera la capacidad de panorámica de hojas de 208 V y medio tamaño, mientras que rastrea la compatibilidad de voltaje y bandeja de las marcas de datos como &quot;No encontrado&quot;, lo que provoca una advertencia de que faltan detalles clave.](../../assets/guidance-and-insights/agentic-commerce-product-information-ai-accessibility.png){width="800" zoomable="yes"}

*Figura 3. Cuando la información del producto es visible para los compradores pero no para la inteligencia artificial.*

Cuando el propietario de un café solicita un horno de encimera compatible con una conexión eléctrica de 208 V, el asistente puede pasar por alto un producto por lo demás adecuado porque no puede establecer si existe la configuración requerida.

El comerciante no tiene un problema con la selección de productos. Tienen un problema de accesibilidad a la información del producto.

Los datos estructurados tradicionales siguen siendo importantes, pero los comerciantes también deben considerar si la profundidad de la información expuesta representa con precisión la complejidad de sus productos.

Esta complejidad se vuelve significativa para las empresas con productos configurables, combinaciones de variantes extensas o catálogos que requieren mucha especificación.

### Las especificaciones del producto no siempre comunican su valor

Incluso cuando los sistemas de IA pueden acceder a la información del producto, sigue existiendo un segundo desafío: comprender por qué el producto es relevante para un comprador en particular.

Los catálogos de productos suelen estar organizados en torno a características técnicas, clasificaciones operativas y atributos estandarizados. Los compradores, sin embargo, expresan la demanda a través de problemas, experiencias y resultados deseados.

Tenga en cuenta el siguiente producto de muebles:

Nombre del producto original: Sofá modular de tres asientos

Atributos del producto:

- Anchura: 82 pulgadas
- Tapicería: Tela de alto rendimiento
- Cubiertas: Desmontables y lavables a máquina
- Configuración: modular
- Color: Gris claro

Un comprador puede preguntar:

>[!BEGINSHADEBOX]

&quot;Me mudo a un apartamento pequeño y necesito un sofá que sea fácil de limpiar y que se pueda adaptar si me mudo a una casa más grande&quot;.

>[!ENDSHADEBOX]

Una descripción del producto que comunique esta relación puede ser:

>[!BEGINSHADEBOX]

&quot;Un sofá modular compacto diseñado para espacios de vida más pequeños, con cubiertas extraíbles y lavables a máquina para una limpieza más fácil todos los días. Su configuración modular proporciona flexibilidad para reorganizar los asientos a medida que cambia el espacio de vida&quot;.

>[!ENDSHADEBOX]

![Esta infografía de tres columnas muestra cómo los atributos de producto de un sofá modular de color gris claro se traducen en valor de comprador, pasando de &quot;Atributos de producto&quot; a &quot;Qué significan estos atributos&quot; a &quot;Intento de comprador&quot;. Los paneles azules y naranjas conectan detalles como la anchura de 82 pulgadas, la tela de alto rendimiento, las cubiertas extraíbles, la lavabilidad de la máquina y la configuración modular para obtener beneficios como el ajuste de espacios pequeños y la adaptación a las necesidades cambiantes, y terminan con un comprador que busca un sofá fácil de limpiar para un apartamento pequeño.](../../assets/guidance-and-insights/agentic-commerce-product-attributes-shopper-value.png){width="800" zoomable="yes"}

*Figura 4. De atributos técnicos a valor de comprador.*

El producto subyacente no ha cambiado. Lo que ha cambiado es cómo se comunica explícitamente su valor.

Esta distinción es importante. Los sistemas de IA no deberían depender por completo de la inferencia para determinar qué problemas resuelve un producto. Las descripciones de productos claras y basadas en hechos pueden reducir la ambigüedad y mejorar la forma en que los productos se adaptan a las necesidades relevantes.

El objetivo no es generar descripciones más largas ni añadir más palabras clave. Se trata de comunicar relaciones significativas entre las características del producto, los beneficios y el uso previsto.

## Un enfoque doble para la detección de productos impulsada por IA con Adobe Commerce

Una estrategia eficaz de descubrimiento de productos requiere hechos del producto accesibles y narrativas del producto significativas.

Adobe Commerce aborda estos requisitos complementarios mediante dos funciones nativas: Enriquecimiento de la página de detalles del producto (PDP) y Enriquecimiento del catálogo.

![Una infografía de tres paneles explica cómo el enriquecimiento de PDP azul mejora la accesibilidad del producto y el enriquecimiento de catálogo naranja mejora la comprensión del producto para la detección de productos impulsados por IA, con un catálogo de Adobe Commerce en el centro. Las tarjetas azules y anaranjadas enumeran datos de productos, atributos, variantes, precios, inventario, descripciones centradas en el comprador, beneficios y actualizaciones de revisión; un titular inferior indica que los hechos accesibles y las narrativas significativas mejoran el descubrimiento.](../../assets/guidance-and-insights/agentic-commerce-product-discovery-enrichment.png){width="800" zoomable="yes"}

*Figura 5. Dos enfoques complementarios para la detección de productos impulsada por IA.*

### Enriquecimiento de PDP: haga que las características de su producto sean reconocibles

[Enriquecimiento de página de detalles del producto](https://experienceleague.adobe.com/es/docs/commerce-admin/ai-product-discovery/pdp-enrichment/pdp-enrichment) ayuda a los rastreadores de IA a acceder a una representación más completa de la información disponible en su catálogo comercial.

Adobe Commerce genera una carga útil de datos de producto estructurada que contiene información como atributos de producto, especificaciones, variantes, opciones y relaciones de categoría.

A través de la tecnología Optimize at Edge, esta información se hace accesible para los rastreadores de IA sin cambiar la experiencia de tienda visible para el ser humano.

Piense en un comerciante de calzado que vende una zapatilla de trail running con configuraciones de varios tamaños, colores y materiales.

En lugar de depender de un rastreador de IA para interactuar con selectores de variantes individuales, Enriquecimiento de PDP proporciona una representación estructurada de las características y configuraciones relevantes del producto.

![Una infografía de tres paneles muestra cómo Enriquecimiento de PDP hace que los datos de productos de Adobe Commerce sean accesibles para la IA, al tiempo que preserva la experiencia de tienda de los compradores humanos. Los paneles azul y naranja rastrean los hechos de TrailGuard Running Shoe, desde datos ocultos del producto hasta detalles estructurados del producto, mediante flechas para mostrar vistas de comprador sin cambios y el acceso de un rastreador de IA a atributos como precio, material e inventario.](../../assets/guidance-and-insights/agentic-commerce-pdp-enrichment-ai-accessibility.png){width="800" zoomable="yes"}

*Figura 6. El enriquecimiento de PDP hace que los hechos del producto sean accesibles para la IA.*

Para los comerciantes, esto ayuda a:

- Maximice la accesibilidad de la información del producto a los rastreadores de IA.
- Mejorar la representación de los productos complejos y sus configuraciones disponibles.
- Permita que los sistemas de IA evalúen los productos en relación con los requisitos más detallados del comprador sin rediseñar la tienda.

### Enriquecimiento del catálogo: conectar las características del producto con la intención del comprador

[Enriquecimiento del catálogo](https://experienceleague.adobe.com/es/docs/commerce-admin/ai-product-discovery/catalog-enrichment/catalog-enrichment) ayuda a los comerciantes a mejorar la comprensión de los productos al transformar la información de productos existente en nombres y descripciones centrados en los compradores.

La capacidad utiliza información del catálogo para generar contenido que comunique las ventajas del producto, las capacidades de y las aplicaciones reales.

Consideremos a un comerciante vendiendo un horno de convección comercial. Entre sus características técnicas se incluyen un factor de forma de encimera, una compatibilidad de tamaño medio de la bandeja y una configuración eléctrica de 208 V.

Una descripción enriquecida puede comunicar explícitamente su idoneidad para cocinas comerciales con espacio de instalación limitado e infraestructura eléctrica compatible.

Esto hace que la aplicación potencial del producto sea más clara tanto para los compradores como para los asistentes de IA sin introducir reclamaciones de productos no admitidas.

A diferencia del enriquecimiento de PDP, los cambios de enriquecimiento de catálogo aprobados se escriben directamente en el catálogo de Adobe Commerce. Las tiendas y otros canales de ventas que consumen estos campos comunican el mismo contenido de producto mejorado.

Los comerciantes conservan el control sobre el proceso al revisar, editar y aprobar los cambios sugeridos antes de la implementación.

![Esta infografía compara una lista de productos antes y después del enriquecimiento del catálogo, mostrando un horno de convección de tamaño medio con potencia de 208 V, capacidad de cubeta de media hoja y construcción de acero inoxidable. Los paneles azul y naranja contrastan las especificaciones dispersas con una descripción detallada de las cocinas con espacio limitado, lo que resalta la claridad con que los detalles del producto conectan las necesidades del comprador con el valor del producto.](../../assets/guidance-and-insights/agentic-commerce-catalog-enrichment-shopper-intent.png){width="800" zoomable="yes"}

*Figura 7. El enriquecimiento de catálogo mejora la manera en que se entienden los productos.*

## Haga del descubrimiento de productos una disciplina de comercialización continua

Las necesidades del comprador no son estáticas. Los eventos de temporada, los cambios de preferencias, los casos de uso emergentes y los nuevos productos crean continuamente oportunidades para el descubrimiento.

Un comerciante de muebles que se prepara para la temporada de regreso a la escuela puede priorizar escritorios compactos y asientos adecuados para el alojamiento de los estudiantes. Un comerciante de calzado que se prepara para el invierno puede centrarse en productos con características comprobadas de resistencia a la intemperie.

[Brand Governance](https://experienceleague.adobe.com/es/docs/commerce-admin/ai-product-discovery/catalog-enrichment/brand-governance) permite a los comerciantes definir los requisitos para el contenido de catálogo generado, incluidos el tono, la terminología, el uso de mayúsculas y las reglas específicas de la campaña. Adobe Commerce permite a los comerciantes priorizar el enriquecimiento mediante señales de tráfico reales o seleccionar manualmente productos para iniciativas comerciales específicas.

Esto hace que el enriquecimiento de productos sea una actividad continua controlada por el comerciante en lugar de un ejercicio único de optimización de contenidos.

El diagrama de infografía ![presenta el ciclo vital de descubrimiento de productos como un flujo de trabajo continuo controlado por comerciantes para la detección de productos impulsada por IA. Las flechas azules conectan seis etapas (identificar, generar, revisar, editar, implementar y validar), mientras que los paneles laterales resaltan las señales de tráfico auténticas, el enriquecimiento, la gobernanza de la marca y la priorización por parte del comerciante de campañas estacionales y SKU de alta intención.](../../assets/guidance-and-insights/agentic-commerce-product-discovery-lifecycle.png){width="800" zoomable="yes"}

*Figura 8. Descubrimiento de productos como una disciplina de comercialización continua.*

## Comience a preparar su tienda para el descubrimiento de productos impulsado por IA

Explore las [funcionalidades de Adobe Commerce](https://experienceleague.adobe.com/es/docs/commerce-admin/ai-product-discovery/guide-overview) para empezar:

- [Enriquecimiento de página de detalles del producto](https://experienceleague.adobe.com/es/docs/commerce-admin/ai-product-discovery/pdp-enrichment/pdp-enrichment): haga que las características de producto estructuradas sean accesibles para los rastreadores de IA.
- [Enriquecimiento del catálogo](https://experienceleague.adobe.com/es/docs/commerce-admin/ai-product-discovery/catalog-enrichment/catalog-enrichment): mejore los nombres y las descripciones de los productos para que se ajusten mejor a las intenciones del comprador.

Las empresas de Commerce pueden empezar evaluando sus catálogos en relación con tres preguntas fundamentales:

- *Visibilidad de IA*: ¿Pueden los rastreadores de IA recuperar los hechos y configuraciones del producto que diferencian su variedad? Para validar la cantidad de contenido de PDP que se puede rastrear mediante IA, instale [[!DNL AI Content Visibility Checker powered by Adobe Brand Visibility]](https://chromewebstore.google.com/detail/ai-content-visibility-che/jbjngahjjdgonbeinjlepfamjdmdcbcc?hl=en).
- *Relevancia*: ¿Los nombres y las descripciones de los productos comunican claramente los problemas que resuelven sus productos y los compradores a los que sirven?
- *Preparación operativa*: ¿Puede su organización mejorar continuamente el contenido de los productos a escala manteniendo la precisión y la coherencia de la marca?

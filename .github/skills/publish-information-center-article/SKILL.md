---
name: publish-information-center-article
description: Prepare y publique los artículos de información y orientación del Centro de información de Adobe Commerce a partir de los tickets de admisión de Jira, incluidos los artículos enviados en el marco de una epopeya. Utilícelo cuando se le pida que ejecute la canalización de publicación del Centro de información, que prepare un artículo de admisión para su publicación o que publique un artículo de perspectivas y directrices. Conservar el contenido enviado, validar las directrices de Experience League, generar informes de revisión, confirmar cambios de ámbito y abrir una solicitud de extracción con la etiqueta de nuevo tema.
argument-hint: "Jira article ticket URL or key, and optional epic key"
source-git-commit: a1d0cb477b877620a08e5b247837f7114bd1b685
workflow-type: tm+mt
source-wordcount: '1773'
ht-degree: 0%
---

# Canalización de publicación de artículo del Centro de información

## Entradas y salvaguardas

- Requiere una URL o clave de ticket de artículo. Lea su descripción, material de origen, archivos adjuntos, ubicación sugerida, detalles del autor, revisores y tiempo de publicación.
- Si se proporciona una epopeya, identifique los tickets de los artículos y ejecute esta canalización para cada artículo solicitado. No inventes una épica ni proceses entradas no solicitadas.
- Inspeccione la rama, la guía del repositorio y el árbol de trabajo antes de editar. Conservar cambios no relacionados y almacenar en zona intermedia sólo los archivos que pertenecen a esta publicación.
- Utilice una rama de artículo dedicada. Confirme la rama de destino o el momento de publicación con el usuario si el artículo describe una capacidad no lanzada.
- Conservar el contenido enviado, las reclamaciones, los ejemplos, los pedidos y la voz del autor. No reescriba para aplicar estilos, acortar, expandir ni reorganizar contenido sin aprobación explícita.
- Corrija los errores gramaticales o de sintaxis claros. Corrija las imprecisiones técnicas solo con evidencia autorizada; pregunte si una corrección podría cambiar el significado o si la evidencia no es concluyente.
- Antes de actuar sobre los comentarios de revisión, presente los cambios propuestos y pregunte al usuario qué aplicar. No edite, responda ni resuelva subprocesos automáticamente. Mantenga las preguntas de contenido diferido abiertas para el SME y registre las decisiones del usuario en el informe de cambio de contenido.
- Pregunte si falta información o si es ambigua. No deduzca títulos de autores, permisos de fotos, metadatos no admitidos, aprobación de la fuente, estado del lanzamiento o correcciones sustantivas.
- Mantenga el material de origen interno y los informes en el espacio de trabajo de sesión a menos que el usuario solicite otra ubicación adecuada. Nunca coloque direcciones URL internas, credenciales, detalles de admisión o material no aprobado en descripciones de contenido publicado o PR públicas.
- Utilice las herramientas autenticadas disponibles para recuperar el origen. Si el acceso falla, solicite el inicio de sesión o el archivo de origen; nunca sustituya una página de inicio de sesión, un resumen de búsqueda o un borrador reconstruido para el artículo enviado.
- Cargue la estructura de documentos de Adobe, la sintaxis de Markdown, el estilo editorial, la SEO y la detección aplicables, la localización, la coherencia del contenido y las habilidades del glosario de Commerce antes de crear o validar.

## Proceso

### Paso 1: Crear el archivo Markdown del artículo

1. Recupere el artículo enviado real, no solo la descripción de la ingesta. Conserve una copia de origen en el espacio de trabajo de sesión para comparar.
1. Lea artículos representativos y la guía de gobernanza interna en `help/information-center/guidance-and-insights/`.
1. Use la **ubicación sugerida** del vale para seleccionar la subcarpeta bajo `help/information-center/guidance-and-insights/`. Pregunte si falta o si es ambiguo.
1. Si el origen es Markdown, cree un nuevo artículo de Markdown en esa ubicación. De lo contrario, convierta el origen a Markdown utilizando los patrones de artículo existentes sin cambiar su significado ni soltar contenido.
1. Utilice un nombre de archivo descriptivo, en minúsculas y con guiones. Añada los metadatos de título y descripción requeridos y un caso de oración H1.
1. Seguir patrones de metadatos comprobados sin copiar identificadores generados como `exl-id`, `TQID` o revisar marcas de tiempo. Utilice únicamente valores de taxonomía verificados.

### Paso 2: Actualizar la información general y el índice

1. Agregue un vínculo descriptivo al artículo y un resumen basado en el origen al índice de artículos **Empiece a explorar** en `help/information-center/guidance-and-insights/overview.md`. Conservar el encabezado y todas las entradas de artículo y resumen existentes; no reemplazar el índice ni quitar entradas a menos que el usuario lo apruebe explícitamente.
1. Agregue el artículo en Información y directrices en `help/information-center/TOC.md`, siguiendo la sintaxis, sangría y ordenación existentes.
1. Conservar los ID de sección y las entradas existentes. Confirme que el artículo se enumera solo una vez en los índices y que no tiene vínculos locales rotos.
1. Compare el índice de información general con la rama base: todas las entradas existentes deben permanecer y el nuevo artículo debe aparecer exactamente una vez. Compruebe que la rama insertada también contiene el índice completo. Distingue la versión de PR sin publicar de la página activa; la nueva entrada no aparecerá en producción hasta que se combinen e implementen los cambios de publicación.
1. Pregunte antes de agregar una nueva sección de navegación de nivel superior, que requiere revisión de la arquitectura de la información.

### Paso 3: Generar y añadir el titular

1. Inspeccione los titulares de información y guía existentes para ver dimensiones, paletas, composición y marcado de artículos.
1. Genere un titular original inspirado en el artículo enviado. Un SVG independiente es adecuado cuando coincide con patrones existentes.
1. Almacénelo en `help/information-center/assets/guidance-and-insights/` con un nombre de archivo descriptivo y haga referencia a él desde el artículo.
1. Copie las cifras del artículo proporcionado en la misma carpeta de recursos sin alterar los originales. Cambie el nombre de las copias en función de su contenido, con nombres con guiones en minúsculas y actualice cada referencia de artículo. Compruebe las copias idénticas a bytes antes de confirmarlas. Si un enlace de repositorio existente las optimiza sin pérdidas, verifique las dimensiones idénticas y los píxeles descodificados posteriormente; pregunte antes de aceptar cualquier cambio visual.
1. Añada texto alternativo descriptivo. Mantenga los recursos dentro de los límites de tamaño de Experience League, evite las dependencias externas o el contenido ejecutable de SVG y conserve el origen editable cuando corresponda.
1. Procese e inspeccione el titular para comprobar si es legible, de recorte, de contraste y de coherencia. No reivindique la validación visual si solo fuera posible realizar comprobaciones de origen o XML.
1. Pregunte por la marca, las imágenes, los permisos o el tratamiento de texto inciertos.

### Paso 4: Añadir la firma del autor

1. Siga el patrón de artículo existente para la ubicación de la firma y la tabla de HTML.
1. Utilice el nombre de autor y el título de publicación comprobados. Pregunte si la función proporcionada es abreviada o si el título público previsto no está claro.
1. Busque `help/information-center/assets/guidance-and-insights/` el retrato del autor.
1. Si falta la imagen, pídale al usuario que la añada; no invente un retrato ni sustituya la imagen de otra persona.
1. Si el retrato relevante no está rastreado o su aprobación no es clara, confirme que es el recurso de publicación previsto antes de incluirlo.
1. Utilice texto alternativo vertical descriptivo y haga coincidir las dimensiones de imagen existentes.

### Paso 5: Validación y generación de informes

Genere un informe de validación inicial de Experience League antes de corregir los resultados. Guárdelo en el espacio de trabajo de sesión y envíelo al usuario.

Para cada hallazgo, incluya la gravedad, el archivo y la línea, la evidencia citada, la regla o fuente técnica relevante, la corrección propuesta y si se necesita la aprobación del usuario.

Marque:

- Metadatos requeridos, valores de campos documentados, límites de título y descripción, alineación H1 e identificadores generados.
- Jerarquía de encabezado, anclajes, compatibilidad con Markdown y HTML, formato de lista, límites de código y sintaxis de componente ExL.
- Navegación, vínculos de entrada, rutas locales, vínculos externos, referencias de imagen, texto alternativo, tamaños de recursos y representación de banners/subtítulos.
- Gramática, ortografía, puntuación, mayúsculas, terminología, etiquetas de localización, claridad y coherencia del contenido.
- Afirmaciones técnicas contra documentación autorizada del producto o material de origen aprobado, incluida la disponibilidad y el momento del lanzamiento.
- Fidelidad a la fuente enviada: sin omisiones, afirmaciones añadidas, cambios de significado no deseados o ediciones no relacionadas.

Distinguir los bloqueadores de publicaciones de los hallazgos de estilo consultivo. Informar sobre problemas de estilo sin reescribir el artículo en silencio. Utilizar las herramientas de validación existentes cuando estén disponibles; identificar explícitamente las comprobaciones manuales y las no disponibles. No considere la representación de previsualización como una prueba de la compatibilidad con Experience League.

### Paso 6: Corrección de conclusiones

1. Corrija los errores gramaticales, de sintaxis, de formato, de vínculo, de metadatos y de cableado de recursos inequívocos sin cambiar el significado.
1. Pregunte al usuario sobre ediciones sustantivas, correcciones técnicas inciertas, falta de pruebas o reescrituras estilísticas.
1. Revalide las superficies afectadas y compárelas con el origen retenido.
1. Actualice el informe con conclusiones fijas, aprobadas, diferidas y bloqueadas. No marque el artículo como listo para la publicación mientras los bloqueadores permanezcan.

### Paso 7: Confirmar el artículo preparado

1. Compruebe que los cambios de artículo con ámbito están listos y que se excluye el trabajo no relacionado.
1. Almacene en zona intermedia únicamente el artículo, la descripción general, el índice, los recursos aprobados y la aptitud de publicación si se ha creado o actualizado para esta tarea.
1. Confirme con el ID del ticket de artículo y un mensaje descriptivo. Incluya el tráiler de coautor requerido.
1. Permitir que finalicen los enlaces existentes al repositorio. Inspeccione sus resultados y vuelva a validar los recursos transformados antes de continuar.

### Paso 8: Revisar los cambios confirmados

1. Revise todos los cambios confirmados para esta publicación, incluido el artículo completo, la descripción general, el índice, el resumen, el banner y los cambios del flujo de trabajo.
1. Revise con la fuente retenida y las directrices ExL aplicables, no solo el resumen de diferencia.
1. Cree un informe de revisión de cambios confirmados en el espacio de trabajo de sesión con pruebas, errores y limitaciones de validación.
1. Presentar los resultados y los cambios propuestos al usuario antes de aplicar las correcciones de revisión. Aplicar sólo las correcciones aprobadas; no suponer.
1. Revalidar correcciones y actualizar el informe.

### Paso 9: Confirmar correcciones de revisión

Confirme cualquier nueva corrección con alcance con un mensaje descriptivo y el tráiler de coautor requerido. Si no es necesario realizar ninguna corrección, registre ese resultado en lugar de crear una confirmación vacía.

### Paso 10: Generar el cuerpo de PR

1. Invocar `create-pr-body`.
1. Comparar los cambios de rama confirmados con la base confirmada; excluir los cambios no relacionados del árbol de trabajo.
1. Siga los requisitos de contribución y plantilla de PR del repositorio. Invocar `exl-construct-product-url` para las páginas de Experience League afectadas.
1. Incluye el propósito basado en el origen, las direcciones URL de página afectadas completas, el ID de vale vacío, el estado de validación y cualquier puerta de inicio o revisor pendiente.
1. Incluya la lista de comprobación de etiquetas `new-topic` necesaria y el compendio de novedades correspondiente. Mantenga las direcciones URL internas fuera del cuerpo de PR.
1. Guarde el cuerpo generado en el espacio de trabajo de sesión.

### Paso 11: Confirmar los cambios restantes y enviar

1. Confirme los cambios de ámbito restantes; no cree ningún informe de sesión de confirmación o confirmación vacío simplemente para cumplir este paso.
1. Si el contenido confirmado cambia después de la generación del cuerpo, vuelva a generar el cuerpo del PR.
1. Compruebe el contenido final de la rama y empuje la rama dedicada al mando a distancia adecuado sin forzar.
1. No incluya archivos sin seguimiento no relacionados ni modifique las confirmaciones existentes sin aprobación explícita.

### Paso 12: Crear el PR

1. Invoque `create-pull-request` y cree la PR utilizando el cuerpo generado y la rama base confirmada.
1. Agregue la etiqueta exacta `new-topic` y verifique que esté presente.
1. Compruebe el encabezado, la base, el cuerpo, las etiquetas y el estado de validación del PR remoto. Informe con precisión de las comprobaciones pendientes o fallidas.
1. Devuelven el vínculo PR, los vínculos de informe de validación y revisión y las puertas de publicación restantes.
1. No combine automáticamente ni represente la creación de PR como publicación de producción.

### Paso 13: Adjuntar informes de publicación a Jira

1. Cree dos informes Markdown independientes para el ticket de artículo:
   - **Correcciones de validación de ExL:** errores de lista corregidos, con pruebas y verificación antes o después. Distinguir las comprobaciones manuales de directrices de los resultados automatizados de pelusa o canalización. Mantenga separados los hallazgos sin resolver; nunca enumere un problema diferido como corregido.
   - **Cambios de contenido y algunas preguntas:** compare el origen enviado con el artículo actual. Registrar cambios de prosa, metadatos, encabezado, formato, firma, imagen y texto alternativo. Distingue las ediciones de canalización de los cambios de colaborador posteriores y marque los cambios de significado y los comentarios de revisión sin resolver para la aprobación de los expertos en la materia.
1. Incluya el vínculo PR, la ruta del artículo, la confirmación revisada, el estado de validación, las decisiones del usuario y las puertas de publicación/GA pendientes. No alegue que el artículo no ha cambiado ni está totalmente aprobado si las confirmaciones posteriores cambiaron su significado.
1. Guarde los informes en el espacio de trabajo de sesión; no comprometa informes de revisión internos en el contenido publicado.
1. Compruebe los archivos adjuntos y los comentarios de los tickets existentes para evitar la duplicación de informes. Adjunte ambos informes al ticket de artículo utilizando una herramienta Jira autenticada.
1. Agregue un comentario Jira que explique el propósito de cada informe, nombre los archivos adjuntos y solicite respuestas a las preguntas pendientes de los expertos en la materia. Indique explícitamente la retención de combinación.
1. Verifique que se hayan almacenado tanto los archivos adjuntos como el comentario explicativo. Si se agota el tiempo de espera de una carga, compruebe los archivos adjuntos antes de volver a intentarlo.
1. Si los cambios posteriores afectan a los informes, adjunte actualizaciones con versiones claras e identifique qué informes anteriores reemplazan. Aparecen los vínculos del informe y las preguntas restantes al usuario.

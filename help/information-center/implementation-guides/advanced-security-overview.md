---
title: Detener el tráfico no deseado con seguridad avanzada
description: Obtenga información acerca de la seguridad avanzada para Adobe Commerce en la infraestructura en la nube, qué protege, qué no y por qué necesita configuración para ser eficaz.
role: Leader, Admin
feature: Cloud, Security
recommendations: noCatalog
badgePaas: label="Solo PaaS" type="Informative" url="https://experienceleague.adobe.com/es/docs/commerce/user-guides/product-solutions" tooltip="Solo se aplica a proyectos de Adobe Commerce en la nube (infraestructura PaaS administrada por Adobe)."
product_v2:
  - id: cdf0c6dd-1717-4e20-9530-a24eee57088b
    internal-label: Commerce on Cloud
feature_v2:
  - id: ba9e5be9-7de1-4f71-a5d2-baead0e425ee
    internal-label: Security
  - id: 5a951749-fac9-5bc7-9a98-ebe4ff066437
    internal-label: Cloud
role_v2:
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
topic_v2:
  - id: d095671a-1355-40aa-8b5f-06c33c68080b
    internal-label: Security
source-git-commit: 2b4f6ca02cb62c9df8a8764765dff6779d98e3bf
workflow-type: tm+mt
source-wordcount: '2193'
ht-degree: 0%
---

# Seguridad avanzada: detiene el tráfico no deseado antes de que llegue a tu tienda

Adobe Commerce Advanced Security es un complemento opcional que le ayuda a proteger su tienda de Adobe Commerce en la infraestructura de la nube del tráfico automatizado y de gran volumen. Este tráfico puede interrumpir las ventas, ralentizar el sitio y poner en riesgo a los clientes y sus datos. Advanced Security añade tres protecciones en el perímetro de la red, antes de que el tráfico llegue a su tienda: administración de bots, limitación avanzada de velocidad y protección DDoS de nivel 7 (capa de aplicación). La seguridad avanzada funciona con Fastly, la red de entrega de contenido (CDN) que ya sirve a su tienda de Commerce en la nube.

Esta página explica, a nivel empresarial, lo que hace la seguridad avanzada, lo que no hace y lo que necesita hacer para sacar el máximo partido de ella. Para obtener detalles técnicos, consulte la guía [Seguridad avanzada de Adobe Commerce](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/cdn/advanced-security).

>[!BEGINSHADEBOX]

**Tres cosas que hay que saber antes de comenzar**

1. **La seguridad avanzada solo está disponible para Adobe Commerce en la infraestructura en la nube (PaaS).** Requiere una suscripción activa a Commerce on Cloud Infrastructure y está disponible por un coste adicional.

1. **Habilitarlo es el primer paso, no el último.** La seguridad avanzada comienza con una línea de base de protección. Para que sea eficaz en su tienda, las reglas de administración de bots y limitación de velocidad deben configurarse según el tráfico y el caso de uso.

1. **Es un nivel de seguridad, no toda la seguridad.** La seguridad avanzada protege tu tienda del tráfico de bots si está configurada con desafíos de limitación de velocidad, dinámicos o del navegador basados en el patrón de tráfico. Funciona junto con otras protecciones y prácticas de seguridad y no las reemplaza.

>[!ENDSHADEBOX]

## Qué hace Advanced Security

La seguridad avanzada se centra en el tráfico que llega a la tienda y en decidir qué hacer con él antes de que llegue a ella.

- **Administración de bots**: distingue los visitantes automatizados útiles, como los rastreadores de los motores de búsqueda, de los dañinos y decide cómo gestionarlos cada uno: permitir, bloquear, desafiar o limitar. Ayuda con intentos de inicio de sesión automatizados, adquisición de cuenta y creación de cuentas falsas, pruebas de tarjetas, raspado de contenido, acumulación de inventario y rastreadores de IA no deseados.

- **Limitación avanzada de velocidad**: Limita la frecuencia con la que un visitante puede repetir solicitudes a páginas, API y recursos específicos. Resulta muy útil cuando el tráfico no deseado se propaga por muchas direcciones y no se puede detener bloqueando direcciones IP individuales.

- **Protección DDoS de nivel 7**: absorbe una avalancha de solicitudes diseñadas para saturar tu tienda y funciona automáticamente al límite. Esto se basa en la protección DDoS de nivel 3 y 4 ya incluida con Commerce en la infraestructura en la nube.

## El primer paso es habilitar la seguridad avanzada {#enabling-advanced-security-is-the-first-step}

Cuando Adobe habilita la seguridad avanzada en el proyecto, el servicio se activa y se aplica una directiva de línea de base. Esto incluye el bloqueo del tráfico clasificado como bot sospechoso de ser incorrecto en `sigsci_tags`, que puede ver en New Relic. Si es necesario bloquear cualquier otro tráfico en función de `sigsci_tags`, se deben agregar reglas adicionales.

La administración de bots y la limitación de velocidad son diferentes y deben personalizarse. Cada tienda tiene su propio tráfico, páginas y riesgos. Para obtener la protección que espera, estas reglas deben adaptarse a la suya, por ejemplo:

- Qué páginas y API atraen el tráfico más indeseado, como el inicio de sesión, la creación de cuentas, el cierre de compra, la búsqueda o las páginas de productos.

- Qué tipo de actividad está viendo, como intentos repetidos de inicio de sesión, eliminación de contenido o registros de cuenta falsos.

- Cómo desea que se gestione cada tipo de tráfico: bloqueado, desafiado, limitado o permitido.

- Cómo desea tratar los rastreadores de IA y los buscadores que acceden a su contenido.

Hasta que se complete esta configuración, su tienda solo tendrá protección de línea de base y es posible que siga viendo tráfico no deseado. La seguridad avanzada no es un interruptor que encienda y olvide. Revíselo regularmente, porque los patrones de ataque cambian con el tiempo.

La protección DDoS de nivel 7 funciona automáticamente y no necesita configuración.

>[!NOTE]
>
>**Cómo funciona la configuración hoy y lo que está planificado.** Actualmente, solicita cambios de configuración mediante un [ticket de soporte de Adobe Commerce](https://experienceleague.adobe.com/es/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket) y el equipo de soporte los implementa. A principios de 2027, Adobe planea lanzar una interfaz de autoservicio en el módulo de Fastly para Adobe Commerce, para que pueda administrar sus propias reglas de bots.

## Trabajar con seguridad avanzada

1. **Evalúe sus necesidades.** Use la aplicación [Adobe Commerce Traffic Insights](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/monitor/new-relic/traffic-insights/overview) en New Relic para revisar los patrones de tráfico y bots, y hable con el equipo de su cuenta de Adobe sobre si encaja la seguridad avanzada.

1. **Comprar.** Póngase en contacto con el equipo de su cuenta de Adobe o con el representante de ventas de Adobe.

1. **Solicitar habilitación.** Envíe un ticket de asistencia que incluya su ID de proyecto de Commerce en infraestructura en la nube y los entornos que desea habilitar, por ejemplo, Producción y Ensayo. La activación se suele completar en unos pocos días hábiles y Adobe confirma qué protecciones están activas.

1. **Solicite la configuración de su caso de uso.** Envíe un ticket de asistencia que describa lo que está viendo y lo que desea proteger: las páginas o API afectadas, el tipo de actividad y cómo desea gestionarla. La asistencia técnica de configura las reglas con usted.

1. **Supervisar y perfeccionar.** Los eventos de seguridad aparecen en los registros de CDN reenviados a su [cuenta de New Relic](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/monitor/new-relic/log-management). Revise regularmente y envíe un ticket siempre que necesite reglas ajustadas. Una vez que la interfaz de autoservicio esté disponible, puede realizar estos cambios usted mismo.

>[!TIP]
>
>Cuando solicite la configuración, incluya ejemplos de los registros de New Relic y de las fechas y páginas afectadas. Los detalles específicos ayudan al equipo de soporte a configurar reglas que se ajusten a su tienda.

## Qué se incluye y qué no

La seguridad avanzada es una capa dentro de un enfoque de seguridad más amplio. Las siguientes tablas agrupan las funcionalidades en lo que añade la seguridad avanzada, lo que ya se incluye con Commerce en la infraestructura en la nube y lo que permanece fuera de la oferta. Son un resumen y no son exhaustivas.

### Añadido por seguridad avanzada (coste adicional, solo PaaS)

| Capacidad | Lo que hace por tu tienda | Acción necesaria de su parte |
|---|---|---|
| **Administración de bots** | Identifica el tráfico automatizado, separa los bots útiles de los dañinos y puede permitir, bloquear, desafiar o limitar cada uno. | **Sí.** Una regla de línea de base que bloquea bots sospechosos de ser incorrectos está activada de forma predeterminada. Se configuran reglas adicionales con la compatibilidad con Adobe para su tienda.<br><br>La regla predeterminada solo bloquea el tráfico vinculado a `suspected-bad-bot`. |
| **Administración de bots de IA** | Detecta rastreadores y recuperadores de IA y le permite establecer directivas sobre cómo se gestiona cada uno. | Compruebe `sigsci_tags` en los registros de New Relic para solicitudes asignadas al rastreador de IA y agréguelo como regla para bloquear o limitar la velocidad. |
| **Límite de velocidad avanzado** | Limita las solicitudes repetidas a páginas, API y recursos específicos, incluso cuando el tráfico proviene de muchas direcciones. | Sí. Configurado con Soporte de Adobe para las páginas y API que desea proteger.<br><br>Debe proporcionar la dirección URL o ruta de acceso que necesita estar limitada a la velocidad. Si es necesario limitar la velocidad general, puede basarse en el agente de usuario, el dominio, la regex de la ruta, la IP, etc. |
| **desafíos dinámicos** | Elige automáticamente un desafío adecuado para visitantes sospechosos, con poco impacto en compradores reales. | **Sí, donde sea necesario.** Configurado con soporte técnico de Adobe.<br><br>El caso de uso para elegir un desafío dinámico o de explorador es cuando hay ataques distribuidos en direcciones URL que tienen parámetros de consulta variables, como `?query=1&size=5`. |
| **Protección DDoS de nivel 7** | Absorbe las inundaciones de solicitudes en la capa de aplicación en el borde antes de que lleguen a la tienda. | No. Funciona automáticamente una vez activado. |

### Ya se incluye con Adobe Commerce en la infraestructura en la nube

| Capacidad | Lo que hace por tu tienda | Acción necesaria de su parte |
|---|---|---|
| **Protección DDoS de nivel 3 y 4** | Protege contra ataques a nivel de red. Se habilita automáticamente con la CDN de Fastly. | No. |
| **Firewall de aplicaciones web (WAF)** | Protección gestionada contra ataques comunes de aplicaciones web, incluido el Top Ten de OWASP. Disponible en entornos de producción. | No. Administrado por Adobe. |
| **Controles VCL existentes de Fastly** | Reglas personalizadas, como IP, ubicación geográfica y bloqueo de usuario-agente. La seguridad avanzada no los cambia y siguen trabajando a su lado. | Opcional. Usted administra sus propias reglas. |

### No forma parte de la seguridad avanzada

| Capacidad | Lo que hace por tu tienda | Acción necesaria de su parte |
|---|---|---|
| **Prevención de fraude** | La seguridad avanzada protege el tráfico en el perímetro de. No evalúa pagos ni transacciones por fraude. | Utilice una solución específica de prevención del fraude. |
| **Administración de acceso e identidad del cliente** | Administrar el modo en que los clientes y administradores inician sesión y a qué pueden acceder sigue formando parte de la propia configuración de la tienda. | Use sus prácticas y herramientas de administración de identidad y acceso. |
| **Prácticas de seguridad de aplicaciones y cumplimiento** | El desarrollo seguro, las pruebas de vulnerabilidad y los programas de cumplimiento normativo están fuera del ámbito de la seguridad avanzada. | Utilice herramientas y procesos específicos. |

>[!NOTE]
>
>Ningún producto de seguridad detiene todas las amenazas. La seguridad avanzada está diseñada para reducir el impacto del tráfico automatizado y de gran volumen en su tienda. No sustituye a un programa de seguridad completo. Para obtener una descripción general completa de lo que Adobe y los clientes son responsables, consulte el [modelo de responsabilidad compartida](https://experienceleague.adobe.com/es/docs/commerce-operations/security-and-compliance/shared-responsibility).

## Ejemplos de tráfico de bots y opciones de ajuste

A continuación se muestran algunos ejemplos de cómo puede utilizar las opciones de ajuste en función del patrón de tráfico que se observa.

| Patrón de tráfico | Qué comprobar | Funciones disponibles para utilizar | Referencia |
|---|---|---|---|
| Una sola IP o un conjunto de IP identificables que envían un gran número de solicitudes | Si se trata de una sola IP, compruebe si hay algún análisis. Si no es legítimo, utilice el bloque de código de país o el bloque de IP con VCL normales. | Actualización de VCL<br>Bloques de código de país<br>Regla de bloque de señal específica | [Definir condiciones de regla](https://www.fastly.com/documentation/guides/next-gen-waf/rules/defining-rule-conditions/)<br>[Usar señales del sistema](https://www.fastly.com/documentation/guides/next-gen-waf/signals/using-system-signals/) |
| Ataques automatizados en puntos finales de API de REST sin la autenticación adecuada | Compruebe los extremos de la API y los extremos de ruta específicos. | Limitación de velocidad basada en:<br>IP<br>agentes de usuario<br>Región<br>Ruta | [Trabajando con reglas avanzadas de limitación de velocidad](https://www.fastly.com/documentation/guides/next-gen-waf/rules/working-with-advanced-rate-limiting-rules/) |
| Ataques de eliminación de caché mediante parámetros de consulta manipulados | Compruebe si la eliminación de la caché se debe a cambios filtrados en los parámetros de consulta o navegación, como `?size=9&color=red`. | Desafío del explorador o desafío dinámico | [Tipos de desafío](https://www.fastly.com/documentation/guides/security/client-challenges/how-client-challenges-work/#challenge-types) |
| Rastreadores de IA no deseados o recuperadores que acceden al contenido | Compruebe si el tráfico está etiquetado como rastreador de IA, bot verificado, etc. | Bloquear según señal etiquetada con `sigsci_tags` | [Usando señales del sistema](https://www.fastly.com/documentation/guides/next-gen-waf/signals/using-system-signals/) |

>[!NOTE]
>
>**escaparates sin encabezado.** Si la tienda está alojada o es entregada por un proveedor de tienda independiente, trabaje con ese proveedor para evaluar las capacidades de administración de bots y seguridad disponibles para las páginas de tienda. La seguridad avanzada se aplica al tráfico servido a través de su proyecto de infraestructura en la nube de Commerce.

## Preguntas más frecuentes

**¿La seguridad avanzada está disponible para todas las ofertas de Adobe Commerce?**

No. Solo está disponible para proyectos de Adobe Commerce en infraestructura en la nube (PaaS).

**¿Estará mi tienda completamente protegida en cuanto se habilite la seguridad avanzada?**

Obtendrá protección de línea de base y protección automática DDoS de nivel 7. Para que la administración de bots y la limitación de velocidad sean efectivas para su caso de uso, deben configurarse para su tienda. Consulte [Habilitar la seguridad avanzada es el primer paso](#enabling-advanced-security-is-the-first-step).

**¿Puedo cambiar la configuración yo mismo?**

Todavía no. Hoy, el soporte de Adobe Commerce realiza cambios de configuración a través de un ticket de asistencia. Adobe planea lanzar una interfaz de autoservicio en el módulo de Fastly para Adobe Commerce a principios de 2027.

**¿La seguridad avanzada reemplaza al firewall de aplicaciones web?**

No. Funciona junto con WAF y la protección DDoS de nivel 3 y 4 ya incluida con Commerce en la infraestructura en la nube.

**¿La Seguridad avanzada evita el fraude?**

No. La seguridad avanzada protege tu tienda del tráfico automatizado no deseado. No incluye la prevención del fraude en transacciones o pagos, por lo que debe utilizar una solución específica de prevención del fraude para ello.

**¿Puedo ver lo que está bloqueando Advanced Security?**

La actividad de las reglas de administración de bots y limitación de velocidad aparece en los registros de CDN reenviados a su cuenta de New Relic. Los detalles sobre el tráfico bloqueado por la protección DDoS de nivel 7 están disponibles en el Soporte técnico de Adobe Commerce bajo petición.

## Recursos adicionales

Consulte los siguientes recursos para obtener más información sobre la seguridad avanzada y las directrices de seguridad relacionadas.

### Seguridad avanzada

- [Seguridad avanzada de Adobe Commerce](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/cdn/advanced-security)
- [Solicitar seguridad avanzada](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/cdn/advanced-security#request-advanced-security)
- [Adobe Commerce Traffic Insights](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/monitor/new-relic/traffic-insights/overview)

### Directrices de seguridad relacionadas

- [Servicio Firewall de aplicaciones web (WAF)](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/cdn/fastly-waf-service)
- [Protección DDoS de nivel 3 y 4](https://experienceleague.adobe.com/es/docs/commerce-on-cloud/user-guide/cdn/fastly#ddos-protection)
- [Modelo de responsabilidad compartida](https://experienceleague.adobe.com/es/docs/commerce-operations/security-and-compliance/shared-responsibility)

### Asistencia

- [Enviar un ticket de asistencia de Adobe Commerce](https://experienceleague.adobe.com/es/docs/support-resources/adobe-support-tools-guide/adobe-commerce-support/adobe-commerce-help-center-user-guide#submit-ticket)

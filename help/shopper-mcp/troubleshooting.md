---
title: Solucionar problemas de Shopper MCP Server
description: Resuelva los problemas comunes del servidor de conexión, herramientas y herramientas personalizadas de Shopper MCP, y aprenda qué enviar a Adobe cuando necesite ayuda.
role: Admin, Developer
feature: Storefront, Integration
recommendations: noCatalog
source-git-commit: 8327f2d45cd404f4421e66a48fa8b05d74e328d4
workflow-type: tm+mt
source-wordcount: '324'
ht-degree: 0%
---

# Resolución de problemas

Utilice estas comprobaciones para resolver problemas comunes con las conexiones de Shopper MCP Server y los servidores de herramientas personalizadas.

## Conexión y herramientas {#connection}

| Síntoma | Cheques |
| --- | --- |
| Error de autenticación o validación del inquilino | Compruebe el extremo, el ID de entorno o inquilino y los encabezados específicos de la implementación. Para [!DNL Adobe Commerce] en infraestructura en la nube o local, confirme que la clave de API coincide con el entorno seleccionado. |
| La prueba de conexión falla | Compruebe el acceso a la red, las reglas del cortafuegos, la compatibilidad con TLS, la ruta del extremo, el formato de la solicitud y los encabezados requeridos. |
| Herramientas de búsqueda faltantes o fallidas | Confirme que [!DNL Live Search] está habilitado y que los datos del catálogo están disponibles. |
| Falta la herramienta Recommendations | Confirme que [!DNL Product Recommendations] está habilitado para el inquilino. |
| Productos o datos de tienda incorrectos | Compruebe el ID de entorno y los códigos de vista del sitio web, tienda y tienda. |
| Error de llamada al carro o cierre de compra | Confirme que la implementación es compatible con la herramienta, que los valores de dirección o carro de compras requeridos están presentes y, cuando corresponda, que `X-Magento-Admin-Endpoint` está establecido. |
| **[!UICONTROL OAuth 2.0 Clients]** o **[!UICONTROL Shopper MCP]** no aparecen en el menú Administración | Conceder los recursos de **[!UICONTROL Agentic Commerce]** al rol del usuario. Las funciones personalizadas no las reciben automáticamente. Consulte [Permisos de administrador](authentication.md#admin-permissions). |
| Faltan herramientas personalizadas en `tools/list` | Ejecute `php bin/onboard-custom-tools get` para confirmar el registro y `refresh` después de implementar los cambios de la herramienta. Ver [Registrar herramientas personalizadas](custom-tools/register.md). |

Para obtener la lista completa de encabezados, consulte [Conectarse al servidor MCP del comprador](connect.md#headers).

## Servidor de herramientas personalizadas {#custom-tools}

| Estado | Significado | Qué comprobar |
| --- | --- | --- |
| `401` | Falta el token de portador o está mal formado, o es un token no válido o caducado | Actualización del token |
| `503` | No se ha podido contactar con IMS | Vuelva a intentarlo y compruebe el estado de la red o IMS. |
| `500` | Error inesperado del servidor | Los registros de acciones |

Para ver los registros de acciones, enumere las activaciones recientes y abra la que desee. El servidor registra el motivo del rechazo de IMS en el nivel `info`.

```bash
aio rt activation list
aio rt activation logs <activation-id>
```

Si cambia `.env` o el código de herramienta, ejecute `aio app deploy` de nuevo.

## Contactar con Adobe {#contact}

Si el problema persiste, comuníquese con el representante de [!DNL Adobe Commerce] y comuníquele lo siguiente:

- El identificador de entorno
- El punto final
- La respuesta de error
- Un ejemplo de solicitud saneada

Redacte secretos y datos de clientes antes de enviarlos.

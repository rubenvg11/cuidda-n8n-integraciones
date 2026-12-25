# Checkpoint 4 · Integraciones avanzadas

**Cuidda · Recepción de familias por chat y por correo, con CRM, borradores y aviso al equipo**
Rubén Vásquez · Curso de n8n, CoderHouse

Cuidda conecta a familias de Trujillo (Perú) con personal de salud para cuidado a domicilio. Este flujo amplía el Manager del Módulo 3: conserva el chat, los dos Workers y la memoria, y suma una entrada por correo conectada a HubSpot, Gmail y Slack.

![Flujo completo](capturas/lienzo.png)

## Conexiones activas

Sección *Credentials* de n8n con el CRM (HubSpot), la casilla de correo (Gmail) y el canal del equipo (Slack). Las tres usan nodos nativos y OAuth2.

![Credenciales en n8n](capturas/credenciales.png)

| Conexión | Para qué se usa | Permisos |
|---|---|---|
| HubSpot | Buscar, crear y actualizar contactos | `oauth`, `crm.objects.contacts.read`, `crm.objects.contacts.write`, `crm.schemas.contacts.read` |
| Slack | Publicar en `#cuidda-solicitudes` | `chat:write`, `channels:read` |
| Gmail | Leer los correos del alias y crear borradores | Los que n8n pide por defecto (ver [Límites conocidos](#límites-conocidos)) |

## Recorrido de un correo

![Rama de correo](capturas/rama-correo.png)

1. El trigger lee solo lo que llega al alias de Cuidda, no toda la casilla.
2. Un IF descarta los correos automáticos.
3. Se busca al remitente en la memoria del Módulo 3.
4. El agente clasifica el correo, extrae los datos y redacta una respuesta. No tiene herramientas, así que no puede escribir en ningún sistema.
5. Un Set limpia y valida los datos. Si es publicidad o el remitente no es válido, el flujo termina.
6. Se busca el contacto en HubSpot. Si existe, se actualiza. Si no, se crea.
7. Se deja un borrador en Gmail, se guarda la memoria y se avisa en Slack.

## Los cuatro nodos clave

**① IF anti auto-reply · `[E2]`**
Va justo después del trigger. Revisa el asunto (*Auto-reply*, *Automatic reply*, *Out of office*, *Undeliverable* y sus equivalentes en español), el remitente (`no-reply@`, `noreply@`, `mailer-daemon@`, `postmaster@`) y la cabecera `Auto-Submitted`. Evita el bucle infinito entre dos respuestas automáticas y corta antes de gastar tokens.

**② Look up antes de Create · `[E9]` y `[E10]`**
Busca el correo en HubSpot antes de escribir, para evitar el duplicado (Error 409). `[E11]` actualiza solo el teléfono y el último mensaje, sin pisar el nombre. `[E12]` crea el contacto.

**③ Create Draft · `[E13]`**
La operación es *Create Draft*, no *Send*. Una persona revisa el texto y decide si lo envía. El Worker 2 también pasó de enviar a dejar borrador.

**④ Set de limpieza · `[E6]` y `[E15]`**
`[E6]` deja `From`, `Subject`, `BodyText` y los datos extraídos, recorta los textos y comprueba el formato del correo. `[E15]` arma el mensaje de Slack en un solo campo: al canal no llegan el correo, el teléfono ni el cuerpo del mensaje.

## Prueba de regresión

Las pruebas de correo usan mensajes ficticios fijados en el trigger. El resto de los nodos se ejecutó contra las cuentas reales.

| Caso | Resultado |
|---|---|
| Familia nueva pide cuidado | Se creó el contacto en HubSpot y el borrador en Gmail |
| La misma familia escribe con otro teléfono | Se actualizó el contacto, sin duplicarlo |
| Respuesta automática "Fuera de la oficina" | Se detuvo en `[E3]` en 164 ms, sin usar el modelo |
| Correo de publicidad | Se detuvo en `[E8]`, sin tocar el CRM |
| Recorrido completo hasta Slack | Terminó en 9 s y el aviso llegó al canal |
| Consulta por el chat del Módulo 3 | Respondió, dejó el borrador y avisó en Slack |

El trigger de Gmail se probó aparte con un correo real, para confirmar que entrega los campos que usa el flujo.

**Recorrido completo**
![Ejecución completa](capturas/prueba-correo.png)

**Correo automático detenido**
![Auto-reply detenido](capturas/prueba-auto-reply.png)

**Un solo contacto en HubSpot, con el teléfono actualizado**
![Contacto en HubSpot](capturas/hubspot.png)

**Avisos en Slack**
![Avisos en Slack](capturas/slack.png)

**El chat del Módulo 3 sigue funcionando**
![Prueba del chat](capturas/prueba-chat.png)

## Archivos

| Archivo | Contenido |
|---|---|
| `checkpoint4_ruben_vasquez.json` | Flujo principal, el entregable |
| `worker1_extraer_y_validar.json` | Worker 1, que usa la rama de chat |
| `worker2_redactar_borrador.json` | Worker 2, que usa la rama de chat |

## Cómo importarlo

1. En n8n, crea un workflow vacío y elige *Import from File*. Importa los tres JSON, cada uno en su propio workflow.
2. Asigna tus credenciales de HubSpot, Gmail, Slack, Google Sheets y Anthropic. Los JSON no incluyen claves.
3. En los nodos `[5]` y `[8]`, vuelve a elegir el Worker 1 y el Worker 2, porque sus ID cambian en cada instalación.
4. Reemplaza `REEMPLAZAR-CON-EL-ID-DE-TU-GOOGLE-SHEET`, `REEMPLAZAR-CON-TU-CORREO@ejemplo.com` y `REEMPLAZAR-CON-TU-ALIAS@ejemplo.com`.
5. La hoja necesita la pestaña `memoria` con estas columnas: `Session_ID`, `Nombre del usuario`, `Fecha de actualización`, `Resumen consolidado`, `Estado del caso` y `Datos clave`. El Worker 1 escribe además en `solicitudes`.
6. En Slack, crea el canal `cuidda-solicitudes` o cambia el nombre en `[E16]` y `[16b]`.

Para que HubSpot acepte solo los cuatro permisos de la tabla, n8n se inició con la variable `CREDENTIALS_OVERWRITE_DATA`, porque por defecto pide más.

## Límites conocidos

- **HubSpot:** el nodo de n8n tiene una sola operación de escritura, *Create or Update*. Por eso `[E11]` y `[E12]` usan la misma operación y se diferencian en los campos que escriben.
- **Gmail:** la credencial usa los permisos por defecto de n8n, más amplios de lo necesario. Se pueden reducir a `gmail.modify` con la opción *Custom Scopes*.
- **Un correo por revisión:** el trigger procesa un correo por minuto para no mezclar datos entre familias.
- **Sin publicar:** el flujo está inactivo. Falta probarlo activado, con correos reales de principio a fin.

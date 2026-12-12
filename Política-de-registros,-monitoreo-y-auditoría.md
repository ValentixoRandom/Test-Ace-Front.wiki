# Política de registros, monitoreo y auditoría (Backend)

## 1. Eventos registrados

| Acción (`accion=`) | Cuándo se registra | Nivel |
|---|---|---|
| `login` (resultado `exito`) | Inicio de sesión correcto | INFO |
| `login` (resultado `fallido`) | Campos vacíos, email inexistente, contraseña incorrecta o cuenta desactivada (campo `motivo=`) | WARNING |
| `registro_usuario` | Alta de una cuenta nueva | INFO |
| `acceso_sin_autenticar` | Petición sin credenciales a un recurso protegido (401) | WARNING |
| `token_invalido` | Token vencido, mal formado o falsificado (401) | WARNING |
| `acceso_denegado` | Usuario autenticado sin permiso para el recurso (403) | WARNING |
| `intento_cambio_privilegios` | Un usuario sin permisos intenta cambiar su propio `rol` o `is_active` | WARNING |
| `cambio_rol` | Cambia el rol de un usuario (edición del administrador o aprobación de solicitud de profesor) | WARNING |
| `cambio_estado_cuenta` | Se activa o desactiva una cuenta | WARNING |
| `cambio_password` | Se cambia una contraseña desde la gestión de usuarios (solo el hecho, nunca el valor) | WARNING |
| `crear_usuario`, `modificar_usuario`, `eliminar_usuario` | Gestión de usuarios hecha por un administrador | WARNING |
| `eliminar_cuenta_propia` | Un usuario elimina su propia cuenta | WARNING |
| `crear_solicitud_profesor` | Un usuario solicita el rol de profesor | INFO |
| `revisar_solicitud_profesor` | El administrador aprueba o rechaza una solicitud | WARNING |
| `modificar`, `eliminar` | Cambios sobre categorías, niveles o exámenes de otro usuario | WARNING |

Las modificaciones que un usuario hace sobre su propio contenido (por ejemplo, editar su propio examen) no se registran, para que el archivo conserve solo lo que interesa auditar.


## 2. Información que NO se registra

- Cuerpos de las peticiones. En las modificaciones solo se guardan los **nombres** de los campos cambiados.
- El email de un intento de login con una cuenta inexistente: se guarda un hash abreviado (`email_hash`) que permite detectar repeticiones sin conservar el dato.
- Los valores se sanitizan (sin saltos de línea y con largo máximo) para impedir la falsificación de líneas del registro.

## 3. Almacenamiento y protección

- Archivo: `back/logs/seguridad.log` en el servidor (PythonAnywhere). También se emite por consola.
- Rotación automática al llegar a 1 MB, conservando 5 archivos anteriores (`seguridad.log.1` a `.5`). La antigüedad que se conserva depende del volumen de actividad. [Indicar si el equipo exporta copias periódicas.]
- La carpeta `logs/` está en `.gitignore`: los registros no se suben al repositorio.
- El archivo contiene identificadores de usuario e IPs, por lo que solo accede a él quien tenga acceso a la cuenta del servidor. [Indicar quiénes.]
- Los cambios hechos desde el panel `/admin/` de Django además quedan en el historial propio de Django (tabla `django_admin_log`).

## 4. Monitoreo y auditoría

| Actividad | Frecuencia | Responsable |
|---|---|---|
| Revisión de eventos WARNING (fallos de login, accesos denegados, cambios de rol) | Semanal | [Lara, Pablo y Cristian responsables de seguridad del backend] |
| Revisión de acciones administrativas (`cambio_rol`, `eliminar_*`, `cambio_estado_cuenta`) comparándolas con lo que el equipo sabe que se hizo | Quincenal | [Leandro y Luciano] |
| Auditoría general: estado del archivo, rotación, que no aparezcan datos prohibidos | Mensual | [Lucía] |
| Revisión extraordinaria | Ante cualquier sospecha de acceso indebido o antes de una entrega/presentación | [Pablo] |

Indicadores que ameritan investigar:

- 5 o más `login` fallidos desde la misma IP o contra el mismo `recurso_id` en pocos minutos (posible fuerza bruta).
- Cualquier `intento_cambio_privilegios`.
- Un `cambio_rol` o `eliminar_usuario` que ningún integrante reconozca.
- Muchos `token_invalido` o `acceso_denegado` seguidos de un acceso exitoso.



Ante un incidente: anotar fecha, evento y usuarios involucrados, desactivar la cuenta afectada si corresponde, cambiar `MY_SECRET_KEY` si se sospecha filtración de tokens, y dejar constancia en la Wiki.

## 5. Limitaciones conocidas

- No hay bloqueo automático ni límite de intentos de login: el registro permite detectar un ataque, pero no lo frena.
- No se registran todavía los cambios sobre preguntas, opciones e intentos de examen.
- Los documentos de solicitudes de profesor (`/media/`) se sirven como archivos estáticos, por lo que sus accesos no quedan registrados.


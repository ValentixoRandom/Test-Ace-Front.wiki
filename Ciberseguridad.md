- ## [Plan de Seguridad](https://docs.google.com/document/d/1HM_ztGZIm83eSjkTcrJaQ6LiFvBWff9F/edit?usp=sharing&ouid=104832010654657698512&rtpof=true&sd=true)

- ## [Video de ciberseguridad](https://drive.google.com/file/d/1P-sVq3tNT2pszXjsbXSQy82s9LRAs0YJ/view?usp=sharing)

- ### Aspectos de ciberseguridad a considerar
>* Debido a fallos en graddle con dependencias para la implementación de un .env, la ip ha sido hardcodeada hasta encontrar una solución alternativa y más segura.
>* Durante la fase de desarrollo de la aplicación, la base de datos permitirá  todos los host (ALLOWED_HOSTS = ['*']). Dicha configuración sera modificada durante el deploy de la base de datos.

- ## Riesgos y vulnerabilidades trabajadas en el sprint 2:
| Riesgo / Vulnerabilidad Identificada | Categoría OWASP | Medida de Mitigación / Política Implementada | Frecuencia de Monitoreo / Auditoría | Responsable asignado |
| :--- | :--- | :--- | :--- | :--- |
| **1. Secretos y Credenciales expuestas en el código** | A02: Configuración incorrecta.<br>A04: Fallas Criptográficas | Uso estricto de variables de entorno (`.env`) en backend para `SECRET_KEY` y credenciales de BD. Exclusión de `.env` en `.gitignore`. | Antes de cada merge con develop. | Todo el equipo |
| **2. Exposición de modo depuración** | A02: Configuración incorrecta. | Desactivar `DEBUG` mediante variable de entorno (`os.getenv`). | Antes de realizar el deploy. | Lara Gele |
| **3. Falta de control de permisos por Modelo de BD en DRF** | A01: Pérdida de Control de Acceso.<br>A06: Diseño Inseguro.<br>A07: Autorización. | Asignación para cada integrante del equipo, cada uno debe proteger los modelos que ha utilizado de la base de datos con los permisos necesarios:<br>• **Leandro:** Modelo Usuarios (solo propio usuario o admin; prohíbe la autoasignación del rol admin).<br>• **Lucía:** Modelos Categorías y Niveles (creación/modificación exclusiva de Admin; lectura pública).<br>• **Cristian:** Modelo Exámenes (CRUD por creador y Admin; lectura pública).<br>• **Lara:** Modelos Preguntas, Opciones e Intentos Examen (CRUD restringido por creador/admin; intentos permitidos a anónimos/autenticados con atributo resultado protegido).<br>• **Luciano:** Modelo Respuestas de Usuario (vinculación al Intento del usuario autenticado).<br>• **Pablo:** Modelo Solicitud Docente (creación por usuario autenticado; estado y gestión exclusiva de Administradores). | Cada actualización de rama y testeo. | Cada desarrollador responsable de sus módulo asignado |

- ### Commits relativos a las soluciones aplicadas para ciberseguridad:
    - Lara Gele:
        - [Ajustes de ciberseguridad, se protege la secret_key y, debug se convierte en false](https://github.com/2do-anos-Cohorte-2025/simulador-examenes/commit/40319f3844c57f8d0862dd2a13d65670bfb16bf4).
        - [Ciberseguridad: se añaden las protecciones para los modelos: intentoExamen, Opcion y Pregunta.](https://github.com/2do-anos-Cohorte-2025/simulador-examenes/commit/e96cc5e63f93a4e59a115bf69494b13f1101f93b).
    - Lucía Abigail Chavez Sosa 
        - [Agrega restriciones a categoria y nivel](https://github.com/2do-anos-Cohorte-2025/simulador-examenes/commit/7797867a13e41241c556720e816aee8cc0c2107f).
        - [Elimina datos personales del modelo env](https://github.com/2do-anos-Cohorte-2025/simulador-examenes/commit/75d4ba4510c0799b7fb4bbe0adbc837daf44b396)
    - Pablo Valentín Sosa Luque
        - [Perfil: PATCH y DELETE; examenes: filtro mine=true](https://github.com/2do-anos-Cohorte-2025/simulador-examenes/commit/68c8d7267b2be2b4d9263a1b7075c10d607c2f78).
        - [Perfil CRUD y panel de examenes conectados a la API](https://github.com/2do-anos-Cohorte-2025/simulador-examenes/commit/5ae3575d69d4523a57d4f09fc4cc1f9651f325db).
    - Leandro Manuel Quiroga Perez
        - [Actualizo permisos de usuario y aplico correcciones en el panel admin](https://github.com/2do-anos-Cohorte-2025/simulador-examenes/commit/8ec51262794ca0d1a30c2428e5d01b6ee43293fe)
    - Luciano Nazareno Di Leo Rodriguez
        - [Restringe edición y borrado de respuestas a administradores](https://github.com/2do-anos-Cohorte-2025/simulador-examenes/commit/acc33c73dd639d3c4eef0dbdb83729f3f9da0e42)
        - [Filtra respuestas visibles según tipo de usuario,, se valida intento abierto y evita respuestas duplicadas](https://github.com/2do-anos-Cohorte-2025/simulador-examenes/commit/720e9ac345fb7d012b20dcdbf1c92a4adfa176a4).
    - Cristian Felipe Pasquevich 
        - ...


## Interrelación Ciberseguridad y Testing


### Políticas, monitoreo y responsables

| Política | Monitoreo / Auditoría (frecuencia) | Responsables | TC asociados |
|---|---|---|---|
| **Control de acceso por rol.** Cada funcionalidad solo debe ser visible y usable por los roles autorizados (administrador, profesor, estudiante). | Se ejecutan antes de cada entrega y cada vez que se modifiquen roles o permisos. | Leandro Manuel Quiroga Perez y Cristian Felipe Pasquevich, con revisión final del Scrum Master. | TC-ADM-01, TC-CE-06 |
| **Prevención de escalada de privilegios.** El backend debe ignorar campos como `rol`, `is_staff` o `is_superuser` enviados por el cliente y rechazar peticiones sin token válido. | Se ejecutan antes de cada release (merge a main). | Luciano Nazareno Di Leo Rodriguez y Pablo Valentín Sosa Luque, con revisión final del Scrum Master. | TC-R-13, TC-P-10 |
| **Validación de entradas.** Los datos ingresados por el usuario deben tratarse como texto simple y no deben comprometer la base de datos (SQL injection, HTML). | Se ejecuta una vez por semana y antes de cada entrega. | Luciano Nazareno Di Leo Rodriguez, con revisión final del Scrum Master. | TC-R-09 |
| **Integridad de los datos.** Los atributos calculados por el sistema (por ejemplo, el resultado de un intento) no pueden ser modificados por ningún usuario. | Se ejecuta antes de cada entrega. | Lara Gele, con revisión final del Scrum Master. | TC-IE-08 |
| **Protección de los datos del usuario y confirmación de acciones destructivas.** El borrado de información debe pedir confirmación previa y eliminar solo los datos del usuario involucrado. | Se ejecutan antes de cada entrega. | Lara Gele y Lucía Abigail Chavez Sosa, con revisión final del Scrum Master. | TC-IE-07, TC-ME-09 |

### Test Cases de Ciberseguridad

- **Lara Gele**
  - [TC-IE-07](https://docs.google.com/spreadsheets/d/1H28F6mse43veETeqWimiep322Pli-zCs/edit?gid=1710040107#gid=1710040107&range=A11)
    - Política: protección de datos del usuario y confirmación de acciones destructivas.
    - Qué verifica: al cancelar un intento de examen se muestra una advertencia, y al aceptar se borran de la base de datos el intento y las respuestas del usuario.
    - Prioridad: Media. Frecuencia: antes de cada entrega. Responsable: Lara Gele.
  - [TC-IE-08](https://docs.google.com/spreadsheets/d/1H28F6mse43veETeqWimiep322Pli-zCs/edit?gid=1710040107#gid=1710040107&range=A12)
    - Política: integridad de los datos.
    - Qué verifica: el atributo `resultado` de un intento no puede agregarse ni modificarse manualmente desde un endpoint (PATCH en Postman), sin importar el rol.
    - Prioridad: Alta. Frecuencia: antes de cada entrega. Responsable: Lara Gele.
- **Leandro Manuel Quiroga Perez**
  - [TC-ADM-01](https://docs.google.com/spreadsheets/d/1H28F6mse43veETeqWimiep322Pli-zCs/edit?gid=188286924#gid=188286924&range=A5)
    - Política: control de acceso por rol.
    - Qué verifica: un usuario con rol estudiante o profesor no ve el ítem "Panel de administración" en el menú del home.
    - Prioridad: Crítica. Frecuencia: antes de cada entrega y ante cambios de roles. Responsable: Leandro Manuel Quiroga Perez.
- **Luciano Nazareno Di Leo Rodriguez**
  - [TC-R-09](https://docs.google.com/spreadsheets/d/1H28F6mse43veETeqWimiep322Pli-zCs/edit?gid=349361852#gid=349361852&range=A13)
    - Política: validación de entradas.
    - Qué verifica: el registro con caracteres especiales (`Robert'); DROP TABLE Usuario;--`, `<b>Test</b>`) no rompe la app y se guarda como texto simple. La base sigue funcionando.
    - Prioridad: Media. Frecuencia: semanal y antes de cada entrega. Responsable: Luciano Nazareno Di Leo Rodriguez.
  - [TC-R-13](https://docs.google.com/spreadsheets/d/1H28F6mse43veETeqWimiep322Pli-zCs/edit?gid=349361852#gid=349361852&range=A17)
    - Política: prevención de escalada de privilegios.
    - Qué verifica: el registro no permite autoasignarse el rol de administrador enviando `rol`, `is_staff` e `is_superuser` en el pedido. El usuario queda como "estudiante" y sin permisos de staff.
    - Prioridad: Crítica. Frecuencia: antes de cada release (merge a main). Responsable: Luciano Nazareno Di Leo Rodriguez.
- **Cristian Felipe Pasquevich**
  - [TC-CE-06](https://docs.google.com/spreadsheets/d/1H28F6mse43veETeqWimiep322Pli-zCs/edit?gid=1363322050#gid=1363322050&range=A9)
    - Política: control de acceso por rol.
    - Qué verifica: un usuario con rol profesor puede crear un examen y este queda asociado a su usuario.
    - Prioridad: Alta. Frecuencia: antes de cada entrega. Responsable: Cristian Felipe Pasquevich.
- **Lucía Abigail Chavez Sosa**
  - [TC-ME-09](https://docs.google.com/spreadsheets/d/1H28F6mse43veETeqWimiep322Pli-zCs/edit?gid=306753841#gid=306753841&range=A13)
    - Política: confirmación de acciones destructivas.
    - Qué verifica: al elegir "Eliminar" en un examen aparece el cartel "¿Está seguro de que quiere eliminar este examen?" antes de borrar.
    - Prioridad: Alta. Frecuencia: antes de cada entrega. Responsable: Lucía Abigail Chavez Sosa.
- **Pablo Valentín Sosa Luque**
  - [TC-P-10](https://docs.google.com/spreadsheets/d/1H28F6mse43veETeqWimiep322Pli-zCs/edit?gid=1884381638#gid=1884381638&range=A14)
    - Política: prevención de escalada de privilegios y control de acceso.
    - Qué verifica: el endpoint `auth/perfil/` solo permite modificar nombre y apellido (ignora `rol`) y responde 401 a las peticiones sin token.
    - Prioridad: Crítica. Frecuencia: antes de cada release (merge a main). Responsable: Pablo Valentín Sosa Luque.

## Registros de seguridad

### Eventos registrados

Evento | Nivel | Datos registrados
-- | -- | --
Inicio de sesión exitoso | INFO | fecha y hora, usuario_id, rol, IP de origen
Inicio de sesión fallido: campos vacíos | WARNING | fecha y hora, IP
Inicio de sesión fallido: email inexistente | WARNING | fecha y hora, email ingresado, IP
Inicio de sesión fallido: contraseña incorrecta | WARNING | fecha y hora, usuario_id, IP
Inicio de sesión fallido: cuenta desactivada | WARNING | fecha y hora, usuario_id, IP

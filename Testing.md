# Testing, documentos y acceso a pruebas importantes 

Punto de entrada a la documentación de calidad y aseguramiento del software para el proyecto **Test Ace Movil**.

## Documentación del Proyecto y Trazabilidad

*  **[Plantilla de Test Cases](https://docs.google.com/spreadsheets/d/1tfuZI8POUWHQ0n45ICqw8kte-E-lZe5O/edit?usp=sharing&ouid=102085729744384585089&rtpof=true&sd=true)**
*  **[Plan de Pruebas](https://docs.google.com/document/d/1UAT1iOgd_5LhJMBZs6BhO98DqV8Enbn2/edit?usp=sharing&ouid=109040756806699165924&rtpof=true&sd=true)**
*  **[Tablero Kanban - Sprint 2](https://github.com/orgs/2do-anos-Cohorte-2025/projects/9)**
*  **[Issues de Accesibilidad en GitHub](https://github.com/2do-anos-Cohorte-2025/TestAce-movil/issues?q=is%3Aissue+label%3Aaccesibilidad)**
*  **[Issues de Pruebas unitarias en GitHub](https://github.com/2do-anos-Cohorte-2025/TestAce-movil/issues?q=is%3Aissue+label%3AUNIT)**
*  **[Informe de Accesibilidad](https://docs.google.com/document/d/13kAz006q7W8zI8F0QUiMXdk89GNkDa4bVvRJpl-uT5Y/edit?usp=sharing)**
*  **[Matriz de Trazabilidad](https://docs.google.com/spreadsheets/d/1DoXirFGAGGKb6_vAapRbMkBqWQSlwHQTX9JODYo52b8/edit?usp=sharing)**

## Estrategia de Automatización (Pirámide de Testing)

El proyecto sigue una estrategia basada en la Pirámide de Automatización para asegurar una suite eficiente, rápida y mantenible:
<img width="500" height="500" alt="imagen" src="https://github.com/user-attachments/assets/de23843c-d786-4b80-9f0d-4c76428812f5" />
### Justificación de la Estrategia:
1. **Pruebas Unitarias:** Se priorizó la cobertura de la lógica de negocio en múltiples activities y modelos para garantizar la usabilidad de la aplicación.
2. **Pruebas de Integración de Red:** Se aislaron las llamadas a la API consumidas por el repositorio utilizando `MockWebServer`, verificando la deserialización correcta del JSON y el manejo controlado de errores.
3. **Pruebas de UI (Cúspide de la pirámide):** Se automatizó el flujo crítico de interacción de usuario aplicando el patrón **Screen Object Model (POM)**. 

## Entornos y comandos de ejecución
Para poder compilar y ejecutar correctamente las pruebas unitarias locales (JVM) del proyecto, asegúrate de cumplir con el siguiente entorno:
* **JDK:** Versión 17 (requerida para la compilación del proyecto).
* **Entorno de desarrollo:** Android Studio (versión compatible con Gradle 8+).
* **Nivel de API:** Versión `Tiramisú` con SDK/API level `33` (Android 13).
* **Dispositivo / Emulador:** Dispositivo físico o AVD configurado para pruebas instrumentadas de UI (`androidTest`).


### Cómo ejecutar los tests

1. ### Tests Unitarios y de Integración de Red (JVM local):

    - **En Windows (PowerShell):**
       ```bash
       .\gradlew testDebugUnitTest

    - **En Windows (CMD):**
       ```bash
       gradlew testDebugUnitTest

    - **En macOS / Linux:**
       ```bash
       ./gradlew testDebugUnitTest

2. ### Tests Instrumentados de UI y Accesibilidad (Necesita Emulador/Dispositivo):

    - **En Windows / Linux / macOS:**
       ```bash
       ./gradlew connectedDebugAndroidTest
       

## Resultados y Reportes de Ejecución
- Pruebas de Caja Negra (Postman):
[Colección de Postman](https://github.com/ValentixoRandom/Test-Ace-Back/tree/develop/tests/api)
- Reporte de las Pruebas de Caja Negra (Newman):
[Reporte HTML de Newman](https://github.com/ValentixoRandom/Test-Ace-Back/blob/develop/tests/api/AUT-API-PVSL-2026-12-13-06-28-43-397-0.html)

- Evidencia de la colección creada: 
<br/>
<img width="1188" height="637" alt="image" src="https://github.com/user-attachments/assets/ada0bc8e-332f-4ecb-a936-3488082b0f12"/>


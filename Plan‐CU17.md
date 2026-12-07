## CU17 – Registrar la realización de una prueba

**Issue:** [#47](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/47)  
**Objetivo:** Comprobar que un médico puede registrar la realización de una prueba con cita vigente, que al volver a consultarla se conservan el estado y la fecha y hora de realización, y que los intentos rechazados dejan la solicitud intacta.

### Clases de equivalencia y valores límite

| Entrada o condición | Clase | Valores de prueba |
|---|---|---|
| Identificador positivo de una solicitud existente | Válida | `1`, primer identificador válido |
| Identificador menor o igual que cero | No válida | `-1` y `0`, adyacentes al primer valor válido |
| Identificador positivo de una solicitud inexistente | No válida | `99` con solo la solicitud `1` registrada |
| Solicitud con cita vigente | Válida | Estado `CITADA` |
| Solicitud sin cita vigente | No válida | Estado `PENDIENTE` |
| Solicitud cuya realización ya consta | No válida | Estados `REALIZADA` y `CON_INFORME` |
| Sesión del actor | Válida | Sesión autenticada con rol `MEDICO` |
| Sesión ausente, inválida o sin permiso | No válida | Sin sesión, sesión inválida y sesión válida con rol `ADMINISTRATIVO` |

### Casos de prueba

**Datos base ficticios:** solicitud `1` con cita vigente, sesión de médico y reloj del servidor fijado en `2026-12-07T10:15:00Z`. Cada caso prepara su propio registro y conserva esos datos salvo las variaciones indicadas.

| ID | Caso | Pasos y datos | Resultado esperado | Técnica |
|---|---|---|---|---|
| CP-CU17-01 | Registrar y volver a consultar | Registrar la realización de la solicitud `1`. Volver a consultarla por ID. | La operación y la consulta devuelven `REALIZADA` y `2026-12-07T10:15:00Z` como fecha de realización. La fecha original de solicitud se conserva. | Equivalencia y valor límite válido |
| CP-CU17-02 | Identificador fuera del límite | Intentar registrar la realización con `-1` y `0` en ejecuciones separadas. | `IllegalArgumentException`. La solicitud `1` sigue `CITADA` y sin fecha de realización. | Valores límite |
| CP-CU17-03 | Solicitud inexistente | Registrar la realización con el ID `99`. | `NoSuchElementException`. El ID sigue sin existir y la solicitud `1` conserva su estado y sus datos. | Equivalencia |
| CP-CU17-04 | Prueba sin cita vigente | Preparar la solicitud `1` en `PENDIENTE` y registrar la realización. | `IllegalStateException`. La solicitud sigue `PENDIENTE` y sin fecha de realización. | Equivalencia |
| CP-CU17-05 | Segundo intento de realización | Registrar la realización, avanzar el reloj e intentarlo de nuevo con el mismo ID. Probar también una solicitud en `CON_INFORME` con fecha de realización previa. | `IllegalStateException` en ambos escenarios. Se conservan el estado previo y la fecha original. | Equivalencia y conjetura de errores |
| CP-CU17-06 | Dos intentos simultáneos | Lanzar dos registros concurrentes sobre la misma solicitud `CITADA`, con instantes distinguibles. | Una operación tiene éxito y la otra se rechaza. La consulta devuelve `REALIZADA` con el instante de la operación que tuvo éxito. | Conjetura de errores |
| CP-CU17-07 | Acceso sin autorización | Intentar la operación sin sesión, con sesión inválida y con un administrativo autenticado. | Se deniega el acceso en cada ejecución. La solicitud sigue `CITADA` y sin fecha de realización. | Equivalencia |
| CP-CU17-08 | Realización después de asignar cita | Asignar una cita mediante CU23. Registrar la realización y consultar la solicitud en el registro compartido. | CU23 deja la solicitud `CITADA`. CU17 actualiza esa misma solicitud a `REALIZADA` y la consulta devuelve la fecha y hora registradas. | Integración y conjetura de errores |
| CP-CU17-09 | Realización después de cancelar cita | Asignar una cita, cancelarla mediante CU25 e intentar registrar la realización. | La operación se rechaza. La solicitud permanece `PENDIENTE` y sin fecha de realización. | Integración y equivalencia |

**Selección de datos.** El servicio de registro recibe un solo parámetro, `idSolicitud`. Sus valores se prueban directamente en CP-CU17-01 a CP-CU17-03. Para evaluar el estado se mantiene el ID `1` y se prepara cada estado por separado. En el punto de entrada se aplica *each use* a las variantes de sesión con una solicitud citada y un ID válido. Las secuencias de reintento, concurrencia, asignación y cancelación se ejecutan como casos específicos. CP-CU17-08 y CP-CU17-09 dependen de la integración con CU23 y CU25, respectivamente.

### Resultados de pruebas y cobertura

Pendiente de ejecutar las pruebas del CU17. Se añadirá la fecha, la referencia al commit o PR, los resultados de Surefire por módulo y la cobertura de líneas, instrucciones y ramas de JaCoCo. El umbral del proyecto es del 75 % de cobertura de líneas por módulo con código de producción.
**Issue:** #23  
**Objetivo:** Comprobar que cada acceso a datos clínicos queda registrado con usuario, paciente, tipo de dato, motivo y fecha, que el administrador puede consultarlo por paciente y por usuario (además de por rango temporal), y que los registros son inmutables y no se pueden borrar.

## Clases de equivalencia y valores límite

| Entrada o condición | Clase | Valores de prueba |
|---|---|---|
| Identificador de usuario informado | Válida | `med-01`, `admin-01`, `12345678Z` |
| Identificador de usuario ausente o en blanco | No válida | Campo omitido, `null`, cadena vacía, solo espacios (`" "`) |
| Identificador de paciente informado | Válida | `12345678Z`, ` 12345678z ` |
| Identificador de paciente ausente o en blanco | No válida | Campo omitido, `null`, cadena vacía, solo espacios (`" "`) |
| Tipo de dato clínico informado | Válida | `HISTORIAL_HCE`, `INFORME`, `IMAGEN_DICOM` |
| Tipo de dato clínico ausente o en blanco | No válida | Campo omitido, `null`, cadena vacía |
| Motivo del acceso informado | Válida | `"Consulta clínica"`, `"Revisión diagnóstica"` |
| Motivo del acceso ausente o en blanco | No válida | Campo omitido, `null`, cadena vacía |
| Rango temporal (`desde` / `hasta`) | Válida | `desde <= hasta`, límites iguales (`t2 == t2`) o filtros nulos |
| Rango temporal invertido o mal formado | No válida | `hasta < desde`, fecha no ISO-8601 (`"no-fecha"`) |
| Rol en consulta `GET /accesos-clinicos` | Válida | `Rol.ADMINISTRADOR` con token Bearer válido |
| Rol sin permisos o credencial inválida en `GET` | No válida | `Rol.MEDICO`, sin cabecera `Authorization`, token inválido |
| Operaciones de borrado o modificación | No válida | `DELETE /accesos-clinicos`, `PUT /accesos-clinicos`, `clear()`, `remove(0)` |
| Tamaño de petición HTTP `POST` | Válida / No válida | Válida: `<= 4096` bytes · No válida: `> 4096` bytes (4200 bytes) |

## Casos de prueba

Datos base ficticios: paciente `12345678Z` con entrada en `HceSimulada`, usuario médico `med-01` (`Rol.MEDICO`), paciente `12345678Z` (`Rol.PACIENTE`), otro paciente `99999999R` y administrador `admin-01` (`Rol.ADMINISTRADOR`). Cada caso empieza con el servicio de auditoría vacío, salvo cuando el propio caso registra entradas previas.

| ID | Caso | Pasos y datos | Resultado esperado |
|---|---|---|---|
| CP-CU36-01 | Registro automático de accesos a HCE (`HceAuditada`) | Consultar el historial de `12345678Z` con `med-01`, con el propio paciente y, aparte, con `admin-01` y `99999999R`. | Se registran los accesos autorizados (`autorizado=true`) y los intentos denegados (`autorizado=false` antes de relanzar `AccesoDenegadoException`). |
| CP-CU36-02 | Registro vía HTTP `POST` y consulta por paciente y usuario | Enviar `POST /accesos-clinicos` con `med-01` y `12345678Z` (`12345678Z` y `99999999R`). Consultar `GET` con `admin-01` filtrando por `paciente`, `usuario` y rango `desde`/`hasta`. | Cada registro devuelve HTTP `201`. Las consultas devuelven HTTP `200` únicamente con las entradas que cumplen los filtros. |
| CP-CU36-03 | Inmutabilidad e imposibilidad de borrado | Intentar `clear()` y `remove(0)` sobre las listas devueltas por el servicio y enviar `DELETE` y `PUT` a `/accesos-clinicos` con `admin-01`. | Las listas lanzan `UnsupportedOperationException`. El servidor devuelve HTTP `405` (`Allow: GET, POST`) y conserva intactos los registros. |
| CP-CU36-04 | Control de acceso en auditoría HTTP | Enviar `GET /accesos-clinicos` sin cabecera `Authorization`, con token inválido y con token de `Rol.MEDICO`. | Devuelve HTTP `401` (`WWW-Authenticate: Bearer`) sin credenciales válidas y HTTP `403` para usuarios no administradores. |
| CP-CU36-05 | Validación de datos obligatorios, rangos y tamaño | Probar campos nulos o en blanco, `id <= 0`, `hasta < desde`, fecha inválida, `autorizado=talvez`, fallo del `Clock` y cuerpo mayor de 4096 bytes. | Se rechaza cada caso (`IllegalArgumentException` / HTTP `400` / HTTP `413`) sin añadir ni alterar registros previos. |
| CP-CU36-06 | Consulta desde visor JavaFX (`AplicacionAccesosClinicos`) | Introducir filtros de paciente (`12345678Z`), usuario (`med01`) y rango horario en Monocle y pulsar «Consultar accesos». | Se envía `GET` con Bearer y parámetros codificados, mostrando los registros en `#txtResultadosAccesos` y `Auditoría actualizada` en `#lblEstado`. |
| CP-CU36-07 | Manejo de errores de permiso y conexión en JavaFX | Simular respuesta HTTP `403` y parada del servidor antes de pulsar «Consultar accesos». | Se muestra el mensaje de denegación o `Error de conexión con el servidor` en `#lblEstado` manteniendo operativa la interfaz. |

Alcance de la verificación: El registro automático de accesos a datos clínicos se verifica mediante el decorador `HceAuditada` sobre `ServicioHce` y el servidor HTTP `/accesos-clinicos`. La consulta del administrador se verifica tanto en el servicio y endpoint HTTP como en la interfaz JavaFX de solo lectura `AplicacionAccesosClinicos` (probada con Monocle).

## Evolución de resultados y cobertura

| Fecha | PR / Commit | Módulo | Tests | Fallos | Errores | Cobertura Sentencias | Cobertura Ramas | Incidencias |
|---|---|---|---|---|---|---|---|---|
| 07/12/2026 | PR #<NUM_PR> (`feature/CU36`) | `it03` | 22 | 0 | 0 | 89,19 % (231/259) | 81,82 % (108/132) | Ninguna |
| 07/12/2026 | PR #<NUM_PR> (`feature/CU36`) | `cliente` | 63 | 0 | 0 | 95,22 % (856/899) | 79,13 % (91/115) | Ninguna |

*(Ejecución completa del proyecto con `mvn -B clean verify`: 395 pruebas totales entre los 7 módulos con tests, 0 fallos, 0 errores y 0 omitidas).*

### Capturas de los informes 
* **Informe servidor surefire y JACOCO:**
*<img width="1538" height="218" alt="image" src="https://github.com/user-attachments/assets/410029c0-a580-49ed-8ac6-61af9dddef14" />*
*<img width="1214" height="261" alt="image" src="https://github.com/user-attachments/assets/68523af2-83a0-4004-bc7c-5be9abcb1d7e" />*

* **Informe cliente surefire y JACOCO:**
*<img width="1548" height="218" alt="image" src="https://github.com/user-attachments/assets/15e5d8bf-e7b8-4923-adf1-b808a7644bce" />*
*<img width="1200" height="253" alt="image" src="https://github.com/user-attachments/assets/584556f3-47f1-4306-99ca-b876a57c981f" />*



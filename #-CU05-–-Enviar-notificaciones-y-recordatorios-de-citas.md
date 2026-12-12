Issue: #41  
Objetivo: Comprobar que el sistema genera recordatorios para citas próximas vigentes, incluye la fecha, la hora y el tipo de prueba, excluye las citas canceladas y evita duplicar avisos al repetir la generación.

## Clases de equivalencia, valores límite y conjetura de errores

| Entrada o condición | Clase | Valores de prueba |
| :--- | :--- | :--- |
| Cita vigente en estado `CITADA` dentro de la ventana de antelación | Válida | Cita futura incluida en la ventana configurada |
| Cita fuera de la ventana de antelación | No válida para generar aviso | Cita posterior al límite de antelación |
| Estado de la solicitud | Válida | `CITADA` |
| Estado de la solicitud | No válida para generar aviso | `CANCELADA`, `PENDIENTE` o `REALIZADA` |
| Datos del recordatorio | Válida | DNI, fecha, hora y tipo de prueba informados a partir de la cita |
| Ejecución repetida para la misma cita | Conjetura de errores | Generar los recordatorios dos veces para la misma solicitud y hora |
| Ventana de antelación | No válida | `Duration.ZERO` |
| Transición de cancelación | Válida / no válida | `CITADA` a `CANCELADA`; intento de cancelar una solicitud `PENDIENTE` |

Criterio de combinación: Se comprueban por separado la generación para una cita próxima, la exclusión por estado, la deduplicación y la validación de la ventana de antelación.

## Casos de prueba

Datos base ficticios: Solicitud con paciente `12345678Z`, prueba `Resonancia`, hueco futuro y hora actual controlada (`2026-12-01T10:00`). La ventana de antelación se proporciona al servicio en cada ejecución.

| ID | Caso | Pasos y datos | Resultado esperado |
| :--- | :--- | :--- | :--- |
| CP-CU05-01 | Generación de recordatorio para cita próxima | Generar avisos para una cita en estado `CITADA` cuyo inicio está dentro de la ventana de un día. | Se crea un recordatorio con el DNI del paciente, la fecha, la hora de inicio y el tipo de prueba. |
| CP-CU05-02 | Cita fuera de la ventana | Incluir una cita `CITADA` con inicio posterior al límite de antelación. | No se genera ningún recordatorio para esa cita. |
| CP-CU05-03 | Exclusión de citas no vigentes | Incluir citas en estados `CANCELADA`, `PENDIENTE` y `REALIZADA`, todas dentro de la ventana. | No se genera ni registra ningún recordatorio. |
| CP-CU05-04 | Deduplicación de recordatorios | Ejecutar dos veces la generación para la misma cita, con la misma solicitud y hora. | La primera ejecución genera un recordatorio; la segunda no crea otro. El registro conserva un único aviso. |
| CP-CU05-05 | Validación de antelación | Invocar la generación con `Duration.ZERO`. | Se lanza `IllegalArgumentException`. |
| CP-CU05-06 | Transición a cita cancelada | Intentar cancelar una solicitud `PENDIENTE`; después, marcarla `CITADA` y cancelarla. | Se rechaza la cancelación desde `PENDIENTE`; la transición desde `CITADA` deja la solicitud en estado `CANCELADA`. |

Alcance de la verificación: Implementado en `it09` mediante `ServicioRecordatorios`, `RegistroRecordatorios` y `RecordatorioCita`. Las pruebas de CU05 están en `ServicioRecordatoriosTest` (4 pruebas); la transición a `CANCELADA` se verifica en `SolicitudPruebasTest` y en la prueba parametrizada de `ServidorSolicitudesTest`. La ventana de antelación la proporciona quien invoque el servicio. No se implementó ni probó el envío por correo, SMS u otro canal externo.

## Evolución de resultados y cobertura

| Fecha | PR / Commit | Módulo | Tests | Fallos | Errores | Cobertura Sentencias | Cobertura Ramas | Incidencias |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| 11/12/2026 | Verificación local (PR pendiente) | `it09` | 4 | 0 | 0 | JaCoCo: supera el umbral mínimo del 75% de líneas | No disponible | Ninguna en la ejecución final |

*(Ejecución de `mvn -B -pl it09 -am verify`: `BUILD SUCCESS`, 390 pruebas totales entre los módulos del reactor, 0 fallos, 0 errores y 0 omitidos. Los controles de cobertura JaCoCo se superaron.)*

## Capturas de los informes

<img width="1564" height="213" alt="image" src="https://github.com/user-attachments/assets/9885ee63-759f-4765-ac63-05f3d313243b" />
<img width="1316" height="105" alt="image" src="https://github.com/user-attachments/assets/f4e4d9e7-cfc1-4a68-84e1-93042fc2c1b6" />


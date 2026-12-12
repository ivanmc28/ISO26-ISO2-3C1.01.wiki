## Informe de Pruebas — CU07

**Issue:** #43

**Objetivo:** Comprobar que, al finalizar un informe, se registra un aviso para el paciente asociado a la solicitud; que únicamente ese paciente pueda consultar sus avisos y que el aviso no exponga contenido clínico.

---

### Clases de equivalencia, valores límite y conjetura de errores

| Entrada o condición | Clase | Valores de prueba |
| :--- | :---: | :--- |
| Informe en borrador con datos válidos | Válida | Informe asociado a una solicitud `REALIZADA`, token de médico autorizado y contenido clínico informado |
| Informe sin borrador | No válida | Solicitud `REALIZADA` sin informe que pueda finalizarse |
| Finalización del informe | Válida | Informe finalizado correctamente y solicitud en estado `CON_INFORME` |
| Identidad del paciente | Válida | Token SSO con rol `PACIENTE` e identidad asociada al DNI de la solicitud |
| Identidad sin asociación a paciente | No válida | Usuario con rol `PACIENTE` sin DNI asociado |
| Rol al consultar el buzón | No válida | Token de médico u otro rol distinto de `PACIENTE` |
| Privacidad del aviso | Válida | Aviso con identificador de solicitud y fecha de disponibilidad, sin contenido clínico |
| Reintento de la operación | Válida | Finalizar/notificar nuevamente la misma solicitud; debe conservarse un único aviso |

> **Criterio de combinación:** Se aplica *Each Use* para aislar los fallos de finalización, permisos y asociación de identidad; se combina el caso válido con las comprobaciones de privacidad y deduplicación.

---

### Casos de prueba

**Datos base ficticios:** Médico autorizado, dos pacientes con tokens SSO distintos y solicitudes asociadas a sus DNI. El informe de prueba contiene el texto clínico ficticio `"Hallazgo clínico confidencial"`; se usa un reloj fijo para verificar la fecha del aviso.

| ID | Caso | Pasos y datos | Resultado esperado |
| :--- | :--- | :--- | :--- |
| **CP-CU07-01** | Finalización y creación del aviso | Consultar el buzón del paciente A; finalizar su informe mediante el servicio de `CU07`. | Antes de finalizar no hay aviso. Tras la finalización, la solicitud queda en `CON_INFORME` y se registra un aviso con ID y fecha, sin contenido clínico. |
| **CP-CU07-02** | Aislamiento entre pacientes | Finalizar un informe del paciente A; consultar el buzón con los tokens de A y B. | A ve su aviso y B no recibe avisos de la solicitud de A. |
| **CP-CU07-03** | Control de rol | Consultar el buzón usando un token de médico. | Se deniega el acceso con `AccesoDenegadoException`. |
| **CP-CU07-04** | Finalización fallida | Intentar finalizar una solicitud `REALIZADA` sin borrador de informe. | Se produce `IllegalStateException`; la solicitud permanece en `REALIZADA` y no se registra ningún aviso. |
| **CP-CU07-05** | Deduplicación | Ejecutar dos veces la operación sobre el mismo informe ya finalizado. | Se devuelve el mismo aviso y el buzón conserva una sola entrada. |
| **CP-CU07-06** | Identidad sin asociación | Consultar el buzón con un token `PACIENTE` cuya identidad no tiene DNI asociado. | Se deniega el acceso; no se consulta el buzón de otro paciente. |

> **Alcance de la verificación:** `CU07` se implementa en `it09` y usa el servicio de finalización de informes de `it10` y la autenticación SSO de `integracion`. No se incluyen entrega por correo/SMS ni interfaz HTTP o JavaFX para el buzón; los avisos se conservan en memoria.

---

### Evolución de resultados y cobertura

| Fecha | PR / Commit | Módulo | Tests | Fallos | Errores | Cobertura Sentencias | Cobertura Ramas | Incidencias |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| 12/12/2026 | Pendiente de crear (`feature/CU07`) | `it09` | 16 | 0 | 0 | 94,22% | 73,75% | Ninguna |

*Ejecución de `mvn -B -pl it09 -am verify` en `feature/CU07`: **BUILD SUCCESS**, 551 pruebas totales en el reactor, 0 fallos, 0 errores y 0 omitidas.*

---

### Capturas de los informes

No se adjuntan capturas en esta ejecución. La prueba automatizada específica de `CU07` contiene 6 casos; el módulo `it09` ejecutó 16 pruebas en total.
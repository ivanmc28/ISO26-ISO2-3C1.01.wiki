Issue: #42  
Objetivo: Comprobar que se genera un aviso con las instrucciones correspondientes al tipo de prueba cuando la cita tiene preparación configurada y se dispone de antelación suficiente, y que no se genera para pruebas sin preparación.

## Clases de equivalencia, valores límite y conjetura de errores

| Entrada o condición | Clase | Valores de prueba |
|---|---|---|
| Tipo de prueba con preparación configurada | Válida | Código registrado con instrucciones, por ejemplo `TAC_CRANEAL` → `Ayuno de 4 horas` |
| Tipo de prueba sin preparación | No genera aviso | Preparación omitida o configurada como `Sin preparación` |
| Código del tipo de prueba | Válida | Código que coincide con el catálogo, normalizado sin distinguir mayúsculas |
| Tipo de prueba desconocido | No genera aviso | Código que no aparece en la configuración |
| Estado de la solicitud | Válida | `CITADA` |
| Estado de la solicitud | No genera aviso | `PENDIENTE` u otro estado distinto de `CITADA` |
| Antelación mínima | Válida | Cita futura con al menos la duración mínima configurada; límite exacto incluido |
| Antelación insuficiente o cita pasada | No genera aviso | Cita a menos de la antelación mínima o con hora de inicio anterior a ahora |
| Ejecución repetida para la misma cita | Conjetura de errores | Generar avisos más de una vez para la misma solicitud y hora de cita |
| Antelación mínima inválida | No válida | `Duration.ZERO` |

**Criterio de combinación:** Se comprueban por separado la correspondencia con el catálogo, la presencia de instrucciones, el estado de la solicitud, los límites de antelación y la deduplicación.

## Casos de prueba

Datos base ficticios: paciente `12345678Z`, tipo de prueba `TAC_CRANEAL` con instrucciones `Ayuno de 4 horas` y hora actual controlada (`2026-12-01T10:00`). La antelación mínima se proporciona al servicio.

| ID | Caso | Pasos y datos | Resultado esperado |
|---|---|---|---|
| CP-CU06-01 | Generación de aviso con instrucciones | Configurar `TAC_CRANEAL` con `Ayuno de 4 horas` y generar el aviso para una cita `CITADA` a dos días vista, con antelación mínima de 24 horas. | Se registra un aviso para el paciente con el tipo de prueba, la fecha, la hora y las instrucciones configuradas. |
| CP-CU06-02 | Prueba sin preparación | Configurar `RX_TORAX` sin instrucciones y generar el aviso para una cita futura `CITADA`. | No se genera ningún aviso. |
| CP-CU06-03 | Límite de antelación | Generar avisos con antelación mínima de 24 horas para citas a 23 y 24 horas. | No se genera aviso para la cita a 23 horas; sí se genera para la cita exactamente a 24 horas. |
| CP-CU06-04 | Tipo desconocido, cita no vigente o pasada | Incluir un tipo no configurado, una solicitud `PENDIENTE` y una cita `CITADA` pasada. | No se generan avisos para ninguno de esos casos. |
| CP-CU06-05 | Deduplicación | Ejecutar dos veces la generación para la misma solicitud y hora de cita. | La primera ejecución registra el aviso; la segunda no duplica el registro. |
| CP-CU06-06 | Antelación mínima no válida | Invocar el servicio con `Duration.ZERO`. | Se lanza `IllegalArgumentException`. |

Alcance de la verificación: CU06 se implementa en `it09` mediante `ServicioAvisosPreparacion`, `AvisoPreparacion` y `RegistroAvisosPreparacion`. Las instrucciones se obtienen de `TipoPrueba.preparacionPrevia` en la configuración vigente. Las seis pruebas de CU06 están en `ServicioAvisosPreparacionTest`. El servicio registra avisos en memoria; el planificador periódico y el envío por un canal externo no están implementados.

## Evolución de resultados y cobertura

| Fecha | PR / Commit | Módulo | Tests | Fallos | Errores | Cobertura Sentencias | Cobertura Ramas | Incidencias |
|---|---|---|---:|---:|---:|---|---|---|
| 12/12/2026 | Verificación local en `feature/CU06` (PR pendiente) | `it09` | 10 (6 CU06, 4 CU05) | 0 | 0 | JaCoCo: supera el umbral mínimo del 75% de líneas | No disponible | Envío externo y planificación periódica pendientes |

*(Ejecución de `mvn -B -pl it09 -am verify`: `BUILD SUCCESS`, 407 pruebas totales entre los módulos del reactor, 0 fallos, 0 errores y 0 omitidas. Los controles de cobertura JaCoCo se superaron.)*


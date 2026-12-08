## CU16 – Consultar informes e imágenes de sus pacientes

**Issue:** [#46](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/46)  
**Objetivo:** Comprobar que un médico con relación asistencial consulta el informe finalizado de una prueba junto con sus imágenes asociadas, que se deniega el acceso a pacientes sin relación asistencial y a usuarios sin rol de médico, y que cada acceso queda registrado una sola vez en la auditoría, como autorizado o denegado, sin modificar solicitudes ni informes.

### Clases de equivalencia y valores límite

| Entrada o condición | Clase | Valores de prueba |
|---|---|---|
| Identificador positivo de una solicitud existente | Válida | `1`, primer identificador válido |
| Identificador menor o igual que cero | No válida | `-1` y `0`, inmediatamente por debajo del mínimo válido |
| Identificador positivo de una solicitud inexistente | No válida | `Long.MAX_VALUE`, con solo las solicitudes del escenario registradas |
| Sesión del actor | Válida | Médico autenticado |
| Sesión del actor | No válida | Token ausente (`null`), `""`, `"   "`, token desconocido y token revocado |
| Rol del actor | No válida | `PACIENTE`, `ADMINISTRATIVO` y `ADMINISTRADOR` |
| Relación asistencial con el paciente | Válida | Médico con relación con el paciente A |
| Relación asistencial con el paciente | No válida | Mismo médico con el paciente B, sin relación |
| Informe de la prueba | Válida | `FINALIZADO` y `FINALIZADO` con correcciones |
| Informe de la prueba | No válida | Informe ausente y `BORRADOR` |
| Imágenes asociadas a la prueba | Válida | `0`, `1` y `3` imágenes |
| DNI del paciente | Válida | `11111111A` y `" 11111111a "`, con espacios y minúscula |
| DNI del paciente | No válida | `null`, `""` y `"   "` |
| DNI de un paciente sin relación o desconocido | No válida | `22222222B`, sin relación, y `99999999Z`, inexistente |
| Paciente con relación asistencial | Válida | Con informes finalizados y sin informes finalizados (resultado vacío) |

### Casos de prueba

**Datos base ficticios:** paciente A (`11111111A`) y paciente B (`22222222B`). El médico `med-1` tiene relación asistencial con A y no con B. A tiene cuatro solicitudes: una `REALIZADA` sin informe, una con informe en `BORRADOR`, una `CON_INFORME` con informe `FINALIZADO` y otra `CON_INFORME` con un informe finalizado y corregido. B tiene una solicitud `CON_INFORME` con informe finalizado. RIS/PACS es un doble de prueba que guarda las imágenes por `idPrueba` y cuenta las llamadas recibidas. La auditoría usa el servicio de `it03` con un reloj controlado. Cada ejecución prepara su propio escenario y conserva estos datos salvo las variaciones indicadas.

| ID | Caso | Pasos y datos | Resultado esperado | Técnica |
|---|---|---|---|---|
| CP-CU16-01 | Consultar un informe con sus imágenes | `med-1` consulta la prueba finalizada de A, que tiene 3 imágenes. | Devuelve el informe `FINALIZADO` y las 3 imágenes. Queda un único registro autorizado con `med-1`, el DNI de A y el tipo `INFORME_PRUEBA`. | Equivalencia |
| CP-CU16-02 | Informe sin imágenes o con una sola | Preparar la prueba finalizada con 0 y con 1 imagen, en ejecuciones separadas, y consultarla. | Devuelve el informe con una lista vacía y con 1 imagen, respectivamente. Un registro autorizado en cada ejecución. | Valores límite |
| CP-CU16-03 | Consultar un informe corregido | `med-1` consulta la prueba con el informe finalizado y corregido. | Devuelve la versión vigente (la última corrección), con el autor y la fecha de finalización originales. | Equivalencia |
| CP-CU16-04 | No mezclar imágenes de otras pruebas | Guardar en RIS/PACS imágenes con `idPrueba` `"1"` y `"11"`. Consultar la prueba `1`. | Solo se devuelven las imágenes de `"1"`. | Conjetura de errores |
| CP-CU16-05 | Prueba sin informe finalizado | `med-1` consulta, en ejecuciones separadas, la prueba sin informe y la prueba en `BORRADOR`, ambas con imágenes en RIS/PACS. | `NoSuchElementException` y no se devuelve ninguna imagen. Queda un registro autorizado. El borrador y el estado de la solicitud no cambian. | Equivalencia y conjetura de errores |
| CP-CU16-06 | Médico sin relación asistencial | `med-1` consulta la prueba finalizada de B. | `AccesoDenegadoException`. Queda un registro denegado con `med-1` y el DNI de B. RIS/PACS no recibe ninguna llamada. | Equivalencia |
| CP-CU16-07 | Usuario sin rol de médico | Consultar una prueba de A con sesiones `PACIENTE`, `ADMINISTRATIVO` y `ADMINISTRADOR`, en ejecuciones separadas. | `AccesoDenegadoException` y un registro denegado con el usuario de la sesión. RIS/PACS no recibe ninguna llamada. | Equivalencia |
| CP-CU16-08 | El rol prevalece sobre la relación asistencial | Un `ADMINISTRADOR` cuyo identificador tiene relación asistencial con A consulta una prueba de A. | `AccesoDenegadoException` y un registro denegado, aunque RIS/PACS sí permite el acceso a los administradores. | Conjetura de errores |
| CP-CU16-09 | Sesión ausente o inválida | Consultar con `null`, `""`, `"   "`, un token desconocido y un token revocado. | `AutenticacionException`. No se crea ningún registro de auditoría. | Equivalencia y conjetura de errores |
| CP-CU16-10 | Identificador fuera del límite | Consultar con `-1` y `0`, en ejecuciones separadas. | `IllegalArgumentException`. No se crea ningún registro de auditoría. | Valores límite |
| CP-CU16-11 | Solicitud inexistente | Consultar con `Long.MAX_VALUE`. | `NoSuchElementException`. No se crea ningún registro de auditoría. | Equivalencia |
| CP-CU16-12 | La consulta no tiene efectos | Consultar dos veces la misma prueba finalizada. | Ambas consultas devuelven el mismo resultado. La solicitud sigue `CON_INFORME`, el informe y su historial no cambian y hay exactamente dos registros autorizados. | Conjetura de errores |
| CP-CU16-13 | Resultado inmutable | Intentar añadir una imagen a la lista devuelta. | `UnsupportedOperationException`. Una nueva consulta devuelve las imágenes originales. | Conjetura de errores |
| CP-CU16-14 | Consultar los informes de un paciente | `med-1` consulta todos los informes de A. | Devuelve solo las 2 pruebas con informe finalizado, en orden de identificador y con sus imágenes. Queda un único registro autorizado. | Equivalencia |
| CP-CU16-15 | DNI con espacios y minúsculas | `med-1` consulta con `" 11111111a "`. | Mismo resultado que CP-CU16-14. | Conjetura de errores |
| CP-CU16-16 | Paciente sin informes finalizados | `med-1` consulta un paciente con relación asistencial cuyas pruebas no tienen informe finalizado. | Lista vacía y un registro autorizado. | Valores límite |
| CP-CU16-17 | Paciente sin relación asistencial | `med-1` consulta los informes de B. | `AccesoDenegadoException` y un registro denegado. RIS/PACS no recibe ninguna llamada. | Equivalencia |
| CP-CU16-18 | Paciente inexistente | `med-1` consulta `99999999Z`. | `AccesoDenegadoException` y un registro denegado. La respuesta no revela si el paciente existe. | Conjetura de errores |
| CP-CU16-19 | DNI ausente o en blanco | Consultar con `null`, `""` y `"   "`. | `IllegalArgumentException`. No se crea ningún registro de auditoría. | Equivalencia y valores límite |
| CP-CU16-20 | Rol o sesión no válidos en la consulta por paciente | Consultar los informes de A con una sesión `PACIENTE` y, aparte, con un token desconocido. | `AccesoDenegadoException` con un registro denegado, y `AutenticacionException` sin registro, respectivamente. | Equivalencia |
| CP-CU16-21 | No mezclar pacientes | Dar a `med-1` relación con A y con B. Consultar los informes de A. | Solo se devuelven los informes de A. | Conjetura de errores |

### Selección de datos

En `consultar` se aplica **pairwise con restricciones**. Influyen cuatro parámetros: rol (4 valores), relación asistencial (2), estado del informe (4) e imágenes (3). Probar todas las combinaciones daría 96 casos. *Each use* no garantizaría la interacción entre el rol y la relación asistencial, que es el principal riesgo del caso de uso (CP-CU16-08). Hay dos restricciones:

- Si se deniega el acceso, el estado del informe y las imágenes no influyen en el resultado. Por eso los casos denegados solo necesitan los pares rol × relación.
- Las imágenes solo influyen si el informe está finalizado.

| Comb. | Rol | Relación | Informe | Imágenes | Resultado esperado | Caso |
|---|---|---|---|---|---|---|
| C1 | `MEDICO` | Sí | `FINALIZADO` | 3 | Informe y 3 imágenes · autorizado | CP-CU16-01 |
| C2 | `MEDICO` | Sí | `FINALIZADO` | 0 | Informe y lista vacía · autorizado | CP-CU16-02 |
| C3 | `MEDICO` | Sí | `FINALIZADO` | 1 | Informe y 1 imagen · autorizado | CP-CU16-02 |
| C4 | `MEDICO` | Sí | Corregido | 0 | Versión vigente y lista vacía · autorizado | CP-CU16-03 |
| C5 | `MEDICO` | Sí | Corregido | 1 | Versión vigente y 1 imagen · autorizado | CP-CU16-03 |
| C6 | `MEDICO` | Sí | Corregido | 3 | Versión vigente y 3 imágenes · autorizado | CP-CU16-03 |
| C7 | `MEDICO` | Sí | Sin informe | 3 | `NoSuchElementException` · autorizado | CP-CU16-05 |
| C8 | `MEDICO` | Sí | `BORRADOR` | 1 | `NoSuchElementException` · autorizado | CP-CU16-05 |
| C9 | `MEDICO` | No | `FINALIZADO` | 3 | Denegado · registro denegado | CP-CU16-06 |
| C10 | `PACIENTE` | Sí | `FINALIZADO` | 3 | Denegado · registro denegado | CP-CU16-07 |
| C11 | `PACIENTE` | No | `FINALIZADO` | 3 | Denegado · registro denegado | CP-CU16-07 |
| C12 | `ADMINISTRATIVO` | Sí | `FINALIZADO` | 3 | Denegado · registro denegado | CP-CU16-07 |
| C13 | `ADMINISTRATIVO` | No | `FINALIZADO` | 3 | Denegado · registro denegado | CP-CU16-07 |
| C14 | `ADMINISTRADOR` | Sí | `FINALIZADO` | 3 | Denegado · registro denegado | CP-CU16-08 |
| C15 | `ADMINISTRADOR` | No | `FINALIZADO` | 3 | Denegado · registro denegado | CP-CU16-07 |

C1–C6 cubren todos los pares de informe finalizado (normal o corregido) × imágenes. C7–C8 cubren los estados en los que no hay informe visible. C9–C15 cubren todos los pares rol × relación. La sesión, el identificador, el aislamiento entre pruebas y la ausencia de efectos (CP-CU16-04 y CP-CU16-09 a CP-CU16-13) se prueban aparte, con el resto de datos válidos: los errores de sesión e identificador se producen antes de llegar a estas combinaciones, y los demás son comprobaciones específicas.

En `consultarPorPaciente` se aplica **each use**. Solo varía el DNI. Cada valor seleccionado se prueba al menos una vez (CP-CU16-14 a CP-CU16-19). El rol y la sesión se prueban con un representante de cada clase (CP-CU16-20), porque los pares rol × relación ya quedan cubiertos en `consultar`, que aplica la misma autorización. CP-CU16-21 comprueba el aislamiento entre pacientes.

### Resultados de pruebas y cobertura

_Pendiente de ejecutar `mvn verify` tras la implementación (capturas de Surefire y JaCoCo de `it10`)._
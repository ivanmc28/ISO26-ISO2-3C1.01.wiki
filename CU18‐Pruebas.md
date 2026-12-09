# Diseño de pruebas · CU18 – Registrar incidencias durante una prueba

**Requisito:** RF18 · **Iteración:** 10 · **Módulo:** `it10` · **Issue:** #NN

## Comportamiento esperado

El médico anota las incidencias ocurridas durante la realización de una prueba y puede consultarlas después desde ella. `ServicioIncidencias` ofrece dos operaciones:

- `registrar(token, idSolicitud, descripcion)` añade una `IncidenciaPrueba(idSolicitud, descripcion, idAutor)` y la devuelve. El autor se obtiene de la sesión SSO. La solicitud conserva su estado y las incidencias anteriores.
- `consultar(token, idSolicitud)` devuelve una lista inmutable con las incidencias de la prueba en orden de registro. Si no hay ninguna, devuelve una lista vacía.

Ambas operaciones exigen una sesión válida con rol `MEDICO` y relación asistencial con el paciente de la prueba. Solo se puede registrar en `CITADA`, `REALIZADA` o `CON_INFORME`; consultar no depende del estado. Si una operación se rechaza, el registro de incidencias queda intacto.

Las comprobaciones se hacen en este orden (diagrama de secuencia del CU18):

1. Sesión → `AutenticacionException`
2. Rol `MEDICO` → `AccesoDenegadoException`
3. ID positivo → `IllegalArgumentException`
4. Descripción con texto (solo al registrar) → `IllegalArgumentException`
5. La solicitud existe → `NoSuchElementException`
6. Relación asistencial → `AccesoDenegadoException`
7. Estado distinto de `PENDIENTE` (solo al registrar) → `IllegalStateException`

La descripción se guarda tal cual la escribe el médico, sin recortar los espacios.

**Escenario común de las pruebas:**

| Elemento | Datos |
|---|---|
| Paciente A | Solicitudes 1 `PENDIENTE`, 2 `CITADA`, 3 `REALIZADA` y 4 `CON_INFORME` |
| Paciente B | Solicitud 5 `CITADA` |
| `med-1` | Médico con relación asistencial con A |
| `med-2` | Médico con relación asistencial con A y con B |
| `med-3` | Médico con relación asistencial solo con B |
| Otros roles | Una sesión de `PACIENTE`, una de `ADMINISTRATIVO` y una de `ADMINISTRADOR` |

## Bloque 1 · Almacén `IncidenciasEnMemoria`

| ID | Regla | Entradas y precondiciones | Resultado esperado | Técnica |
|---|---|---|---|---|
| CP18-01 | Prueba sin incidencias | Almacén vacío, `listarPorSolicitud(1)` | Lista vacía | Equivalencia |
| CP18-02 | Orden de registro | Guardar tres incidencias de la solicitud 1 | Se devuelven las tres en el orden de guardado | Equivalencia |
| CP18-03 | Aislamiento entre pruebas | Incidencias intercaladas de las solicitudes 1 y 2 | Cada solicitud recibe solo las suyas, en orden | Conjetura de errores (mezclar pruebas) |
| CP18-04 | Lista inmutable | Intentar añadir a la lista devuelta | `UnsupportedOperationException`. El almacén no cambia | Conjetura de errores (exponer la colección interna) |
| CP18-05 | Incidencias repetidas | Guardar dos veces la misma incidencia | Se conservan las dos | Conjetura de errores (almacenar en un `Set`) |

## Bloque 2 · `ServicioIncidencias.registrar`

| ID | Regla | Entradas y precondiciones | Resultado esperado | Técnica |
|---|---|---|---|---|
| CP18-06 | Alta válida en cada estado admitido | `t-med1` en la solicitud 2 (`CITADA`), 3 (`REALIZADA`) y 4 (`CON_INFORME`) | Devuelve la incidencia con el ID, la descripción y el autor `med-1`. Aparece al consultar | Equivalencia (una clase por estado) |
| CP18-07 | Descripción mínima | Descripción `"a"` | Se registra | Valores límite (1 carácter) |
| CP18-08 | Descripción sin recortar | `"  Paciente se mueve  "` | Se guarda exactamente igual | Conjetura de errores |
| CP18-09 | Descripción inválida | `null`, `""`, `" "`, `"\t\n"` | `IllegalArgumentException`. Sin incidencias nuevas | Equivalencia y valores límite (0 caracteres, solo espacios) |
| CP18-10 | ID no positivo | `0`, `-1`, `Long.MIN_VALUE` | `IllegalArgumentException`. El registro no cambia | Valores límite (1 sería el primer valor válido) |
| CP18-11 | Solicitud inexistente | ID `999` | `NoSuchElementException` | Equivalencia |
| CP18-12 | Solicitud `PENDIENTE` | Solicitud 1 | `IllegalStateException`. Sigue `PENDIENTE` y sin incidencias | Equivalencia y transición de estado |
| CP18-13 | Sesión ausente o inválida | Token `null`, `""`, `" "`, `"t-caducado"` | `AutenticacionException`. El registro no cambia | Equivalencia |
| CP18-14 | Rol distinto de `MEDICO` | `t-pac`, `t-adtvo`, `t-admin` en la solicitud 3 | `AccesoDenegadoException`. El registro no cambia | Equivalencia (una clase por rol) |
| CP18-15 | Sin relación asistencial | `t-med3` en la solicitud 3 (paciente A) | `AccesoDenegadoException`. El registro no cambia | Equivalencia |
| CP18-16 | El estado no cambia | Registrar en las solicitudes 2, 3 y 4 | Mantienen `CITADA`, `REALIZADA` y `CON_INFORME` | Conjetura de errores (cambiar de estado por error) |
| CP18-17 | Varias incidencias y autores | `med-1` y `med-2` registran en la solicitud 3 | Se conservan las dos, cada una con su autor y en orden | Conjetura de errores (sobrescribir o perder el autor) |
| CP18-18 | Precedencia de errores | Token inválido con ID `0`; rol `PACIENTE` con ID `999`; ID `0` con descripción en blanco | `AutenticacionException`, `AccesoDenegadoException` e `IllegalArgumentException` | Conjetura de errores (orden de las comprobaciones) |

## Bloque 3 · `ServicioIncidencias.consultar`

| ID | Regla | Entradas y precondiciones | Resultado esperado | Técnica |
|---|---|---|---|---|
| CP18-19 | Consulta en cualquier estado | `t-med1` en las solicitudes 1 a 4 sin incidencias | Lista vacía en las cuatro, también en `PENDIENTE` | Equivalencia (una clase por estado) |
| CP18-20 | Consulta tras registrar | Dos incidencias en la solicitud 3 | Las dos, en orden de registro | Equivalencia |
| CP18-21 | Lista inmutable y fija | Consultar, intentar modificar la lista y registrar otra incidencia | La modificación lanza `UnsupportedOperationException`. La lista obtenida antes no cambia | Conjetura de errores |
| CP18-22 | Mismas reglas de acceso | Sesión inválida, cada rol distinto de `MEDICO`, `t-med3` en la solicitud 3, IDs `0`, `-1` y `999` | `AutenticacionException`, `AccesoDenegadoException`, `IllegalArgumentException` y `NoSuchElementException` | Equivalencia y valores límite |
| CP18-23 | Otro médico con relación | `t-med2` consulta la solicitud 3 con una incidencia de `med-1` | La ve, con el autor `med-1` | Equivalencia |

## Combinación de datos

`registrar` tiene cuatro parámetros: la sesión, el ID, la descripción y el estado de la solicitud. Cada valor inválido se prueba por separado, con el resto de parámetros válidos (CP18-09 a CP18-15). Así, si se lanza una excepción, solo puede deberse a ese valor. CP18-18 cubre a propósito la interacción entre valores inválidos, porque el contrato fija el orden de las comprobaciones.

Entre los valores válidos solo hay un valor de sesión (un médico con relación) y un ID por estado, así que las combinaciones reales son *estado × descripción válida*. Aplicamos **each use**: cada estado admitido y cada representante de la descripción válida aparece al menos una vez. **Pairwise** no aporta nada, porque las reglas del contrato no hacen depender la descripción del estado.

| Combinación | Estado | Descripción | Resultado esperado | Casos |
|---|---|---|---|---|
| C1 | `CITADA` (2) | `"Paciente se mueve durante la adquisición"` | Registrada, estado sin cambios | CP18-06, CP18-16 |
| C2 | `REALIZADA` (3) | `"a"` | Registrada, estado sin cambios | CP18-06, CP18-07, CP18-16 |
| C3 | `CON_INFORME` (4) | `"  Paciente se mueve  "` | Registrada tal cual, estado sin cambios | CP18-06, CP18-08, CP18-16 |

En `consultar` solo varían el estado y la existencia de incidencias. Se prueban los cuatro estados directamente (CP18-19), y los casos con incidencias en CP18-20, CP18-21 y CP18-23.

## Estado tras un error

En cada caso de rechazo de los bloques 2 y 3 se comprueba que `consultar` devuelve las mismas incidencias que antes de la operación fallida. En CP18-12 se comprueba, además, que el estado de la solicitud sigue siendo `PENDIENTE`.

## Resultado de los tests
<img width="1123" height="111" alt="image" src="https://github.com/user-attachments/assets/8c397ce7-55c0-4a2f-875b-a2d04371352c" />

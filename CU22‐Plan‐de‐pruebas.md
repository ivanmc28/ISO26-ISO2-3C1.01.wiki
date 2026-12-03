# Diseño de pruebas · CU22 – Dar de baja pacientes

**Requisito:** RF22 · **Iteración:** 4 · **Estado:** diseño previo a la implementación

## Comportamiento esperado

Admisión busca al paciente por DNI, revisa su ficha y confirma la baja. La baja cambia el estado del paciente y conserva sus datos y el historial de cambios que ya tenía. La ficha sigue siendo consultable y su DNI continúa reservado. Una segunda baja se rechaza sin modificar el registro.

Si Admisión cancela la confirmación, el paciente conserva su estado. Un paciente dado de baja queda inhabilitado para nuevas citas. Las citas que ya existían se conservan.

## Bloque 1 · Servicio de baja y registro compartido

Las pruebas de este bloque se implementarán en `servidor/src/test/java/pacientes`. Cada prueba prepara su propio registro. En los rechazos se comprobará el estado posterior además de la excepción.

| ID | Regla | Escenario y precondiciones | Resultado esperado | Técnica |
|---|---|---|---|---|
| CP22-01 | Baja de un paciente activo | Registrar a A y solicitar su baja con el DNI exacto. | La baja termina correctamente. A sigue siendo localizable y está de baja. | Equivalencia |
| CP22-02 | Conservación de ficha e historial | Registrar a A y B. Modificar un dato de A mediante CU21 para generar un cambio. Guardar la ficha y el historial justo antes de dar de baja a A. | Los cinco datos de A y todas las entradas previas del historial se conservan. B sigue activo con sus datos intactos. | Conjetura de errores: detectar borrados, pérdida de historial o cambios sobre otra ficha |
| CP22-03 | Normalización del DNI | Registrar a A como `12345678Z` y pedir la baja con ` 12345678z `. | La variante identifica a A y cambia su estado a baja. | Conjetura de errores: detectar una búsqueda que omite la normalización |
| CP22-04 | DNI obligatorio | Probar por separado `null` y una cadena de espacios, con A activo. | `IllegalArgumentException`. A sigue activo y el historial conserva las mismas entradas. | Equivalencia |
| CP22-05 | Frontera entre DNI vacío y no vacío | Probar `""` con A activo. En otra ejecución, registrar un paciente con DNI sintético `Z`, admitido por las validaciones actuales, y solicitar su baja con `Z`. | El DNI vacío produce `IllegalArgumentException` y conserva el registro. El DNI de un carácter permite dar de baja al paciente registrado. | Valores límite: longitudes 0 y 1 para la regla de texto obligatorio |
| CP22-06 | Paciente inexistente | Pedir la baja con un DNI no registrado mientras A sigue activo. | `NoSuchElementException`. No aparece una ficha para ese DNI y se conservan los datos, el estado y el historial de A. | Equivalencia |
| CP22-07 | Baja repetida | Dar de baja a A y repetir la operación con el mismo DNI. | La segunda operación produce `IllegalStateException`. A sigue de baja con la misma ficha y el mismo historial que tras la primera. | Equivalencia y conjetura de errores |
| CP22-08 | DNI reservado tras la baja | Dar de baja a A e intentar dar de alta a otra persona con una variante normalizada del mismo DNI. | El alta se rechaza por duplicado. Se conserva la ficha de A en estado de baja y su historial. | Conjetura de errores: detectar que la baja libera el DNI o que el alta sobrescribe la ficha |
| CP22-09 | Elegibilidad para nuevas citas | Consultar la elegibilidad de A antes y después de su baja. Consultar también la de un DNI inexistente. | A es elegible mientras está activo y deja de serlo tras la baja. El DNI inexistente tampoco es elegible. | Equivalencia y transición de estado |

**Selección de datos.** La baja recibe un único dato variable, el DNI. Se prueban directamente los valores de CP22-01 y CP22-03 a CP22-07. El estado del paciente se prepara como precondición: activo para CP22-01 y CP22-03, inexistente para CP22-06 y de baja para CP22-07. Un DNI ausente carece de ficha asociada, por lo que se comprueba su rechazo con un paciente de control activo. CP22-02, CP22-08 y CP22-09 conservan las secuencias necesarias para verificar efectos sobre otras operaciones.

## Bloque 2 · Operación HTTP en `ServidorAdmision`

Contrato propuesto. La operación recibe el DNI y usa la sesión Bearer del SSO. La baja requiere el rol administrativo. Los códigos de respuesta siguen el patrón de CU21, con `403` para una sesión válida sin el permiso necesario.

| ID | Regla | Escenario y precondiciones | Resultado esperado | Técnica |
|---|---|---|---|---|
| CP22-10 | Baja autorizada | Sesión administrativa válida y DNI de A activo. | HTTP `200`. Una consulta posterior sigue recuperando la ficha de A y el registro confirma que está de baja. El historial previo se conserva. | Equivalencia |
| CP22-11 | Datos de búsqueda obligatorios | Sesión administrativa válida y DNI omitido o vacío, en ejecuciones separadas. | HTTP `400`. Las fichas y el historial conservan su estado previo. | Equivalencia |
| CP22-12 | Paciente inexistente | Sesión administrativa válida y DNI no registrado. | HTTP `404`. Se conserva el registro previo. | Equivalencia |
| CP22-13 | Baja repetida por HTTP | Sesión administrativa válida y DNI de A ya dado de baja. | HTTP `409`. A sigue de baja y su ficha e historial se conservan. | Equivalencia |
| CP22-14 | Sesión obligatoria | DNI de A activo, primero sin token y después con un token inválido. | HTTP `401` en ambos casos. A sigue activo y su historial se conserva. | Equivalencia |
| CP22-15 | Permiso de Admisión | Sesión válida con un rol sin permiso de baja y DNI de A activo. | HTTP `403`. A sigue activo y su historial se conserva. | Equivalencia y conjetura de errores: detectar que se acepta cualquier sesión autenticada |

**Combinaciones.** Se usa *each use*. CP22-10 a CP22-13 mantienen la sesión administrativa válida y varían el DNI o el estado de la ficha. CP22-14 y CP22-15 mantienen un DNI válido y activo y varían la sesión. Así, cada ejecución permite identificar qué condición produjo el rechazo. El límite de longitud del DNI ya se prueba en CP22-05.

## Bloque 3 · Confirmación en JavaFX

| ID | Regla | Escenario y precondiciones | Resultado esperado | Técnica |
|---|---|---|---|---|
| CP22-16 | Seleccionar al paciente antes de darlo de baja | Abrir la pestaña Baja sin cargar ninguna ficha. | La acción de baja está deshabilitada y se envían cero peticiones de baja. | Conjetura de errores |
| CP22-17 | Confirmación obligatoria | Cargar a A, pulsar «Dar de baja» y cancelar el diálogo. | El diálogo identifica a A. Cancelar envía cero peticiones de baja y A sigue activo. | Equivalencia |
| CP22-18 | Confirmación sobre la ficha mostrada | Cargar a A, pulsar «Dar de baja» y confirmar. | Se envía una única petición con el DNI de A y se muestra el resultado del servidor. | Equivalencia y conjetura de errores |
| CP22-19 | Invalidar una selección anterior | Cargar a A y buscar después un DNI inexistente. | Se muestra el error de búsqueda y se deshabilita la baja. Se envían cero peticiones de baja sobre A. | Conjetura de errores: detectar el uso de una ficha anterior |

**Combinaciones.** Se usa *each use* para cubrir los estados relevantes de la pantalla y las dos respuestas del diálogo. Cancelar y confirmar se prueban con una ficha cargada. Los escenarios sin ficha o con una búsqueda fallida comprueban que la acción no está disponible.

## Bloque 4 · Integración con la asignación de citas

| ID | Regla | Escenario y precondiciones | Resultado esperado | Técnica |
|---|---|---|---|---|
| CP22-20 | Paciente activo elegible | A está activo y se solicita una cita con datos válidos y un hueco libre. | Se registra la cita y se ocupa el hueco correspondiente. | Equivalencia |
| CP22-21 | Paciente de baja inhabilitado para citas nuevas | A tiene una cita previa. Se le da de baja y se intenta asignarle otra cita válida en un hueco libre. | La nueva cita se rechaza, el hueco sigue libre y la cita previa se conserva. | Equivalencia y conjetura de errores |

**Selección de datos.** Solo se varía el estado relevante del paciente. Los demás requisitos para asignar la nueva cita se mantienen válidos para aislar el motivo del rechazo. Estas pruebas deberán ejecutar la operación real de CU23 cuando esté disponible. CP22-09 comprueba la regla en el registro.

## Ejecución e informe

Cada prueba JUnit Jupiter conservará el ID de la tabla. Para los rechazos del servicio se usará `assertThrows` y se comprobará después el estado del registro. Las variantes de una misma regla, como DNI nulo o en blanco, podrán ejecutarse con pruebas parametrizadas.

Tras implementar cada bloque se ejecutará `mvn verify` desde la raíz. En Surefire se anotarán pruebas ejecutadas, fallos, errores y omitidas. En JaCoCo se comprobará al menos un 75 % de cobertura de líneas por módulo Maven con código de producción y se recogerá también la cobertura de instrucciones y ramas.

<img width="972" height="169" alt="image" src="https://github.com/user-attachments/assets/e60c7382-3372-493a-8cd1-01a7a7075596" />
<img width="924" height="130" alt="image" src="https://github.com/user-attachments/assets/a4c46dd1-2480-4149-84dd-3781b5575909" />


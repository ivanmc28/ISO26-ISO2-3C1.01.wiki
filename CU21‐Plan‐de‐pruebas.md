# CU21 · Plan de pruebas · Modificar los datos de pacientes

**Iteración:** 4  
**Trazabilidad:** RF21, [issue #25](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/25), [PR #72](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/72) y decisión D-015.  
**Detalle:** [Diseño completo de pruebas en el repositorio](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/22eaf13/docs/pruebas/CU21.md).

## Objetivo y alcance

Verificar que el personal de Admisión puede localizar una ficha por su DNI y modificar sus cinco datos: DNI, nombre, apellido, edad y teléfono. Si cambia el DNI, la ficha debe recuperarse por el nuevo y el anterior debe quedar libre. Cada modificación correcta registra el usuario de la sesión y la fecha del servidor. Ante un rechazo se conservan las fichas y el historial.

## Casos de prueba

| Casos | Escenario y datos | Resultado esperado | Técnica |
|---|---|---|---|
| CP21-01 a CP21-03 y CP21-10 | Ficha existente, datos válidos y DNI conservado o sustituido por uno libre. Probar espacios exteriores y minúsculas | Se guardan los cinco datos. Si cambia el DNI, se actualiza la clave y se libera la anterior | Equivalencia y conjetura de errores |
| CP21-04 a CP21-06 y CP21-08 | DNI actual inexistente o ausente, datos obligatorios inválidos o DNI de otra ficha | Se rechaza la modificación y se conservan las fichas e historial | Equivalencia y conjetura de errores |
| CP21-07 | Edades `-1`, `0` y `1`, con el resto de datos válidos | Se rechaza `-1` y se aceptan `0` y `1` | Valores límite |
| CP21-09 y CP21-11 | Modificar los objetos fuera del registro o efectuar un cambio válido tras un rechazo | La ficha almacenada queda protegida y el cambio posterior puede completarse | Conjetura de errores |
| CP21-12 a CP21-18 | Reloj fijo, cambios sucesivos, usuario ausente, consultas del historial y fallo del reloj | Los cambios correctos se registran en orden con los DNI, el usuario y la hora del servidor. Los rechazos conservan el estado y la consulta del historial es inmutable | Equivalencia, límite de cero cambios y conjetura de errores |
| CP21-19 a CP21-23 | GET y PUT con sesión válida o inválida, ficha existente o ausente y DNI libre o duplicado | Se verifican los códigos `200`, `401`, `404` y `409`. El autor del cambio se obtiene de la sesión | Equivalencia |
| CP21-24 a CP21-27 | Campos ausentes, edad inválida, formulario mal codificado, cuerpo de 4097 bytes, método o ruta no admitidos | Se verifican los códigos `400`, `413`, `405` o `404`, según el caso, y se comprueba que los rechazos conservan el estado | Equivalencia, valores límite y conjetura de errores |
| CP21-28, CP21-29, CP21-31 y CP21-35 | Abrir JavaFX, buscar una ficha, esperar la respuesta y guardar un DNI nuevo | Guardar se habilita tras cargar los cinco campos. La interfaz sigue respondiendo durante la petición y usa el DNI nuevo en el siguiente guardado | Equivalencia y conjetura de errores |
| CP21-30 y CP21-32 a CP21-34 | Búsqueda fallida, guardado rechazado, respuesta incompleta o fallo de conexión | Se muestra el error. Un rechazo recuperable conserva la edición. Si la ficha ha dejado de existir, hace falta buscarla de nuevo | Equivalencia y conjetura de errores |

## Selección y ejecución

Se aplicó *each use*. Se parte de un escenario válido y se varía cada entrada relevante por separado para identificar la causa de cada rechazo. Se mantienen los escenarios de varias operaciones para comprobar el cambio de DNI, la recuperación tras un error y el orden del historial.

Las pruebas automatizadas se ejecutan con JUnit Jupiter. En `servidor` se comprueban el registro, el historial y la API HTTP. En `cliente` se comprueban el cliente HTTP y el formulario JavaFX con Monocle. El 23/11/2026 también se comprobó manualmente el flujo de búsqueda y edición, el DNI duplicado, el nombre vacío y el fallo de conexión.

#### Capturas de Surefire y JaCoCo
<img width="973" height="66" alt="image" src="https://github.com/user-attachments/assets/6bdc0987-4e6d-49ae-b6e7-f1dec45a8044" />
<img width="935" height="42" alt="image" src="https://github.com/user-attachments/assets/6b717613-8d92-46c6-aafe-755a3f74e80f" />

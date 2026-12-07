## CU15 – Crear informes de las pruebas

**Issue:** [#45](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/45)  
**Objetivo:** Comprobar que un médico con acceso asistencial puede guardar y retomar el borrador de una prueba realizada, finalizarlo y corregirlo con trazabilidad. Verificar que la solicitud solo pasa a `CON_INFORME` al finalizar y que los intentos rechazados conservan los datos previos.

### Clases de equivalencia y valores límite

| Entrada o condición | Clase | Valores de prueba |
|---|---|---|
| Identificador positivo de una solicitud existente | Válida | `1`, primer identificador válido |
| Identificador menor o igual que cero | No válida | `-1` y `0`, inmediatamente por debajo del mínimo válido |
| Identificador positivo de una solicitud inexistente | No válida | `99`, con solo la solicitud `1` registrada |
| Estado de la solicitud para guardar un borrador | Válida | `REALIZADA` |
| Estado de la solicitud para guardar un borrador | No válida | `PENDIENTE` y `CITADA`, sin realización registrada. `CON_INFORME`, con informe ya finalizado |
| Informe al intentar finalizar | Válida | `BORRADOR` con texto clínico válido |
| Informe al intentar finalizar | No válida | Informe ausente, borrador con texto vacío o en blanco e informe ya `FINALIZADO` |
| Informe al intentar corregir | Válida | `FINALIZADO` |
| Informe al intentar corregir | No válida | Informe ausente o en `BORRADOR` |
| Texto al guardar un borrador | Válida | Texto parcial, cadena vacía `""` y espacios `"   "` |
| Texto al finalizar o corregir | Válida | `A`, un carácter distinto de espacio en blanco, y `Hallazgos revisados`, texto representativo |
| Texto al finalizar o corregir | No válida | `""`, cero caracteres, y `"   "`, solo espacios |
| Motivo de la corrección | Válida | `Corregir la descripción del hallazgo` |
| Motivo de la corrección | No válida | Motivo ausente, cadena vacía `""` y espacios `"   "` |
| Sesión del actor | Válida | Médico autenticado con acceso asistencial al paciente |
| Sesión o acceso del actor | No válida | Sin sesión, sesión inválida, rol `ADMINISTRATIVO` y médico autenticado sin acceso asistencial al paciente |

### Casos de prueba

**Datos base ficticios:** solicitud `1` en `REALIZADA`, fecha de realización `2026-12-07T10:15:00Z`, sin informe y con una sesión de médico con acceso asistencial. Cada ejecución prepara su propio registro y conserva estos datos salvo las variaciones indicadas. En las operaciones con fecha se usa un reloj controlado para distinguir la realización, la finalización y las correcciones.

| ID | Caso | Pasos y datos | Resultado esperado | Técnica |
|---|---|---|---|---|
| CP-CU15-01 | Guardar y retomar un borrador | Guardar texto parcial para la solicitud `1`. Recuperarlo por ID, editarlo y volver a consultarlo. | El texto se recupera desde la misma prueba. Sigue existiendo un único informe `BORRADOR` con la última edición y la solicitud sigue `REALIZADA`. | Equivalencia y valor límite válido |
| CP-CU15-02 | Guardar un borrador sin contenido clínico | Guardar `""` y `"   "` en ejecuciones separadas. | En ambos casos se guarda un `BORRADOR`, recuperable por ID, y la solicitud sigue `REALIZADA`. | Equivalencia y valor límite |
| CP-CU15-03 | Identificador fuera del límite | Intentar guardar un borrador con `-1` y `0` en ejecuciones separadas. | Ambos intentos se rechazan. La solicitud `1` conserva su estado y fecha de realización y sigue sin informe. | Valores límite |
| CP-CU15-04 | Solicitud inexistente | Intentar guardar un borrador con ID `99`. | La operación se rechaza. El ID `99` sigue sin solicitud ni informe. Los datos de la solicitud `1` se conservan. | Equivalencia |
| CP-CU15-05 | Prueba sin realización registrada | Preparar la solicitud `1` en `PENDIENTE` y en `CITADA`, en ejecuciones separadas. Intentar guardar un borrador. | En ambos casos se rechaza la operación. La solicitud conserva su estado y sigue sin informe ni fecha de realización. | Equivalencia |
| CP-CU15-06 | Sesión o acceso sin autorización | Intentar guardar, finalizar y corregir con sesión ausente, sesión inválida, rol administrativo y médico sin acceso asistencial. Preparar el estado adecuado para cada operación. | Se deniega cada operación. Se conservan el estado y los datos de la solicitud, así como el contenido, estado e historial del informe si existe. | Equivalencia |
| CP-CU15-07 | Finalizar con contenido válido | Guardar un borrador con `A` y otro con `Hallazgos revisados`, en ejecuciones separadas. Finalizar y consultar la prueba. | El informe queda `FINALIZADO` y es recuperable como versión vigente. Se registran el médico y la fecha de finalización. La solicitud pasa a `CON_INFORME` y conserva la fecha de realización. | Equivalencia y valor límite válido |
| CP-CU15-08 | Finalizar con contenido vacío o en blanco | Guardar un borrador con `""` o `"   "` e intentar finalizarlo, en ejecuciones separadas. | Se rechazan ambos intentos. El borrador conserva su contenido y la solicitud sigue `REALIZADA` con su fecha de realización. | Valores límite y equivalencia |
| CP-CU15-09 | Finalizar sin borrador | Intentar finalizar la solicitud `1` sin informe previo. | La operación se rechaza. La solicitud sigue `REALIZADA` y no se crea un informe. | Equivalencia |
| CP-CU15-10 | Repetir la finalización o sobrescribir un informe finalizado | Finalizar un informe y, en ejecuciones separadas, intentar finalizarlo otra vez o guardar un borrador para la misma solicitud. | Ambos intentos se rechazan. Se conservan el contenido, autoría, fecha de finalización e historial. La solicitud sigue `CON_INFORME`. | Equivalencia y conjetura de errores |
| CP-CU15-11 | Corregir con historial | Un segundo médico con acceso asistencial corrige el informe con texto y motivo válidos. Hacer una segunda corrección con contenido e instante distintos. | La última versión es la vigente. Se conservan completas las versiones anteriores y cada corrección registra el médico, el instante y el motivo correspondientes. La solicitud sigue `CON_INFORME`. | Equivalencia y conjetura de errores |
| CP-CU15-12 | Corregir con datos incompletos | Con texto válido, intentar corregir con motivo ausente, vacío o en blanco. Con motivo válido, repetir con texto vacío y en blanco. | Se rechaza cada variante. Se conservan exactamente la versión vigente, el historial y el estado `CON_INFORME`. | Equivalencia y valores límite |
| CP-CU15-13 | Corregir sin informe finalizado | Intentar corregir con texto y motivo válidos en dos escenarios: solicitud sin informe y solicitud con `BORRADOR`. | Ambos intentos se rechazan. La solicitud sigue `REALIZADA` y se conserva la ausencia de informe o el borrador previo, según el escenario. | Equivalencia |
| CP-CU15-14 | Recuperar el informe de la prueba correcta | Preparar dos pruebas del mismo paciente con IDs distintos. Dejar una en borrador y finalizar y corregir la otra. Consultar el informe finalizado vigente de cada prueba. | Solo la segunda prueba devuelve un informe finalizado y su contenido corresponde a la última corrección de esa misma prueba. El borrador sigue recuperable para su edición. | Conjetura de errores |
| CP-CU15-15 | Crear un informe tras registrar la realización | Registrar una prueba `CITADA` mediante CU17. Guardar y finalizar su informe mediante CU15 usando el mismo ID y registro de solicitudes. | CU17 deja la solicitud `REALIZADA`. CU15 guarda el borrador en esa misma solicitud y al finalizar la deja en `CON_INFORME`, con la fecha de realización original. | Integración y conjetura de errores |

**Selección de datos.** Se aplica *each use* por operación. Cada valor seleccionado se prueba al menos una vez en la operación correspondiente. En CP-CU15-01, CP-CU15-03 y CP-CU15-04 se varía el identificador con el resto de datos válidos. En CP-CU15-07, CP-CU15-08 y CP-CU15-12 se aísla el campo de texto o motivo que se está comprobando. Se prueban las variantes de acceso en las tres operaciones de escritura porque cada una debe aplicar la autorización. Las combinaciones de estado, reintento, historial y pertenencia a la prueba se comprueban con casos específicos. CP-CU15-15 se verifica al reunir ambas implementaciones. CP-CU15-14 comprueba los datos que entregará CU15 al CU16, cuya consulta de imágenes y auditoría se verificarán con el propio CU16.

### Resultados de pruebas y cobertura

Pendiente de ejecución. Registrar fecha y commit o PR, pruebas ejecutadas, fallos, errores y omitidas, y cobertura de líneas, instrucciones y ramas en cada módulo modificado. Adjuntar las capturas de Surefire y JaCoCo e indicar si cada módulo modificado alcanza el mínimo del 75 % de cobertura de líneas. Enlazar las issues de fallos que se abran.
_Diseño, código y pruebas de estos casos de uso elaborados con ayuda de IA._

| Caso | Entrada | Resultado esperado |
|---|---|---|
| CU01-P01 | Citas propias, ajenas y una que empieza ahora | Solo las propias futuras, ordenadas |
| CU01-P02 | Rol incorrecto o sin usuario | Acceso denegado |
| CU02-P01 | Confirmar dos veces | La segunda se rechaza |
| CU02-P02 | Cita ajena, pasada o inexistente | No encontrada |
| CU03-P01 | Petición de cambio con motivo, repetida | Registrada; la repetida se rechaza |
| CU03-P02 | Motivo nulo, vacío o en blanco | Rechazada |
| CU04-P01 | Petición de cancelación con motivo | Registrada para Admisión |
| CU04-P02 | Motivo nulo, vacío o en blanco | Rechazada |
| CU09-P01 | Una incidencia y una encuesta | Ambas registradas |
| CU09-P02 | Puntuación 1 y 5, texto de 500 caracteres | Aceptadas |
| CU09-P03 | Puntuación 0 y 6 | Rechazadas |
| CU19-P01 | Solicitudes de dos médicos | Solo las del médico autenticado |
| CU19-P02 | Periodo sin datos | Cero solicitudes, sin espera media |
| CU41-P01 | Datos de varios médicos y pacientes | Totales globales |
| CU41-P02 | Usuario que no es administrador | Acceso denegado |

Técnicas: clases de equivalencia y valores límite. Las pruebas están automatizadas con JUnit 6.
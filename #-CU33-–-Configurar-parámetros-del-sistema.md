Issue: #20  
Objetivo: Comprobar que el administrador puede configurar los parámetros del sistema (tipos de prueba, protocolos, horarios, políticas de citación y prioridades) validando cada dato antes de guardarlo, aplicando los cambios únicamente a los elementos creados a partir de ese momento y registrando quién realizó cada modificación.

## Clases de equivalencia, valores límite y conjetura de errores

| Entrada o condición | Clase | Valores de prueba |
| :--- | :--- | :--- |
| Categorías válidas del sistema | Válida | `TipoPrueba`, `Protocolo`, `Horario`, `PoliticaCitacion`, `PrioridadParametro` con valores correctos |
| Campos de texto obligatorios (`codigo`, `modalidad`, `equipoSala`, `idUsuario`) | No válida | Campo omitido, `null`, cadena vacía o solo espacios (`"   "`) |
| Duración en `TipoPrueba` | Válida | `1`, `480` (valores límite), valores intermedios positivos |
| Duración en `TipoPrueba` fuera de rango | No válida | `0`, `-1`, `481` (valores límite) |
| Franja horaria, día y capacidad en `Horario` | Válida | `horaFin > horaInicio`, día laborable válido, capacidad en `[1, 100]` |
| Franja horaria, día o capacidad inválidos en `Horario` | No válida | `horaFin == horaInicio`, `horaFin < horaInicio`, día `FESTIVO`, horas `null`, capacidad `0` o `101` |
| Reglas de `PoliticaCitacion` | No válida | `antelacionMinimaHoras = -1`, `antelacionMaximaDias = 0`, `antelacionMaximaDias * 24 < antelacionMinimaHoras`, `maxReprogramaciones = -1` o `21` |
| Nivel y plazo en `PrioridadParametro` y `Protocolo` | Válida | Nivel en `[1, 5]`, plazo en `[0, 365]`, textos informados |
| Nivel, plazo o textos inválidos en `PrioridadParametro` y `Protocolo` | No válida | Nivel `0` o `6`, plazo `-1` o `366`, textos en blanco |
| Autenticación y rol SSO | Válida | Cabecera `Authorization: Bearer <token>` con `Rol.ADMINISTRADOR` |
| Autenticación ausente o sin permisos suficientes | No válida | Sin cabecera `Authorization`, token inválido o token con `Rol.MEDICO` |
| Conjetura de errores e integridad del sistema | No válida | Invocar `clear()` sobre `InstantaneaParametros` o historial, parámetro `null`, fallo de `Clock`, cuerpo HTTP `> 4096 B`, método HTTP no permitido, ruta desconocida o fallo de conexión en JavaFX |

**Criterio de combinación:** Se aplica *Each Use* para aislar cada partición inválida y valor límite sin enmascarar errores, y combinación representativa (*Pairwise*) para los escenarios válidos de las cinco categorías a través de dominio, HTTP/SSO y JavaFX.

## Casos de prueba

Datos base ficticios: Usuarios con rol `ADMINISTRADOR` (`admin-01`, `admin-02`) y rol `MEDICO` (`med-01`) autenticados mediante `ServicioSso`, reloj controlado (`Clock`) y parámetros iniciales como `RX_TORAX` y prioridad `PREFERENTE`. Cada caso empieza con la configuración vacía, salvo cuando el propio caso indica una configuración previa.

| ID | Caso | Pasos y datos | Resultado esperado |
| :--- | :--- | :--- | :--- |
| CP-CU33-01 | Configuración válida de las 5 categorías | Guardar parámetros válidos de `TipoPrueba`, `Protocolo`, `Horario`, `PoliticaCitacion` y `PrioridadParametro` mediante `GestorParametrosSistema` como `admin-01`. | Se genera `InstantaneaParametros` con versión `5` y se registran `5` entradas en el historial con el autor y la fecha del servidor. |
| CP-CU33-02 | No retroactividad de los cambios | Obtener una instantánea tras configurar `RX_TORAX` y `PREFERENTE` con `admin-01`; modificar ambos parámetros con `admin-02` y obtener una segunda instantánea. | La instantánea previa conserva la duración y el plazo antiguos; la nueva refleja los valores actualizados y el historial guarda `valorAnterior` y `valorNuevo`. |
| CP-CU33-03 | Inmutabilidad de instantáneas e historial | Consultar los mapas de `InstantaneaParametros` y la lista de `consultarHistorialCambios()` e intentar ejecutar `clear()`. | Se lanza `UnsupportedOperationException` en ambos casos, impidiendo modificar las configuraciones emitidas o el historial. |
| CP-CU33-04 | Límites de duración y campos obligatorios en `TipoPrueba` | Probar duraciones en los límites `1` y `480` (válidos) y fuera de rango `0`, `-1`, `481`, así como `codigo`, `modalidad` o `equipoSala` nulos o en blanco. | Acepta el intervalo `[1, 480]` y lanza `IllegalArgumentException` con mensaje específico ante valores fuera de rango o campos vacíos. |
| CP-CU33-05 | Validación de `Horario`, `PoliticaCitacion`, `PrioridadParametro` y `Protocolo` | Enviar `horaFin <= horaInicio`, día `FESTIVO`, capacidad `0`/`101`, antelación mínima `-1`, incoherencia días/horas, reprogramaciones `-1`/`21`, nivel `0`/`6` y plazo `-1`/`366`. | Se lanza `IllegalArgumentException` en todos los casos inválidos sin alterar la versión ni añadir entradas al historial. |
| CP-CU33-06 | Conservación de estado ante error | Intentar registrar un parámetro `null`, con `idUsuario` en blanco o simulando un fallo en el reloj (`Clock`). | Se lanza la excepción correspondiente sin incrementar la versión ni modificar el historial existente. |
| CP-CU33-07 | Guardado y consulta HTTP como administrador | Realizar `POST /parametros` para las 5 categorías y `GET /parametros`, `GET /parametros?categoria=PRIORIDAD` y `GET /parametros/historial` con token `Rol.ADMINISTRADOR`. | Devuelve HTTP `201` en cada guardado, HTTP `200` en las consultas (incluyendo `"Sin cambios registrados"` cuando está vacío) y asocia la autoría al token SSO. |
| CP-CU33-08 | Control de acceso SSO y errores de protocolo HTTP | Enviar peticiones sin cabecera `Authorization`, con token inválido, con token `Rol.MEDICO`, datos mal formados, cuerpo `> 4096 B`, método no permitido y ruta desconocida. | Devuelve HTTP `401` (`WWW-Authenticate: Bearer`), `403`, `400`, `413`, `405` (con `Allow`) y `404` respectivamente sin mutar el estado. |
| CP-CU33-09 | Envío y consulta desde `ClienteConfiguracion` (HTTP asíncrono) | Invocar las operaciones asíncronas de `ClienteConfiguracion` para las 5 categorías y consultas frente a un servidor HTTP simulado (respuestas `200`, `201` y `500`). | Incluye `Authorization: Bearer`, codifica ruta y cuerpo correctamente y gestiona tanto respuestas exitosas como errores del servidor. |
| CP-CU33-10 | Formularios y consultas en JavaFX (`AplicacionConfiguracion`) | Interactuar en Monocle con las pestañas de las 5 categorías y `Historial`, simulando además respuesta HTTP `400` y fallo de conexión. | Actualiza `#lblEstado` y `#txtResultadoConsulta` con los resultados esperados y muestra mensajes controlados ante errores HTTP o de red. |

Alcance de la verificación: Implementado en `servidor` (`configuracion`, `configuracion.web`) y `cliente` (`configuracion`) conforme a D-017, cubierto por 25 pruebas automatizadas en JUnit 6 (`GestorParametrosSistemaTest`, `ServidorConfiguracionTest`, `ClienteConfiguracionTest` y `AplicacionConfiguracionTest` con Monocle).

## Evolución de resultados y cobertura

| Fecha | PR / Commit | Módulo | Tests | Fallos | Errores | Cobertura Sentencias | Cobertura Ramas | Incidencias |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| 04/12/2026 | PR #<NUM_PR> (develop) | `servidor` | 165 | 0 | 0 | 93,02% | 79,84% | Ninguna |
| 04/12/2026 | PR #<NUM_PR> (develop) | `cliente` | 51 | 0 | 0 | 95,32% | 73,33% | Ninguna |

*(Ejecución global de `mvn -B clean verify` en `feature/CU33`: `BUILD SUCCESS`, 278 pruebas totales entre todos los módulos, 0 fallos, 0 errores y 0 omitidas).*


### Capturas de los informes 
* **Informe servidor surefire y JACOCO:**
 *<img width="1570" height="231" alt="image" src="https://github.com/user-attachments/assets/dc22b237-48bf-4eef-a697-447e9e5487cf" />*
 *<img width="1227" height="201" alt="image" src="https://github.com/user-attachments/assets/1bc2ec11-9687-4364-8c51-609453e07b86" />*


* **Informe cliente surefire y JACOCO:**
 
 *<img width="1555" height="281" alt="image" src="https://github.com/user-attachments/assets/3b68c69a-961e-4122-b246-6f376e79ffb6" />*
 *<img width="1172" height="193" alt="image" src="https://github.com/user-attachments/assets/015a860b-ea6d-471f-8e5f-4c7000e76776" />*

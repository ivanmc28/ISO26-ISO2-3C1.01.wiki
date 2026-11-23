## CU20 – Dar de alta pacientes

**Issue:** #24  
**Objetivo:** Comprobar que Admisión puede registrar un paciente, que el sistema rechaza datos obligatorios ausentes y DNI duplicados, y que la ficha registrada se puede recuperar por DNI.

### Clases de equivalencia y valores límite

| Entrada o condición | Clase | Valores de prueba |
|---|---|---|
| DNI informado y sin registrar | Válida | `12345678Z` con el registro vacío |
| DNI ausente o en blanco | No válida | Campo omitido, cadena vacía, solo espacios |
| DNI ya registrado | No válida | `12345678Z` y ` 12345678z ` si ya existe `12345678Z` |
| Nombre, apellido o teléfono informados | Válida | `José`, `Gómez`, `600000000` |
| Nombre, apellido o teléfono ausentes o en blanco | No válida | Omitir cada campo por separado o introducir solo espacios |
| Edad entera mayor o igual a 0 | Válida | `0` (límite inferior), `1`, `32` |
| Edad negativa | No válida | `-1` |
| Edad ausente o no entera | No válida | Campo omitido, `abc`, `2,5` |

### Casos de prueba

**Datos base ficticios:** DNI `12345678Z`, nombre `José`, apellido `Gómez`,
edad `32` y teléfono `600000000`. Cada caso empieza con el registro vacío,
salvo cuando el propio caso indica un alta previa.

| ID | Caso | Pasos y datos | Resultado esperado |
|---|---|---|---|
| CP-CU20-01 | Alta válida y recuperación | Abrir el formulario, enviar los datos base y consultar el DNI en el servicio. | El formulario confirma el alta y el servicio devuelve la ficha con los cinco datos registrados. |
| CP-CU20-02 | Campo obligatorio ausente | Repetir el envío omitiendo un campo distinto cada vez. Para comprobar el servidor, enviar la petición directamente. | El servidor devuelve HTTP 400, indica el campo obligatorio y no registra la ficha. |
| CP-CU20-03 | Edad en el límite inferior | Enviar los datos base con edad `0`. | El alta se acepta y la ficha conserva la edad `0`. |
| CP-CU20-04 | Edad inválida | Repetir el envío con `-1`, `abc` y `2,5` en la edad. | El servidor devuelve HTTP 400 y no registra la ficha. |
| CP-CU20-05 | DNI duplicado | Registrar los datos base. Enviar otra alta con el mismo DNI y distinto nombre. Repetir con ` 12345678z `. | El servidor devuelve HTTP 409 en ambos intentos y conserva los datos de la ficha original. |

**Alcance de la recuperación:** La consulta por DNI se comprueba en el
servicio Java. La interfaz web de este incremento permite realizar el alta.

### Resultados de pruebas y cobertura · 23/11/2026

Ejecución de `mvn verify` sobre `feature/CU20-javafx`.
74 pruebas superadas, sin fallos ni errores.

**Cliente — informe de JaCoCo**

<img width="936" height="103" alt="Cobertura del cliente" src="https://github.com/user-attachments/assets/04420289-8b34-4899-95b2-6433a725b224" />

**Servidor — informe de JaCoCo**

<img width="985" height="117" alt="Cobertura del servidor" src="https://github.com/user-attachments/assets/9dbd4c4e-6a1f-4119-8be5-d528b0729b51" />
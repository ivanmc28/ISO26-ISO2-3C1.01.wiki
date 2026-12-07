**Issue:** #21  
**Objetivo:** Comprobar que el administrador puede crear y modificar roles con sus permisos, asignar roles a usuarios, que un usuario solo puede realizar las acciones permitidas por su rol y que los cambios se aplican en el siguiente acceso.

## Clases de equivalencia y valores límite

| Entrada o condición | Clase | Valores de prueba |
| :--- | :--- | :--- |
| Nombre del rol informado | Válida | `MEDICO`, `ADMISION`, `ADMINISTRADOR` |
| Nombre del rol ausente o en blanco | No válida | Campo omitido, `null`, cadena vacía, solo espacios (`" "`) |
| Lista de permisos informada | Válida | `VER_HISTORIAL,RECETAR`, `ALTA_PACIENTE` |
| Lista de permisos vacía o ausente | Válida | Campo omitido, cadena vacía (crea el rol sin permisos asociados) |
| Identificador de usuario informado | Válida | `user01`, `med01` |
| Identificador de usuario ausente o en blanco | No válida | Campo omitido, `null`, cadena vacía, solo espacios (`" "`) |
| Asignación de rol existente | Válida | `MEDICO` cuando ya ha sido creado previamente |
| Asignación de rol inexistente | No válida | `ROL_FANTASMA`, `NO_EXISTE` |

## Casos de prueba

**Datos base ficticios:** Rol `MEDICO` con permisos `VER_HISTORIAL,RECETAR`, rol `ADMINISTRADOR` con permisos `GESTIONAR_ROLES,AUDITORIA` y usuario `med01`. Cada caso empieza con el registro vacío, salvo cuando el propio caso indica una configuración previa.

| ID | Caso | Pasos y datos | Resultado esperado |
| :--- | :--- | :--- | :--- |
| CP-CU34-01 | Creación de rol, asignación y comprobación de permisos | Abrir el formulario, crear el rol `MEDICO` con los permisos base, asignarlo a `med01` y comprobar acciones en el servicio. | El servidor confirma cada operación con HTTP 201 y el servicio permite `VER_HISTORIAL` y `RECETAR`, rechazando acciones ajenas como `BORRAR_SISTEMA`. |
| CP-CU34-02 | Modificación de permisos de un rol existente | Crear el rol `ADMISION` con `ALTA_PACIENTE`, asignarlo a `user02` y volver a guardar el rol añadiendo `GESTIONAR_CITAS`. | El rol actualiza su lista de permisos y en el siguiente acceso `user02` ya tiene permitido `GESTIONAR_CITAS`. |
| CP-CU34-03 | Cambio de rol aplicado en el siguiente acceso | Asignar `MEDICO` a `med01` y posteriormente reasignarle el rol `ADMINISTRADOR`. | En el siguiente acceso `med01` pierde el permiso `RECETAR` y adquiere `GESTIONAR_ROLES`. |
| CP-CU34-04 | Campo obligatorio ausente o en blanco | Repetir el envío omitiendo o dejando en blanco el nombre del rol o el identificador de usuario. | El servidor devuelve HTTP 400, indica el campo obligatorio y no modifica el registro. |
| CP-CU34-05 | Asignación de un rol inexistente | Enviar la petición para asignar el rol `NO_EXISTE` al usuario `med01`. | El servidor devuelve HTTP 409, indica que el rol especificado no existe y el usuario permanece sin rol asignado. |

**Alcance de la verificación:** La comprobación de permisos por acción (`puedeRealizarAccion`) y la consulta del rol asignado se verifican directamente en el servicio Java. La interfaz web de este incremento permite crear o modificar roles y asignarlos a los usuarios.


## Evolución de resultados y cobertura

| Fecha | PR / Commit | Módulo | Tests | Fallos | Errores | Cobertura Sentencias | Cobertura Ramas | Incidencias |
| :--- | :--- | :--- | :---: | :---: | :---: | :---: | :---: | :--- |
| 23/11/2026 | PR #64 (`develop`) | `servidor` | 48 | 0 | 0 | 83% | 68% | Ninguna |

### Capturas de los informes 
* **Informe servidor surefire y JACOCO:**
 *<img width="1570" height="231" alt="image" src="https://github.com/user-attachments/assets/dc22b237-48bf-4eef-a697-447e9e5487cf" />*
 *<img width="1227" height="201" alt="image" src="https://github.com/user-attachments/assets/1bc2ec11-9687-4364-8c51-609453e07b86" />*


* **Informe cliente surefire y JACOCO:**
 
 *<img width="1555" height="281" alt="image" src="https://github.com/user-attachments/assets/3b68c69a-961e-4122-b246-6f376e79ffb6" />*
 *<img width="1172" height="193" alt="image" src="https://github.com/user-attachments/assets/015a860b-ea6d-471f-8e5f-4c7000e76776" />*

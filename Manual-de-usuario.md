# Manual de usuario

Este manual explica cómo usar las pantallas del Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica. Está organizado por tipo de usuario, como el enunciado: pacientes, médicos, personal administrativo y administradores del sistema.

Antes de abrir una pantalla, su servidor debe estar en marcha. La [[Guía de despliegue]] indica qué servidor necesita cada pantalla y cómo abrirla.

## Antes de empezar

### Inicio de sesión simulado

El inicio de sesión único (SSO) del hospital está simulado. Cada pantalla trabaja con un usuario de demostración, que en algunas pantallas ya viene puesto y en otras hay que escribir en el campo «Token de sesión»:

| Perfil | Usuario de demostración |
|---|---|
| Paciente | `paciente-demo` |
| Médico | `medico-demo` |
| Personal administrativo / admisión | `admision-demo` (pacientes y prioridades) · `administrativo-demo` (informes) |
| Administrador del sistema | `admin-demo` |

En todos los ejemplos el paciente de demostración tiene el DNI **`12345678Z`**.

### Comportamiento común

- Mientras se envía una petición, la pantalla muestra «Enviando…», «Consultando…» o «Espere…» y desactiva los botones.
- Si aparece «No se pudo conectar con el servidor», el servidor de esa pantalla no está arrancado.
- Las fechas se escriben con el formato `AAAA-MM-DD` o se eligen en el calendario.
- Los datos se guardan en memoria: se pierden al reiniciar el servidor.

---

## 1. Pacientes

### 1.1 Consultar y gestionar mis citas (CU01–CU04)

Pantalla **Mis citas** (`miscitas.AplicacionMisCitas`).

1. Al abrirse muestra «Mis próximas citas»: tipo de prueba, fecha y hora. Pulsa **Actualizar** para volver a cargarlas.
2. Selecciona una cita de la lista.
3. Elige la acción:
   - **Confirmar asistencia** (CU02): marca la cita como confirmada.
   - **Solicitar cambio** (CU03): escribe antes el motivo en «Motivo (para pedir cambio o cancelación)».
   - **Solicitar cancelación** (CU04): escribe antes el motivo.
4. El resultado aparece debajo de los botones. Si no has elegido ninguna cita, la pantalla muestra «Seleccione una cita».

El cambio y la cancelación quedan como **solicitudes**: los gestiona después el personal de admisión.

### 1.2 Consultar mi historial de pruebas (CU08)

Pantalla **Historial de pruebas realizadas** (`paciente.AplicacionHistorial`).

1. Escribe `paciente-demo` en «Token de sesión».
2. Pulsa **Consultar**. La pantalla muestra las pruebas realizadas; si no hay ninguna, indica «No hay pruebas realizadas en tu historial».

### 1.3 Consultar mis pruebas de seguimiento (CU10)

Pantalla **Pruebas de seguimiento** (`paciente.AplicacionSeguimientosPaciente`).

1. Escribe `paciente-demo` en «Token de sesión» y pulsa **Consultar**.
2. Se muestran los seguimientos que te ha prescrito tu médico, con su periodicidad y las próximas fechas. Si no tienes ninguno, aparece «No hay seguimientos activos».

### 1.4 Comunicar una incidencia o responder la encuesta (CU09)

Pantalla **Incidencias y encuestas** (`opiniones.AplicacionOpiniones`).

- **Incidencia:** en «Comunicar una incidencia», describe lo ocurrido y pulsa **Enviar incidencia**.
- **Encuesta:** en «Encuesta: puntúe la atención de 1 a 5», elige la puntuación, añade si quieres un «Comentario (opcional)» y pulsa **Enviar encuesta**.

### 1.5 Notificaciones y recordatorios (CU05–CU07)

El sistema genera recordatorios de cita, avisos de preparación previa y avisos de informe disponible. En esta versión se generan en el servidor y no tienen pantalla propia.

---

## 2. Médicos

### 2.1 Solicitar una prueba diagnóstica (CU11)

Pantalla **Solicitar prueba diagnóstica** (`solicitudes.AplicacionSolicitarPrueba`).

1. Rellena «Paciente (DNI)», «Prueba» (por ejemplo, TAC de tórax), «Indicación clínica» (motivo clínico de la prueba) y «Justificación» (por qué es necesaria).
2. Elige la «Prioridad»: Urgente, Preferente u Ordinario.
3. Pulsa **Enviar solicitud**. Si falta un dato, la pantalla indica cuál. Si todo es correcto, muestra el número de la solicitud y su estado `PENDIENTE`.

### 2.2 Consultar el estado de mis solicitudes (CU13)

Pantalla **Mis solicitudes de pruebas** (`solicitudes.AplicacionSolicitudes`).

1. Pulsa **Actualizar** para cargar tus solicitudes.
2. Filtra por «Estado» si quieres: Todos, `PENDIENTE`, `CITADA`, `REALIZADA` o `CON_INFORME`.

Solo se muestran las solicitudes que has hecho tú.

### 2.3 Prescribir pruebas de seguimiento periódicas (CU12)

Pantalla **Seguimientos periódicos** (`seguimientos.AplicacionSeguimientos`).

1. Rellena «DNI del paciente», «Tipo de prueba», «Indicación clínica», «Justificación» y «Prioridad».
2. Indica la periodicidad en «Repetir cada»: un número y la unidad (días, semanas, meses o años).
3. Elige la «Primera revisión» en el calendario.
4. Indica cuándo termina: el «Número de revisiones» **o** una «fecha de fin».
5. Pulsa **Prescribir**. El sistema generará automáticamente las solicitudes de las revisiones cuando llegue su fecha.
6. Pulsa **Ver seguimientos activos** para comprobar los del paciente.

### 2.4 Consultar informes e imágenes de mis pacientes (CU16)

Pantalla **Informes de pruebas** (`informes.AplicacionInformes`).

1. Escribe el DNI en «Paciente» (en la demostración, `12345678Z`) y pulsa **Consultar**.
2. La pantalla muestra el «Informe» finalizado y la lista de «Imágenes» del estudio en RIS/PACS.

Solo puedes consultar pacientes con los que tienes relación asistencial. Cada consulta queda registrada en la auditoría de accesos a datos clínicos.

### 2.5 Consultar las estadísticas de mis solicitudes (CU19)

Pantalla **Estadísticas** (`estadisticas.AplicacionEstadisticas`).

1. Indica el periodo en «Desde» y «Hasta» (`AAAA-MM-DD`).
2. Pulsa **Consultar**. Se muestran las cifras de tus solicitudes en ese periodo.

### 2.6 Funciones sin pantalla en esta versión

Crear informes (CU15), registrar la realización de una prueba (CU17), registrar incidencias durante una prueba (CU18) y consultar las agendas disponibles (CU14) están implementados como servicios, pero no tienen pantalla en esta versión.

---

## 3. Personal administrativo / Admisión

### 3.1 Gestionar pacientes (CU20–CU22)

Pantalla **Admisión · Pacientes** (`admision.AplicacionAdmision`). Tiene tres pestañas:

- **Alta** (CU20): rellena DNI, nombre, apellidos, edad y teléfono, y pulsa **Dar de alta**. El resultado aparece debajo del botón.
- **Modificar** (CU21): escribe el «DNI actual», pulsa **Buscar paciente**, cambia los datos (también el DNI) y pulsa **Guardar cambios**.
- **Baja** (CU22): escribe el «DNI del paciente», pulsa **Buscar paciente**, comprueba los datos y pulsa **Dar de baja**. La pantalla pide confirmación antes de completar la baja.

### 3.2 Gestionar las prioridades de las pruebas (CU28)

Pantalla **Prioridades de las pruebas** (`admision.AplicacionPrioridades`).

1. Escribe `admision-demo` en «Token de Admisión» y pulsa **Cargar solicitudes**.
2. Selecciona una de las «Solicitudes pendientes».
3. Elige la nueva prioridad y pulsa **Guardar prioridad**.

En la demostración el servidor arranca sin solicitudes («No hay solicitudes pendientes»). Crea una antes con la pantalla **Solicitar prueba diagnóstica** (apartado 2.1), que usa el mismo servidor.

### 3.3 Informes operativos (CU30–CU32)

Las tres pantallas funcionan igual: elige «Desde» y «Hasta» en el calendario, pulsa **Generar informe** y, si quieres guardar el resultado, pulsa **Exportar CSV** y elige dónde guardar el fichero. Si la fecha inicial es posterior a la final, la pantalla lo indica y no genera el informe.

| Pantalla | Clase | Qué muestra |
|---|---|---|
| Ocupación de agendas (CU30) | `informes.AplicacionInformesOcupacion` | Por agenda: franjas, franjas ocupadas y porcentaje de ocupación |
| Tiempos de espera (CU31) | `informes.AplicacionInformesEsperas` | Solicitudes del periodo, cuántas tienen cita y espera media y máxima en días. El «Tipo de prueba» es opcional; vacío, cuenta todos |
| Cancelaciones (CU32) | `informes.AplicacionInformesCancelaciones` | Número de cancelaciones por motivo y su porcentaje sobre el total |

### 3.4 Funciones sin pantalla en esta versión

Asignar, reprogramar y cancelar citas (CU23–CU25), gestionar huecos de agenda (CU29), las agendas de los médicos por día (CU26) y las listas de espera (CU27) están implementados como servicios, pero no tienen pantalla en esta versión.

---

## 4. Administradores del sistema

### 4.1 Configurar parámetros del sistema (CU33)

Pantalla **Configuración de parámetros del sistema** (`configuracion.AplicacionConfiguracion`). Cada pestaña tiene su formulario y su botón de guardar:

| Pestaña | Datos principales | Botón |
|---|---|---|
| Tipos de prueba | Código, nombre, modalidad, equipo o sala, duración, preparación previa; contraste, consentimiento informado, ayuno y seguimiento periódico | **Guardar tipo de prueba** |
| Protocolos | Código, nombre, pasos | **Guardar protocolo** |
| Horarios | Código, día de la semana, hora de inicio y de fin, capacidad por franja | **Guardar horario** |
| Políticas de citación | Código, antelación mínima y máxima, máximo de reprogramaciones, autocancelación del paciente | **Guardar política** |
| Prioridades | Código, nivel (1–5), plazo máximo en días, descripción | **Guardar prioridad** |
| Historial | Cambios realizados en la configuración | **Consultar historial** |

Cada campo muestra un ejemplo del valor esperado (por ejemplo, «Ej. TAC_CRANEAL»). **Consultar parámetros** muestra la versión vigente de la configuración.

### 4.2 Gestionar roles y permisos (CU34)

Pantalla **Gestión de roles y permisos** (`seguridad.AplicacionRolesPermisos`).

1. Para crear un rol, escribe el «Nombre del rol» (por ejemplo, `MEDICO`) y sus «Permisos», separados por comas (por ejemplo, `VER_HISTORIAL,RECETAR`). Pulsa **Guardar rol**.
2. Para asignarlo, escribe el «Usuario (ID)» y el «Rol a asignar», y pulsa **Asignar rol**.

### 4.3 Auditar los accesos a datos clínicos (CU36)

Pantalla **Auditoría de accesos a datos clínicos** (`auditoria.AplicacionAccesosClinicos`).

1. Filtra, si quieres, por «Usuario», «Paciente (DNI/ID)» y periodo («Desde» y «Hasta» en formato ISO-8601, por ejemplo `2026-12-01T00:00:00Z`).
2. Pulsa **Consultar accesos**. Se listan los accesos registrados: quién, a qué paciente, cuándo y si se autorizó.

Los registros no se pueden modificar ni borrar. Para ver uno en la demostración, consulta antes un informe desde la pantalla del apartado 2.4 o genera un acceso como se indica en el README.

### 4.4 Estadísticas globales y reportes de uso (CU41)

Es la pantalla **Estadísticas** del apartado 2.5 abierta en modo administrador (`"-Djavafx.args=admin"`, ver la [[Guía de despliegue]]). Elige el periodo y pulsa **Consultar**: se muestran las cifras de todo el servicio.

### 4.5 Auditoría de actividades (CU35) e integración con otros sistemas (CU37–CU40)

- La auditoría de actividades (CU35) registra las operaciones del sistema. En esta versión se consulta por HTTP en `http://127.0.0.1:8083/auditoria`, sin pantalla.
- La integración con SSO, HCE, admisión y RIS/PACS (CU37–CU40) está simulada en el módulo `integracion`. Los servidores la usan internamente y no requiere ninguna acción del usuario.

---

## 5. Mensajes habituales

| Mensaje | Qué significa | Qué hacer |
|---|---|---|
| No se pudo conectar con el servidor | El servidor de la pantalla no está en marcha | Arráncalo (ver la [[Guía de despliegue]]) |
| El token de sesión tiene un formato no válido | El usuario escrito no es válido | Escribe el usuario de demostración de tu perfil |
| Falta … | Hay un campo obligatorio vacío | Rellena el campo indicado |
| Seleccione una cita | Se ha pulsado una acción sin elegir cita | Selecciona una cita de la lista |
| La fecha inicial no puede ser posterior a la final | El periodo está invertido | Corrige «Desde» y «Hasta» |

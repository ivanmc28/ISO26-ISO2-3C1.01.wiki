[Volver a Requisitos y casos de uso](Requisitos-y-casos-de-uso#requisitos-funcionales) · [Planificación](Planificaci%C3%B3n)

Cada ficha corresponde a un requisito funcional. Las pruebas propuestas están pendientes de ejecución.

## CU01

**Consultar citas programadas**

- **Requisito:** RF01 · **Actor:** Paciente
- **Iteración:** 6 · **Módulo:** it06 v0.1.0 · **Issue:** [#8](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/8)
- **Precondición:** Paciente identificado con una cita futura.
- **Flujo principal:** Abre sus citas programadas.
- **Resultado y criterio CA-01:** El sistema muestra sus citas con fecha y estado.
- **Plan de pruebas (CU01-P01 → CA-01):** Con una cita propia y otra de otro paciente, consultar y comprobar que solo aparece la propia.

## CU02

**Confirmar la asistencia a una cita**

- **Requisito:** RF02 · **Actor:** Paciente
- **Iteración:** 6 · **Módulo:** it06 v0.1.0 · **Issue:** [#31](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/31)
- **Precondición:** Cita propia pendiente de confirmación.
- **Flujo principal:** Selecciona la cita y confirma la asistencia.
- **Resultado y criterio CA-01:** La cita queda confirmada.
- **Plan de pruebas (CU02-P01 → CA-01):** Confirmar una cita pendiente y volver a consultarla para verificar el nuevo estado.

## CU03

**Solicitar un cambio de cita**

- **Requisito:** RF03 · **Actor:** Paciente
- **Iteración:** 6 · **Módulo:** it06 v0.1.0 · **Issue:** [#32](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/32)
- **Precondición:** Cita propia programada.
- **Flujo principal:** Selecciona la cita y envía una solicitud de cambio.
- **Resultado y criterio CA-01:** El sistema registra la solicitud para su tramitación.
- **Plan de pruebas (CU03-P01 → CA-01):** Solicitar el cambio y comprobar que se registra para la cita seleccionada.

## CU04

**Solicitar la cancelación de una cita**

- **Requisito:** RF04 · **Actor:** Paciente
- **Iteración:** 6 · **Módulo:** it06 v0.1.0 · **Issue:** [#33](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/33)
- **Precondición:** Cita propia programada.
- **Flujo principal:** Selecciona la cita y solicita cancelarla.
- **Resultado y criterio CA-01:** El sistema registra la solicitud de cancelación.
- **Plan de pruebas (CU04-P01 → CA-01):** Solicitar la cancelación y verificar su asociación con la cita original.

## CU05

**Enviar notificaciones y recordatorios de citas**

- **Requisito:** RF05 · **Actor:** Paciente (receptor del aviso)
- **Iteración:** 9 · **Módulo:** it09 v0.1.0 · **Issue:** [#41](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/41)
- **Precondición:** Cita con una notificación o recordatorio pendiente.
- **Flujo principal:** El sistema procesa el aviso de la cita.
- **Resultado y criterio CA-01:** El paciente correspondiente recibe el aviso.
- **Plan de pruebas (CU05-P01 → CA-01):** Procesar un recordatorio pendiente y comprobar destinatario y cita.

## CU06

**Notificar la preparación previa de la prueba**

- **Requisito:** RF06 · **Actor:** Paciente (receptor del aviso)
- **Iteración:** 9 · **Módulo:** it09 v0.1.0 · **Issue:** [#42](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/42)
- **Precondición:** Cita para un tipo de prueba con preparación previa.
- **Flujo principal:** El sistema consulta las instrucciones de la prueba y notifica al paciente.
- **Resultado y criterio CA-01:** El aviso contiene la preparación de esa prueba.
- **Plan de pruebas (CU06-P01 → CA-01):** Usar dos protocolos distintos y verificar que el aviso contiene el que corresponde a la cita.

## CU07

**Notificar que un informe está disponible**

- **Requisito:** RF07 · **Actor:** Paciente (receptor del aviso)
- **Iteración:** 9 · **Módulo:** it09 v0.1.0 · **Issue:** [#43](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/43)
- **Precondición:** Informe disponible para el paciente.
- **Flujo principal:** El sistema detecta la disponibilidad del informe y emite el aviso.
- **Resultado y criterio CA-01:** El paciente recibe una notificación referida a su informe.
- **Plan de pruebas (CU07-P01 → CA-01):** Marcar disponible un informe de prueba y comprobar el destinatario de la notificación.

## CU08

**Consultar el historial de pruebas realizadas**

- **Requisito:** RF08 · **Actor:** Paciente
- **Iteración:** 11 · **Módulo:** it11 v0.1.0 · **Issue:** [#49](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/49)
- **Precondición:** Paciente identificado con pruebas realizadas.
- **Flujo principal:** Abre su historial.
- **Resultado y criterio CA-01:** El sistema muestra sus pruebas realizadas.
- **Plan de pruebas (CU08-P01 → CA-01):** Consultar con una prueba realizada y una pendiente y comprobar que solo la realizada aparece en el historial.

## CU09

**Comunicar incidencias y responder encuestas de satisfacción**

- **Requisito:** RF09 · **Actor:** Paciente
- **Iteración:** 9 · **Módulo:** it09 v0.1.0 · **Issue:** [#44](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/44)
- **Precondición:** Paciente identificado con acceso al formulario.
- **Flujo principal:** Introduce una incidencia o responde una encuesta y envía el formulario.
- **Resultado y criterio CA-01:** El sistema registra el envío.
- **Plan de pruebas (CU09-P01 → CA-01):** Enviar por separado una incidencia y una encuesta y verificar que ambas quedan registradas.

## CU10

**Consultar pruebas de seguimiento y revisiones periódicas**

- **Requisito:** RF10 · **Actor:** Paciente
- **Iteración:** 11 · **Módulo:** it11 v0.1.0 · **Issue:** [#50](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/50)
- **Precondición:** Paciente con seguimiento prescrito.
- **Flujo principal:** Consulta sus pruebas de seguimiento y revisiones.
- **Resultado y criterio CA-01:** El sistema muestra la información de su seguimiento.
- **Plan de pruebas (CU10-P01 → CA-01):** Consultar un seguimiento con dos revisiones y comprobar que ambas están asociadas al paciente correcto.

## CU11

**Solicitar pruebas diagnósticas**

- **Requisito:** RF11 · **Actor:** Médico
- **Iteración:** 7 · **Módulo:** it07 0.1.0 · **Release:** [v0.1.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.1.0) · **Issue:** [#34](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/34)
- **Precondición:** Médico autorizado con un paciente seleccionado.
- **Flujo principal:** Indica la prueba, su indicación clínica, justificación y prioridad y envía la solicitud.
- **Resultado y criterio CA-01:** La solicitud queda registrada con esos datos.
- **Plan de pruebas (CU11-P01 → CA-01):** Enviar una solicitud preferente y comprobar prioridad, justificación y paciente en el registro.
- **Análisis y diseño:** [diagramas de CU11](Análisis-y-diseño#cu11--solicitar-pruebas-diagnósticas)

## CU12

**Prescribir pruebas de seguimiento periódicas**

- **Requisito:** RF12 · **Actor:** Médico
- **Iteración:** 7 · **Módulo:** it07 0.2.0 y cliente 1.3.0 · **Release:** [v0.3.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.3.0) · **Issue:** [#35](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/35)
- **Precondición:** Médico autorizado con un paciente seleccionado.
- **Flujo principal:** Prescribe una prueba de seguimiento e indica su periodicidad.
- **Resultado y criterio CA-01:** El sistema registra el seguimiento y genera la necesidad de nuevas citas al corresponder.
- **Plan de pruebas (CU12-P01 → CA-01):** Simular el vencimiento de una revisión y comprobar que se genera una nueva necesidad de cita.
- **Análisis y diseño:** [diagramas de CU12](Análisis-y-diseño#cu12--prescribir-pruebas-de-seguimiento-periódicas)

## CU13

**Consultar el estado de sus solicitudes de pruebas**

- **Requisito:** RF13 · **Actor:** Médico
- **Iteración:** 7 · **Módulo:** it07 0.2.0 y cliente 1.3.0 · **Release:** [v0.3.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.3.0) · **Issue:** [#36](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/36)
- **Precondición:** Médico con solicitudes registradas.
- **Flujo principal:** Abre sus solicitudes y selecciona una.
- **Resultado y criterio CA-01:** El sistema muestra su estado actual.
- **Plan de pruebas (CU13-P01 → CA-01):** Consultar dos solicitudes en estados distintos y comprobar que cada una muestra el estado correcto.
- **Análisis y diseño:** [diagramas de CU13](Análisis-y-diseño#cu13--consultar-el-estado-de-sus-solicitudes-de-pruebas)

## CU14

**Consultar las agendas de realización disponibles**

- **Requisito:** RF14 · **Actor:** Médico
- **Iteración:** 8 · **Módulo:** agendas 0.1.0 · **Release:** [v0.3.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.3.0) · **Issue:** [#37](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/37)
- **Precondición:** Médico autorizado con acceso a agendas.
- **Flujo principal:** Indica la agenda o fecha que desea consultar.
- **Resultado y criterio CA-01:** El sistema muestra la disponibilidad correspondiente.
- **Plan de pruebas (CU14-P01 → CA-01):** Consultar un día con un hueco libre y otro ocupado y comprobar que se distinguen.

## CU15

**Crear informes de las pruebas**

- **Requisito:** RF15 · **Actor:** Médico
- **Iteración:** 10 · **Módulo:** it10 v0.1.0 · **Issue:** [#45](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/45)
- **Precondición:** Prueba de un paciente accesible para el médico.
- **Flujo principal:** Selecciona la prueba, redacta el informe y lo guarda.
- **Resultado y criterio CA-01:** El informe queda asociado a la prueba.
- **Plan de pruebas (CU15-P01 → CA-01):** Crear un informe y comprobar que se puede consultar desde esa prueba.

## CU16

**Consultar informes e imágenes de sus pacientes**

- **Requisito:** RF16 · **Actor:** Médico
- **Iteración:** 10 · **Módulo:** it10 v0.1.0 · **Issue:** [#46](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/46)
- **Precondición:** Prueba con informe o imágenes accesibles para el médico.
- **Flujo principal:** Abre la prueba y selecciona sus recursos.
- **Resultado y criterio CA-01:** El sistema muestra el informe y las imágenes disponibles.
- **Plan de pruebas (CU16-P01 → CA-01):** Abrir una prueba con informe e imagen y verificar que ambos corresponden al mismo paciente y prueba.

## CU17

**Registrar la realización de una prueba**

- **Requisito:** RF17 · **Actor:** Médico
- **Iteración:** 10 · **Módulo:** it10 v0.1.0 · **Issue:** [#47](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/47)
- **Precondición:** Prueba pendiente de registro de realización.
- **Flujo principal:** Selecciona la prueba y registra que se ha realizado.
- **Resultado y criterio CA-01:** La realización queda registrada en la prueba.
- **Plan de pruebas (CU17-P01 → CA-01):** Registrar la realización y comprobar el estado al volver a abrir la prueba.

## CU18

**Registrar incidencias durante una prueba**

- **Requisito:** RF18 · **Actor:** Médico
- **Iteración:** 10 · **Módulo:** it10 v0.1.0 · **Issue:** [#48](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/48)
- **Precondición:** Prueba en la que se ha producido una incidencia.
- **Flujo principal:** Accede al registro de la prueba y guarda la incidencia.
- **Resultado y criterio CA-01:** La incidencia queda asociada a la prueba.
- **Plan de pruebas (CU18-P01 → CA-01):** Añadir una incidencia a una prueba y verificar que no aparece en otra.

## CU19

**Consultar estadísticas de sus solicitudes**

- **Requisito:** RF19 · **Actor:** Médico
- **Iteración:** 13 · **Módulo:** it13 v0.1.0 · **Issue:** [#54](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/54)
- **Precondición:** Médico con solicitudes y datos de espera o recursos.
- **Flujo principal:** Selecciona el periodo y consulta sus estadísticas.
- **Resultado y criterio CA-01:** El sistema muestra las métricas de sus solicitudes.
- **Plan de pruebas (CU19-P01 → CA-01):** Consultar un periodo con datos conocidos y comprobar que se excluyen las solicitudes de otros médicos.

## CU20

**Dar de alta pacientes**

- **Requisito:** RF20 · **Actor:** Personal Administrativo
- **Iteración:** 4 · **Módulo:** cliente y servidor 1.1.0 · **Release:** [v0.1.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.1.0) · **Issue:** [#24](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/24)
- **Precondición:** Paciente aún sin alta en el sistema.
- **Flujo principal:** Introduce los datos de alta y confirma.
- **Resultado y criterio CA-01:** El sistema registra al paciente.
- **Plan de pruebas (CU20-P01 → CA-01):** Dar de alta a un paciente de prueba y verificar que aparece al buscarlo.

## CU21

**Modificar los datos de pacientes**

- **Requisito:** RF21 · **Actor:** Personal Administrativo
- **Iteración:** 4 · **Módulo:** cliente y servidor 1.2.0 · **Release:** [v0.2.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.2.0) · **Issue:** [#25](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/25)
- **Precondición:** Paciente registrado.
- **Flujo principal:** Busca al paciente, modifica los datos y guarda.
- **Resultado y criterio CA-01:** El sistema conserva los datos actualizados.
- **Plan de pruebas (CU21-P01 → CA-01):** Cambiar un dato autorizado y comprobarlo al volver a consultar la ficha.

## CU22

**Dar de baja pacientes**

- **Requisito:** RF22 · **Actor:** Personal Administrativo
- **Iteración:** 4 · **Módulo:** cliente y servidor 1.2.0 · **Release:** [v0.2.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.2.0) · **Issue:** [#26](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/26)
- **Precondición:** Paciente activo registrado.
- **Flujo principal:** Selecciona al paciente y confirma la baja.
- **Resultado y criterio CA-01:** El sistema registra la baja.
- **Plan de pruebas (CU22-P01 → CA-01):** Dar de baja a un paciente de prueba y comprobar que deja de figurar como activo.

## CU23

**Asignar citas a las pruebas solicitadas**

- **Requisito:** RF23 · **Actor:** Personal Administrativo
- **Iteración:** 5 · **Módulo:** it05 v0.1.0 · **Issue:** [#27](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/27)
- **Precondición:** Solicitud pendiente y hueco compatible disponible.
- **Flujo principal:** Selecciona la solicitud y asigna el hueco.
- **Resultado y criterio CA-01:** Se crea la cita para la solicitud y el hueco queda ocupado.
- **Plan de pruebas (CU23-P01 → CA-01):** Asignar una cita y comprobar la asociación y la ocupación del hueco.

## CU24

**Reprogramar citas**

- **Requisito:** RF24 · **Actor:** Personal Administrativo
- **Iteración:** 5 · **Módulo:** it05 v0.1.0 · **Issue:** [#28](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/28)
- **Precondición:** Cita programada y nuevo hueco disponible.
- **Flujo principal:** Selecciona la cita, elige otro hueco y confirma.
- **Resultado y criterio CA-01:** La cita pasa al nuevo hueco y libera el anterior.
- **Plan de pruebas (CU24-P01 → CA-01):** Mover una cita entre dos huecos y comprobar el estado de ambos.

## CU25

**Cancelar citas**

- **Requisito:** RF25 · **Actor:** Personal Administrativo
- **Iteración:** 5 · **Módulo:** it05 v0.1.0 · **Issue:** [#29](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/29)
- **Precondición:** Cita programada que se puede cancelar.
- **Flujo principal:** Selecciona la cita y confirma la cancelación.
- **Resultado y criterio CA-01:** La cita queda cancelada y el hueco se libera.
- **Plan de pruebas (CU25-P01 → CA-01):** Cancelar una cita y verificar su estado y la disponibilidad del hueco.

## CU26

**Gestionar las agendas de los médicos por día**

- **Requisito:** RF26 · **Actor:** Personal Administrativo
- **Iteración:** 8 · **Módulo:** agendas 0.1.0 · **Release:** [v0.3.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.3.0) · **Issue:** [#38](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/38)
- **Precondición:** Agenda de un médico disponible para edición.
- **Flujo principal:** Selecciona el médico y la fecha y registra un cambio en la agenda.
- **Resultado y criterio CA-01:** El sistema conserva el cambio en la fecha seleccionada.
- **Plan de pruebas (CU26-P01 → CA-01):** Actualizar la agenda de un día y verificar que el cambio no se aplica a otro día.

## CU27

**Gestionar las listas de espera**

- **Requisito:** RF27 · **Actor:** Personal Administrativo
- **Iteración:** 8 · **Módulo:** agendas 0.1.0 · **Release:** [v0.3.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.3.0) · **Issue:** [#39](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/39)
- **Precondición:** Lista de espera con una solicitud pendiente.
- **Flujo principal:** Consulta la lista y actualiza la entrada seleccionada.
- **Resultado y criterio CA-01:** El sistema refleja el cambio en la lista.
- **Plan de pruebas (CU27-P01 → CA-01):** Actualizar una entrada de prueba y comprobar que las demás permanecen iguales.

## CU28

**Gestionar las prioridades de las pruebas**

- **Requisito:** RF28 · **Actor:** Personal Administrativo
- **Iteración:** 8 · **Módulo:** it08 v0.1.0 · **Issue:** [#40](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/40)
- **Precondición:** Solicitud de prueba con prioridad registrada.
- **Flujo principal:** Selecciona la solicitud, cambia la prioridad y guarda.
- **Resultado y criterio CA-01:** La prioridad actualizada queda registrada.
- **Plan de pruebas (CU28-P01 → CA-01):** Cambiar de ordinaria a preferente y comprobar la nueva prioridad al consultar.

## CU29

**Gestionar los huecos de agenda**

- **Requisito:** RF29 · **Actor:** Personal Administrativo
- **Iteración:** 5 · **Módulo:** it05 v0.1.0 · **Issue:** [#30](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/30)
- **Precondición:** Agenda editable con un hueco libre.
- **Flujo principal:** Selecciona el hueco y modifica su disponibilidad.
- **Resultado y criterio CA-01:** La agenda refleja la disponibilidad actualizada.
- **Plan de pruebas (CU29-P01 → CA-01):** Bloquear un hueco libre y verificar que ya no se ofrece para asignación.

## CU30

**Generar informes de ocupación de agendas**

- **Requisito:** RF30 · **Actor:** Personal Administrativo
- **Iteración:** 12 · **Módulo:** it12 0.1.0 · **Release:** [v0.1.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.1.0) · **Issue:** [#51](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/51)
- **Precondición:** Periodo con agendas y citas registradas.
- **Flujo principal:** Selecciona el periodo y genera el informe.
- **Resultado y criterio CA-01:** El informe refleja la ocupación de las agendas seleccionadas.
- **Plan de pruebas (CU30-P01 → CA-01):** Generar el informe con huecos ocupados y libres conocidos y contrastar los totales.
- **Análisis y diseño:** [diagramas de CU30](Análisis-y-diseño#cu30--generar-informes-de-ocupación-de-agendas)

## CU31

**Generar informes de tiempos de espera**

- **Requisito:** RF31 · **Actor:** Personal Administrativo
- **Iteración:** 12 · **Módulo:** it12 0.1.0 · **Release:** [v0.3.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.3.0) · **Issue:** [#52](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/52)
- **Precondición:** Periodo con fechas de solicitud y cita registradas.
- **Flujo principal:** Selecciona el periodo y genera el informe.
- **Resultado y criterio CA-01:** El sistema presenta los tiempos de espera obtenidos de los registros.
- **Plan de pruebas (CU31-P01 → CA-01):** Generar el informe con fechas de prueba conocidas y contrastar los tiempos calculados.
- **Análisis y diseño:** [diagramas de CU31](Análisis-y-diseño#cu31--generar-informes-de-tiempos-de-espera)

## CU32

**Generar informes de cancelaciones**

- **Requisito:** RF32 · **Actor:** Personal Administrativo
- **Iteración:** 12 · **Módulo:** it12 v0.1.0 · **Issue:** [#53](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/53)
- **Precondición:** Periodo con citas canceladas registradas.
- **Flujo principal:** Selecciona el periodo y genera el informe.
- **Resultado y criterio CA-01:** El informe incluye las cancelaciones que corresponden al periodo.
- **Plan de pruebas (CU32-P01 → CA-01):** Preparar citas canceladas y activas y comprobar que solo se contabilizan las canceladas del periodo.
- **Análisis y diseño:** [diagramas de CU32](Análisis-y-diseño#cu32--generar-informes-de-cancelaciones)

## CU33

**Configurar parámetros del sistema**

- **Requisito:** RF33 · **Actor:** Administrador del sistema
- **Iteración:** 2 · **Módulo:** cliente 1.3.0 y servidor 1.2.0 · **Release:** [v0.3.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.3.0) · **Issue:** [#20](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/20)
- **Precondición:** Administrador con permisos de configuración.
- **Flujo principal:** Selecciona un parámetro válido, lo modifica y guarda.
- **Resultado y criterio CA-01:** El sistema conserva la configuración aplicable.
- **Plan de pruebas (CU33-P01 → CA-01):** Cambiar un horario de prueba y verificar que la configuración guardada se vuelve a cargar.

## CU34

**Gestionar roles y permisos**

- **Requisito:** RF34 · **Actor:** Administrador del sistema
- **Iteración:** 2 · **Módulo:** cliente y servidor 1.1.0 · **Release:** [v0.1.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.1.0) · **Issue:** [#21](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/21)
- **Precondición:** Administrador con acceso a roles y usuarios.
- **Flujo principal:** Edita la asignación de un rol o sus permisos y guarda.
- **Resultado y criterio CA-01:** El sistema aplica los permisos resultantes.
- **Plan de pruebas (CU34-P01 → CA-01):** Retirar un permiso a un usuario de prueba y verificar que la operación queda denegada.

## CU35

**Registrar y auditar las actividades del sistema**

- **Requisito:** RF35 · **Actor:** Administrador del sistema
- **Iteración:** 3 · **Módulo:** it03 0.1.0 · **Release:** [v0.2.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.2.0) · **Issue:** [#22](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/22)
- **Precondición:** Operación del sistema sujeta a auditoría.
- **Flujo principal:** El sistema registra la operación y el administrador consulta el registro.
- **Resultado y criterio CA-01:** La auditoría permite identificar la operación y su autor.
- **Plan de pruebas (CU35-P01 → CA-01):** Ejecutar una operación auditable con un usuario de prueba y localizar el evento correspondiente.

## CU36

**Registrar y auditar los accesos a datos clínicos**

- **Requisito:** RF36 · **Actor:** Administrador del sistema
- **Iteración:** 2 · **Módulo:** cliente 1.3.0 y servidor 1.2.0 · **Release:** [v0.3.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.3.0) · **Issue:** [#20](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/20)
- **Precondición:** Acceso a datos clínicos sujeto a auditoría.
- **Flujo principal:** El sistema registra el acceso y el administrador consulta el registro.
- **Resultado y criterio CA-01:** La auditoría permite identificar quién accedió y cuándo.
- **Plan de pruebas (CU36-P01 → CA-01):** Consultar un registro clínico ficticio con un usuario autorizado y verificar la traza de acceso.

## CU37

**Integración con SSO**

- **Requisito:** RF37 · **Actor:** Usuario autenticado mediante SSO; administrador responsable de la integración
- **Iteración:** 1 · **Módulo:** integracion 0.1.0 · **Release:** [v0.1.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.1.0) · **Issue:** [#16](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/16)
- **Precondición:** Proveedor SSO de pruebas disponible.
- **Flujo principal:** El usuario inicia sesión mediante SSO y el sistema procesa la identidad recibida.
- **Resultado y criterio CA-01:** Una identidad válida inicia sesión con los permisos que le corresponden.
- **Plan de pruebas (CU37-P01 → CA-01):** Usar una identidad válida y otra rechazada en el simulador y comprobar ambos resultados.

## CU38

**Integración con la HCE**

- **Requisito:** RF38 · **Actor:** Administrador del sistema
- **Iteración:** 1 · **Módulo:** integracion 0.1.0 · **Release:** [v0.1.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.1.0) · **Issue:** [#17](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/17)
- **Precondición:** Conector HCE de pruebas disponible.
- **Flujo principal:** El sistema solicita al conector la información clínica a la que tiene acceso.
- **Resultado y criterio CA-01:** La información recibida queda asociada al paciente correcto.
- **Plan de pruebas (CU38-P01 → CA-01):** Consultar la HCE simulada con un paciente ficticio y verificar la correspondencia del identificador.

## CU39

**Integración con admisión de pacientes**

- **Requisito:** RF39 · **Actor:** Administrador del sistema
- **Iteración:** 1 · **Módulo:** integracion 0.1.0 · **Release:** [v0.1.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.1.0) · **Issue:** [#18](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/18)
- **Precondición:** Conector de admisión de pruebas disponible.
- **Flujo principal:** El sistema consulta el registro de admisión del paciente.
- **Resultado y criterio CA-01:** El sistema recupera los datos de admisión correspondientes.
- **Plan de pruebas (CU39-P01 → CA-01):** Consultar dos pacientes ficticios y comprobar que los datos de admisión no se intercambian.

## CU40

**Integración con RIS/PACS**

- **Requisito:** RF40 · **Actor:** Administrador del sistema
- **Iteración:** 1 · **Módulo:** integracion 0.1.0 · **Release:** [v0.1.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.1.0) · **Issue:** [#19](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/19)
- **Precondición:** Conector RIS/PACS de pruebas disponible.
- **Flujo principal:** El sistema solicita los recursos de un estudio al conector.
- **Resultado y criterio CA-01:** El sistema presenta los recursos disponibles del estudio solicitado.
- **Plan de pruebas (CU40-P01 → CA-01):** Consultar en el simulador un estudio con imagen DICOM y comprobar su asociación con el estudio.

## CU41

**Generar estadísticas globales y reportes de uso**

- **Requisito:** RF41 · **Actor:** Administrador del sistema
- **Iteración:** 13 · **Módulo:** it13 v0.1.0 · **Issue:** [#55](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/55)
- **Precondición:** Administrador con acceso a datos de uso registrados.
- **Flujo principal:** Selecciona el periodo y genera el reporte global.
- **Resultado y criterio CA-01:** El sistema presenta las métricas globales del periodo.
- **Plan de pruebas (CU41-P01 → CA-01):** Generar el reporte con datos de varios usuarios y contrastar los totales con los registros.

## Requisitos📋

| RF   | Descripción               | Actor         |
|------|---------------------------|---------------|
| RF01 | Consultar las citas programadas     | Paciente|
| RF02 | Confirmar la asistencia a sus citas programadas     | Paciente|
| RF03 | Solicitar un cambio de cita    | Paciente|
| RF04 | Solicitar la cancelación de una cita    | Paciente|
| RF05 | Enviar notificaciones y recordatorios de citas       | Paciente|
| RF06 | Notificar la preparación previa para su prueba       | Paciente|
| RF07 | Notificar cuando los informes estén disponibles       | Paciente|
| RF08 | Consulta del historial de pruebas realizadas | Paciente |
| RF09 | Comunicación de incidencias y encuestas de satisfacción    | Paciente |
| RF10 | Consultar la información relativa a pruebas de seguimiento y revisiones periódicas   | Paciente |
| RF11 | Solicitar pruebas diagnósticas incluyendo indicación clínica, justificación y nivel de prioridad    | Médico |
| RF12 | Prescripción de pruebas de seguimiento con periodicidad que generen automáticamente la necesidad de nuevas citas    | Médico |
| RF13 | Consultar el estado de sus solicitudes de pruebas    | Médico |
| RF14 | Consultar las agendas de realización disponibles    | Médico |
| RF15 | Creación de informes de las pruebas de sus pacientes    | Médico |
| RF16 | Consultar informes e imágenes de las pruebas de sus pacientes    | Médico |
| RF17 | Registro de realización de la prueba    | Médico |
| RF18 | Registro de incidencias producidas durante una prueba    | Médico |
| RF19 | Consulta de estadísticas de sus solicitudes (tiempo de espera, uso de recursos)    | Médico |
| RF20 | Alta de pacientes en el sistema    | Personal Administrativo |
| RF21 | Modificar los datos de los pacientes registrados    | Personal Administrativo |
| RF22 | Dar de baja pacientes del sistema    | Personal Administrativo |
| RF23 | Asignar citas a las pruebas solicitas por médicos    | Personal Administrativo |
| RF24 | Permitir reprogramar citas    | Personal Administrativo |
| RF25 | Permitir cancelar citas    | Personal Administrativo |
| RF26 | Gestión de las agendas de los médicos para cada día    | Personal Administrativo |
| RF27 | Gestión de las listas de espera    | Personal Administrativo |
| RF28 | Gestión de las prioridades de las pruebas    | Personal Administrativo |
| RF29 | Gestión de los huecos de agenda    | Personal Administrativo |
| RF30 | Generación de informes sobre ocupación de agendas   | Personal Administrativo |
| RF31 | Generación de informes sobre tiempos de espera    | Personal Administrativo |
| RF32 | Generación de informes sobre cancelaciones   | Personal Administrativo |
| RF33 | Configurar parámetros del sistema (tipos de prueba, protocolos, horarios, políticas de citación y prioridades)    | Administrador del sistema |
| RF34 | Gestión de roles y permisos    | Administrador del sistema |
| RF35 | Registrar y auditar las actividades realizadas en el sistema    | Administrador del sistema |
| RF36 | Registrar y auditar los accesos a datos clínicos    | Administrador del sistema |
| RF37 | Integración con SSO    | Administrador del sistema |
| RF38 | Integración con HCE    | Administrador del sistema |
| RF39 | Integración con plataforma de admisión de pacientes   | Administrador del sistema |
| RF40 | Integración con RIS/PACS    | Administrador del sistema |
| RF41 | Generar estadísticas globales y reportes de uso    | Administrador del sistema |

## Requisitos no funcionales📋
| ID | Descripción               |
|------|---------------------------|
| R1| El sistema deberá utilizar una arquitectura cliente-servidor     |
| R2| El sistema deberá permitir desarrollar aplicaciones clientes para distintos sistemas operativos de escritorio     |
| R3| El sistema deberá permitir desarrollar aplicaciones clientes para Android, iOS y ipadOS     |
| R4| El sistema deberá garantizar el acceso a través de una web     |
| R5| El sistema deberá incluir visores de imágenes compatibles con DICOM     |
| R6| El sistema deberá controlar el acceso a funcionalidades y datos mediante roles y permisos     |

## Actores👤
Se han identificado 4 actores que interactúan con el sistema. Además el enunciado indica que el médico puede utilizar las funcionalidades del paciente que les apliquen, esto lo hemos representado en el diagrama como una generalización.
* Usuarios Pacientes
* Usuarios Médicos
* Personal Administrativo / Admisión
* Admninistradores del sistema



## Diagramas de casos de uso🧩 
Siguiendo las recomendaciones del enunciado hemos decidido asignar un caso de uso a cada requisito funcional del apartado anterior. Además, al crear el diagrama de casos de uso del cliente hemos definido algunas relaciones de extensión y herencia entre casos de uso.
•	Relación de extensión entre el CU01 (consultar citas programadas) y los CU02, CU03 y CU04. Durante la consulta de citas programada el paciente puede seleccionar una cita y, de forma opcional, elegir entre confirmar asistencia, solicitar cambio o cancelación.
•	Relación de extensión entre el CU17 y el CU18 ya que, durante el registro de la realización de una prueba, el médico puede añadir una incidencia. 
•	Relación de herencia entre el CU11 y CU12 porque prescribir una prueba de seguimiento es una forma de solicitar una prueba diagnóstica.
Hemos creado los diagramas de casos de uso en Visual Paradigm. En cada uno, el rectángulo delimita el sistema (cliente o servidor). Los casos de uso se incluyen dentro del rectángulo y los actores que interactúan con el sistema fuera.

* Diagrama de casos de uso del cliente: representa las funcionalidades con las que interactúan los actores pacientes, médicos, personal administrativo y administradores del sistema.
![alt](url)
* Diagrama de casos de uso del servidor: representa los servicios y procesos que permiten proporcionar las funcionalidades del sistema.



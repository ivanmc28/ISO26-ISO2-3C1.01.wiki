## Requisitos  

| RF   | Descripción               | Actor         |
|------|---------------------------|---------------|
| RF01 | Consultar las citas programadas     | Paciente|
| RF02 | Confirmar la asistencia a sus citas programadas     | Paciente|
| RF03 | Solicitar un cambio de cita    | Paciente|
| RF04 | Solicitar la cancelación de una cita    | Paciente|
| RF05 | Notificaciones y recordatorios de citas, preparación previa y disponibilidad de informes       | Paciente|
| RF06 | Consulta del historial de pruebas realizadas | Paciente |
| RF07 | Comunicación de incidencias y encuestas de satisfacción    | Paciente |
| RF08 | Consultar la información relativa a pruebas de seguimiento y revisiones periódicas   | Paciente |
| RF09 | Solicitar pruebas diagnósticas incluyendo indicación clínica, justificación y nivel de prioridad    | Médico |
| RF10 | Prescripción de pruebas de seguimiento con periodicidad que generen automáticamente la necesidad de nuevas citas    | Médico |
| RF11 | Consultar el estado de sus solicitudes de pruebas    | Médico |
| RF12 | Consultar las agendas de realización disponibles    | Médico |
| RF13 | Creación de informes de las pruebas de sus pacientes    | Médico |
| RF14 | Consultar informes e imágenes de las pruebas de sus pacientes    | Médico |
| RF15 | Registro de realización de la prueba e incidencias    | Médico |
| RF16 | Registro de incidencias producidas durante una prueba    | Médico |
| RF17 | Consulta de estadísticas de sus solicitudes (tiempo de espera, uso de recursos)    | Médico |
| RF18 | Alta de pacientes en el sistema    | Personal Administrativo |
| RF19 | Modificar los datos de los pacientes registrados    | Personal Administrativo |
| RF20 | Dar de baja pacientes del sistema    | Personal Administrativo |
| RF21 | Asignar citas a las pruebas solicitas por médicos    | Personal Administrativo |
| RF22 | Permitir reprogramar citas    | Personal Administrativo |
| RF23 | Permitir cancelar citas    | Personal Administrativo |
| RF24 | Gestión de las agendas de los médicos para cada día    | Personal Administrativo |
| RF25 | Gestión de las listas de espera, prioridades y huecos de agenda    | Personal Administrativo |
| RF26 | Gestión de las prioridades de las pruebas    | Personal Administrativo |
| RF27 | Gestión de los huecos de agenda    | Personal Administrativo |
| RF28 | Generación de informes sobre ocupación de agendas   | Personal Administrativo |
| RF29 | Generación de informes sobre tiempos de espera    | Personal Administrativo |
| RF30 | Generación de informes sobre cancelaciones   | Personal Administrativo |
| RF31 | Configurar parámetros del sistema (tipos de prueba, protocolos, horarios, políticas de citación y prioridades)    | Administrador del sistema |
| RF32 | Gestión de roles y permisos    | Administrador del sistema |
| RF33 | Registrar y auditar las actividades realizadas en el sistema    | Administrador del sistema |
| RF34 | Registrar y auditar los accesos a datos clínicos    | Administrador del sistema |
| RF35 | Integración con SSO    | Administrador del sistema |
| RF36 | Integración con HCE    | Administrador del sistema |
| RF37 | Integración con plataforma de admisión de pacientes   | Administrador del sistema |
| RF38 | Integración con RIS/PACS    | Administrador del sistema |
| RF39 | Generar estadísticas globales y reportes de uso    | Administrador del sistema |

## Requisitos no funcionales
| ID | Descripción               |
|------|---------------------------|
| R1| El sistema deberá utilizar una arquitectura cliente-servidor     |
| R2| El sistema deberá permitir desarrollar aplicaciones clientes para distintos sistemas operativos de escritorio     |
| R3| El sistema deberá permitir desarrollar aplicaciones clientes para Android, iOS y ipadOS     |
| R4| El sistema deberá garantizar el acceso a través de una web     |
| R5| El sistema deberá incluir visores de imágenes compatibles con DICOM     |
| R6| El sistema deberá controlar el acceso a funcionalidades y datos mediante roles y permisos     |

## Actores
Se han identificado 4 actores que interactúan con el sistema
* Usuarios Pacientes
* Usuarios Médicos
* Personal Administrativo / Admisión
* Admninistradores del sistema



## Diagramas de casos de uso  
Los requisitos funcionales que hemos obtenido del enunciado se van a mapear en un solo caso de uso (1:1)



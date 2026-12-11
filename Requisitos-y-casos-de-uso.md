# 📋 Requisitos y casos de uso

Esta página recoge los requisitos del Sistema Integral de Gestión de Radiodiagnóstico e Imagen Médica, obtenidos del enunciado del SESCAM, los actores que interactúan con el sistema y los diagramas de casos de uso. Cada funcionalidad del enunciado se ha tratado como un requisito funcional independiente, según D-003 (ver [[Decisiones]]), y a cada requisito funcional le corresponde un caso de uso.

La descripción detallada de cada caso de uso (precondiciones, flujo, criterios de aceptación y plan de pruebas) está en [[Fichas de casos de uso]].

## Requisitos funcionales

| RF | Descripción | Actor | Caso de uso |
|---|---|---|---|
| RF01 | Consultar las citas programadas | Paciente | [CU01](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu01) |
| RF02 | Confirmar la asistencia a sus citas programadas | Paciente | [CU02](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu02) |
| RF03 | Solicitar un cambio de cita | Paciente | [CU03](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu03) |
| RF04 | Solicitar la cancelación de una cita | Paciente | [CU04](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu04) |
| RF05 | Enviar notificaciones y recordatorios de citas | Paciente | [CU05](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu05) |
| RF06 | Notificar la preparación previa para su prueba | Paciente | [CU06](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu06) |
| RF07 | Notificar cuando los informes estén disponibles | Paciente | [CU07](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu07) |
| RF08 | Consultar el historial de pruebas realizadas | Paciente | [CU08](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu08) |
| RF09 | Comunicar incidencias y responder encuestas de satisfacción | Paciente | [CU09](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu09) |
| RF10 | Consultar la información relativa a pruebas de seguimiento y revisiones periódicas | Paciente | [CU10](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu10) |
| RF11 | Solicitar pruebas diagnósticas incluyendo indicación clínica, justificación y nivel de prioridad | Médico | [CU11](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu11) |
| RF12 | Prescribir pruebas de seguimiento periódicas que generen automáticamente la necesidad de nuevas citas | Médico | [CU12](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu12) |
| RF13 | Consultar el estado de sus solicitudes de pruebas | Médico | [CU13](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu13) |
| RF14 | Consultar las agendas de realización disponibles | Médico | [CU14](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu14) |
| RF15 | Crear informes de las pruebas de sus pacientes | Médico | [CU15](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu15) |
| RF16 | Consultar informes e imágenes de las pruebas de sus pacientes | Médico | [CU16](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu16) |
| RF17 | Registrar la realización de una prueba | Médico | [CU17](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu17) |
| RF18 | Registrar las incidencias producidas durante una prueba | Médico | [CU18](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu18) |
| RF19 | Consultar estadísticas de sus solicitudes (tiempos de espera, uso de recursos) | Médico | [CU19](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu19) |
| RF20 | Dar de alta pacientes en el sistema | Personal Administrativo | [CU20](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu20) |
| RF21 | Modificar los datos de los pacientes registrados | Personal Administrativo | [CU21](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu21) |
| RF22 | Dar de baja pacientes del sistema | Personal Administrativo | [CU22](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu22) |
| RF23 | Asignar citas a las pruebas solicitadas por los médicos | Personal Administrativo | [CU23](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu23) |
| RF24 | Reprogramar citas | Personal Administrativo | [CU24](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu24) |
| RF25 | Cancelar citas | Personal Administrativo | [CU25](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu25) |
| RF26 | Gestionar las agendas de los médicos para cada día | Personal Administrativo | [CU26](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu26) |
| RF27 | Gestionar las listas de espera | Personal Administrativo | [CU27](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu27) |
| RF28 | Gestionar las prioridades de las pruebas | Personal Administrativo | [CU28](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu28) |
| RF29 | Gestionar los huecos de agenda | Personal Administrativo | [CU29](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu29) |
| RF30 | Generar informes de ocupación de agendas | Personal Administrativo | [CU30](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu30) |
| RF31 | Generar informes de tiempos de espera | Personal Administrativo | [CU31](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu31) |
| RF32 | Generar informes de cancelaciones | Personal Administrativo | [CU32](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu32) |
| RF33 | Configurar parámetros del sistema (tipos de prueba, protocolos, horarios, políticas de citación y prioridades) | Administrador del sistema | [CU33](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu33) |
| RF34 | Gestionar roles y permisos | Administrador del sistema | [CU34](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu34) |
| RF35 | Registrar y auditar las actividades realizadas en el sistema | Administrador del sistema | [CU35](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu35) |
| RF36 | Registrar y auditar los accesos a datos clínicos | Administrador del sistema | [CU36](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu36) |
| RF37 | Integrar el sistema con el inicio de sesión único (SSO) | Administrador del sistema | [CU37](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu37) |
| RF38 | Integrar el sistema con la historia clínica electrónica (HCE) | Administrador del sistema | [CU38](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu38) |
| RF39 | Integrar el sistema con la plataforma de admisión de pacientes | Administrador del sistema | [CU39](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu39) |
| RF40 | Integrar el sistema con RIS/PACS | Administrador del sistema | [CU40](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu40) |
| RF41 | Generar estadísticas globales y reportes de uso | Administrador del sistema | [CU41](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/wiki/Fichas-de-casos-de-uso#cu41) |

## Requisitos no funcionales

| ID | Descripción |
|---|---|
| R1 | El sistema deberá utilizar una arquitectura cliente-servidor |
| R2 | El sistema deberá permitir desarrollar aplicaciones cliente para distintos sistemas operativos de escritorio |
| R3 | El sistema deberá permitir desarrollar aplicaciones cliente para Android, iOS y iPadOS |
| R4 | El sistema deberá garantizar el acceso a través de una web |
| R5 | El sistema deberá incluir visores de imágenes compatibles con DICOM |
| R6 | El sistema deberá controlar el acceso a funcionalidades y datos mediante roles y permisos |

Los requisitos de calidad derivados de las características priorizadas en D-007 (ISO/IEC 25010) se documentan en [[Gestión de calidad]].

## 👤 Actores

Se han identificado 4 actores que interactúan con el sistema:

* **Paciente**
* **Médico**
* **Personal Administrativo** (admisión)
* **Administrador del sistema**

El enunciado indica que el médico puede utilizar las funcionalidades del paciente que le apliquen. En el diagrama se representa como una generalización entre ambos actores.

## 🧩 Diagramas de casos de uso

Siguiendo las recomendaciones del enunciado, se asigna un caso de uso a cada requisito funcional. En el diagrama de casos de uso del cliente se han definido las siguientes relaciones:

- **Extensión entre CU01 y CU02, CU03 y CU04.** Al consultar sus citas programadas (CU01), el paciente puede seleccionar una cita y, de forma opcional, confirmar su asistencia (CU02), solicitar un cambio (CU03) o solicitar su cancelación (CU04).
- **Extensión entre CU17 y CU18.** Al registrar la realización de una prueba (CU17), el médico puede añadir una incidencia (CU18).
- **Generalización entre CU11 y CU12.** Prescribir una prueba de seguimiento (CU12) es una forma específica de solicitar una prueba diagnóstica (CU11).

Los diagramas se han creado en Visual Paradigm. En cada uno, el rectángulo delimita el sistema (cliente o servidor); los casos de uso se sitúan dentro y los actores, fuera.

**Diagrama de casos de uso del cliente.** Representa las funcionalidades con las que interactúan pacientes, médicos, personal administrativo y administradores del sistema.

![Diagrama de casos de uso del cliente](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/docs/diagramas/Use%20Case%20Diagram1.jpg)

**Diagrama de casos de uso del servidor.** Representa los servicios y procesos que permiten proporcionar las funcionalidades del sistema.

![Diagrama de casos de uso del servidor](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/docs/diagramas/Use%20Case%20Diagram2.jpg)



# 🧭 Decisiones

Esta página resume las decisiones adoptadas por el equipo durante el proyecto. El registro completo, con el contexto, las alternativas valoradas, el motivo y las consecuencias de cada decisión, se mantiene en el repositorio:

**📄 [Abrir DECISIONS.md](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md)**

## 📝 Cómo se registra una decisión

- Cada decisión recibe un identificador correlativo `D-NNN` y se registra en `DECISIONS.md` con su fecha, la iteración a la que afecta y el acta en la que se aprobó.
- Cada entrada incluye **Contexto**, **Decisión**, **Alternativas**, **Motivo** y **Consecuencias**.
- Las decisiones se confirman en las reuniones del equipo y quedan reflejadas en las [[Actas de reuniones]]. Cuando aún no se han tratado en una reunión, figuran con «Acta: pendiente».
- Una decisión no se borra: si deja de aplicarse, una decisión posterior la sustituye y lo indica.

## 📋 Índice de decisiones

| ID | Decisión | Fecha | Iteración | Acta |
|---|---|---|---|---|
| [D-001](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-001--crear-el-proyecto-en-maven) | Crear el proyecto en Maven | 19/10 | 0 | 19/10 |
| [D-002](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-002--estructura-maven-multimódulo) | Estructura Maven multimódulo | 19/10 | 0 | 19/10 |
| [D-003](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-003--una-viñeta-de-consulta-y-gestión-es-un-requisito-o-son-dos) | ¿Una viñeta de «consulta y gestión» es un requisito o son dos? | 26/10 | 0 | 26/10 |
| [D-004](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-004--varios-casos-de-uso-por-iteración) | Varios casos de uso por iteración | 09/11 | 0 | 09/11 |
| [D-005](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-005--un-módulo-maven-por-iteración) | Un módulo Maven por iteración | 09/11 | 0 | 09/11 |
| [D-006](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-006--replanificación-de-las-iteraciones) | Replanificación de las iteraciones | 09/11 | 0 | 09/11 |
| [D-007](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-007--características-de-calidad-prioritarias-iso-25010) | Características de calidad prioritarias (ISO 25010) | 09/11 | 0 | 09/11 |
| [D-008](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-008--centralizar-los-informes-de-pruebas-en-el-pom-principal) | Centralizar los informes de pruebas en el POM principal | 16/11 | pendiente | 30/11 |
| [D-009](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-009--reparto-de-los-casos-de-uso) | Reparto de los casos de uso | 12/11 | 0 | 30/11 |
| [D-009](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-009--formulario-web-para-el-alta-de-pacientes) | Formulario web para el alta de pacientes | 16/11 | 4 | 30/11 |
| [D-010](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-010--cu23-se-hace-antes-que-cu11) | CU23 se hace antes que CU11 | 12/11 | 5 y 7 | 30/11 |
| [D-011](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-011--interfaz-javafx-para-el-alta-de-pacientes) | Interfaz JavaFX para el alta de pacientes | 23/11 | 4 | 30/11 |
| [D-012](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-012--interfaz-javafx-para-gestión-de-roles-y-permisos-cu34) | Interfaz JavaFX para gestión de roles y permisos (CU34) | 25/11 | 2 | 30/11 |
| [D-013](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-013--actualizar-la-planificación-y-adelantar-la-primera-release) | Actualizar la planificación y adelantar la primera release | 30/11 | 4 | 30/11 |
| [D-014](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-014--mantener-la-agrupación-de-los-casos-de-uso-adelantados) | Mantener la agrupación de los casos de uso adelantados | 30/11 | 4 | 30/11 |
| [D-015](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-015--modificar-todos-los-datos-del-paciente-incluido-el-dni) | Modificar todos los datos del paciente, incluido el DNI | 23/11 | 4 | 07/12 |
| [D-016](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-016--mantener-la-estructura-maven-de-admisión-para-cu22) | Mantener la estructura Maven de admisión para CU22 | 03/12 | 4 | 07/12 |
| [D-017](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-017--publicar-la-v020-al-cerrar-la-iteración-4) | Publicar la v0.2.0 al cerrar la iteración 4 | 04/12 | 4 | 07/12 |
| [D-018](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-018--ubicación-de-cu33-en-servidor-y-cliente-iteración-2) | Ubicación de CU33 en servidor y cliente (Iteración 2) | 04/12 | 2 | 07/12 |
| [D-019](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-019--reparto-de-cu12-entre-it07-y-cliente) | Reparto de CU12 entre it07 y cliente | 04/12 | 7 | 07/12 |
| [D-020](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-020--repartir-las-validaciones-de-jornadas-y-citas-entre-cu26-cu23-y-cu24) | Repartir las validaciones de jornadas y citas entre CU26, CU23 y CU24 | 17/11 | 8 | 07/12 |
| [D-021](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-021--registro-inmutable-decorador-hce-y-visor-javafx-de-accesos-clínicos-cu36) | Registro inmutable, decorador HCE y visor JavaFX de accesos clínicos (CU36) | 07/12 | 3 | 07/12 |
| [D-022](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-022--aplicar-el-procedimiento-docente-de-cierre-de-releases) | Aplicar el procedimiento docente de cierre de releases | 07/12 | pendiente | 07/12 |
| [D-023](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-023--replanificación-por-retraso-de-3-días-en-cu23) | Replanificación por retraso de 3 días en CU23 | 07/12 | 5 | 07/12 |
| [D-024](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-024--registrar-el-médico-solicitante-y-los-estados-de-la-solicitud-cu13) | Registrar el médico solicitante y los estados de la solicitud (CU13) | 07/12 | 7 | 07/12 |
| [D-025](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-025--servidor-http-y-pantalla-javafx-del-informe-de-ocupación-cu30) | Servidor HTTP y pantalla JavaFX del informe de ocupación (CU30) | 08/12 | 12 | pendiente |
| [D-027](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-027--consulta-de-informes-e-imágenes-con-auditoría-de-accesos-cu16) | Consulta de informes e imágenes con auditoría de accesos (CU16) | 08/12 | 10 | pendiente |
| [D-028](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-028--desarrollar-cu16-desde-develop-mientras-cu15-y-cu17-siguen-en-revisión) | Desarrollar CU16 desde `develop` mientras CU15 y CU17 siguen en revisión | 08/12 | 10 | pendiente |
| [D-029](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-029--servidor-http-en-it10-y-pantalla-javafx-en-cliente-para-cu16) | Servidor HTTP en `it10` y pantalla JavaFX en `cliente` para CU16 | 08/12 | 10 | pendiente |
| [D-030](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-030--desarrollar-cu18-desde-develop-reutilizando-el-módulo-it10-de-cu16) | Desarrollar CU18 desde `develop` reutilizando el módulo `it10` de CU16 | 09/12 | 10 | pendiente |

**Decisiones sustituidas:** D-009 «Formulario web para el alta de pacientes» fue sustituida por D-011, que cambia el formulario HTML por una interfaz JavaFX.

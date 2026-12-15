# Autoevaluación y experiencia

## 1. Diario del proyecto

> Aspectos más importantes del proyecto, sobre todo los errores o imprevistos que nos obligaron a cambiar la planificación, y lo aprendido con GitHub y Maven.

### 1.1. Cronología por iteración

«Prevista» corresponde a la planificación revisada de D-013 y «real», a la fecha en que se integró y verificó todo el alcance (ver [[Planificación]]).

| Iteración | Fechas | Qué pasó | Impacto en la planificación | Enlace (acta / issue / PR) |
|---|---|---|---|---|
| It. 0 · Inicio | 19/10 – 09/11 (prevista hasta el 31/10) | Creamos el proyecto Maven con POM padre y los módulos `servidor` y `cliente`, definimos los 41 requisitos funcionales (un CU por RF) y agrupamos los CU en iteraciones con un módulo por iteración. | Las fechas originales (iteraciones del 01/11 al 14/11) no se cumplieron: replanificamos las iteraciones 1 a 13 entre el 16/11 y el 11/12 (D-006). | [Acta 19/10](Acta-19-10) · [Acta 26/10](Acta-26-10) · [Acta 09/11](Acta-09-11) · [#5](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/5) · [#11](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/11) · [#13](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/13) |
| It. 1 · Integraciones | 17/11 – 17/11 | Integramos CU37 a CU40 en el módulo `integracion` con SSO, HCE, admisión y RIS/PACS simulados. El día antes centralizamos Surefire, JaCoCo y Site en el POM padre (D-008). | Se cerró en plazo. Su API sirvió de base para todos los módulos posteriores. | [#58](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/58) · [#61](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/61) · [v0.1.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.1.0) |
| It. 2 · Administración | 23/11 – 04/12 (prevista 03/12) | CU34 se integró primero como formulario web y después con JavaFX (D-012). CU33 se quedó en `servidor` y `cliente` sin crear `it02` (D-018). | Un día de retraso. Se solapó con las iteraciones 3 y 4 (D-013). | [#64](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/64) · [#74](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/74) · [#82](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/82) · [Acta 07/12](Acta-07-12) |
| It. 3 · Auditoría | 25/11 – 07/12 (prevista 04/12) | CU35 entró en `it03` y CU36 añadió el registro inmutable y el decorador `HceAuditada` sin modificar `integracion` (D-021). | Tres días de retraso. CU35 salió en la v0.2.0 y CU36, en la v0.3.0. | [#75](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/75) · [#87](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/87) · [Acta 07/12](Acta-07-12) |
| It. 4 · Pacientes | 26/11 – 04/12 | CU20 empezó como formulario HTML (D-040) y pasó a JavaFX (D-011). CU21 permite modificar también el DNI (D-015). CU22 se hizo sin crear `it04` (D-016). | Adelantamos la primera release, [v0.1.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.1.0), al 30/11 como hito intermedio y cerramos la iteración con la [v0.2.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.2.0) (D-013, D-017). | [#60](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/60) · [#63](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/63) · [#72](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/72) · [#81](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/81) · [Acta 30/11](Acta-30‐11) |
| It. 5 · Gestión de citas | 05/12 – 12/12 (prevista 09/12) | CU23 se retrasó y su primer PR tuvo que sustituirse por una rama limpia. CU24, CU25 y CU29 se encadenaron sobre CU23, así que hubo que abrir el CI a esas ramas base. Tras integrar se detectó el vínculo cruzado con la lista de espera ([#99](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/99)). | Ampliamos 3 días el plazo de CU23 sin recortar el alcance (D-023). La corrección de #99 dio lugar a D-034. | [#97](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/97) · [#98](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/98) · [#95](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/95) · [#111](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/111) · [#116](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/116) |
| It. 6 · Citas del paciente | 05/12 – 14/12 (prevista 10/12) | CU01 a CU04 se integraron juntos en `it06`, que lee las citas de `it05` mediante una interfaz. El paciente solicita los cambios y Admisión los tramita (D-036). | Cuatro días de retraso, porque dependía del contrato de citas de la iteración 5. | [#125](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/125) |
| It. 7 · Solicitudes médicas | 05/12 – 07/12 | CU11 se adelantó al 24/11. CU12 se repartió entre `it07` y `cliente` (D-019). CU13 añadió el médico solicitante y los estados de la solicitud (D-024). | Se cerró en plazo. CU11 salió en la v0.1.0, y CU12 y CU13 en la [v0.3.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.3.0). | [#65](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/65) · [#85](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/85) · [#101](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/101) · [#105](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/105) |
| It. 8 · Agendas y listas de espera | 05/12 – 13/12 (prevista 08/12) | CU14, CU26 y CU27 se integraron juntos en el módulo `agendas`. Las validaciones de jornadas y citas se repartieron entre CU26, CU23 y CU24 (D-020). CU28 llegó después y hubo que corregir jornadas y filtros ([#86](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/86)). | Cinco días de retraso por CU28, que salió en la v1.0.0. | [#62](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/62) · [#122](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/122) · [#130](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/130) |
| It. 9 · Notificaciones | 07/12 – 12/12 (prevista 11/12) | CU05, CU06 y CU07 se integraron en `it09`. Debatimos si CU09 pasaba a la iteración 11, pero finalmente se quedó en `it09` (D-038). | Un día de retraso. CU09 se integró el 14/12. | [#109](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/109) · [#118](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/118) · [#119](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/119) · [#129](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/129) · [#44](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/44) |
| It. 10 · Realización e informes clínicos | 07/12 – 10/12 (CU15 y CU17 integrados el 14/12) | CU16 y CU18 se desarrollaron desde `develop` mientras CU15 y CU17 seguían en revisión, reutilizando `it10` (D-028, D-030). Definimos el ciclo de vida de los informes (D-031). | El trabajo en paralelo evitó bloqueos, pero CU15 y CU17 tardaron en integrarse por la revisión. | [#103](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/103) · [#104](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/104) · [#88](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/88) · [#89](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/89) |
| It. 11 · Seguimiento del paciente | 07/12 – 14/12 (prevista 11/12) | CU10 se adelantó y CU08 llegó al final. El servidor de CU08 usa el mismo puerto (8091) que el de CU09. | Tres días de retraso. El conflicto de puertos queda como no conformidad (NC-01). | [#76](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/76) · [#123](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/123) · [#124](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/124) |
| It. 12 · Informes de gestión | 07/12 – 09/12 (pantallas y corrección hasta el 13/12) | CU30 se adelantó al 24/11 y CU31 y CU32 empezaron el 23/11. Después del cierre vimos que CU31 no leía los registros reales de solicitudes y citas ([#91](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/91)). | Tratamos #91 como un defecto y lo corregimos en una rama `bugfix/` (D-035), con las pantallas JavaFX de CU31 y CU32 el 12/12. | [#66](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/66) · [#68](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/68) · [#69](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/69) · [#117](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/117) |
| It. 13 · Estadísticas | 09/12 – 14/12 (prevista 11/12) | CU19 y CU41 calculan las métricas a partir de las solicitudes de `it07` y las citas de `it05` (D-037). | Tres días de retraso. Fue la última iteración de Construcción en cerrarse. | [#127](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/127) · [#128](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/128) |
| It. 14 · Transición | 12/12 – 15/12 (prevista 14/12) | Corregimos el arranque de las pantallas JavaFX ([#120](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/120)), escribimos la guía de despliegue y el manual, y renumeramos D-009 a D-040. Publicamos el producto como 1.0.0 en lugar de 0.4.0 (D-039) y alineamos las versiones de los módulos (D-041). | Un día de retraso: la release se cerró el mismo día de la entrega. `develop` avanzó a `1.1.0-SNAPSHOT`. | [#121](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/121) · [#133](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/133) · [#136](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/136) · [#137](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/137) · [v1.0.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v1.0.0) |


### 1.2. Errores que cambiaron la planificación

#### Planificación inicial poco realista
- **Cuándo:** It. 0. Lo detectamos el 09/11 y volvimos a ajustar la planificación el 30/11, durante la It. 4.
- **Qué ocurrió:** La planificación inicial reservaba un solo día a cada iteración, del 01/11 al 14/11, y las hacía una detrás de otra. Ese reparto no tenía en cuenta el tiempo real que podíamos dedicar ni las dependencias entre casos de uso. Al llegar al 09/11 no se había cumplido ninguna fecha.
- **Cómo nos afectó:** Tuvimos que rehacer la planificación. Las iteraciones 1 a 13 pasaron a ir del 16/11 al 11/12 (D-006). Aun así, el 30/11 seguíamos con retraso y tuvimos que replanificar otra vez.
- **Cómo lo resolvimos:** En la segunda replanificación (D-013) permitimos que las iteraciones se solaparan cuando sus dependencias lo permitían. También adelantamos la primera release (v0.1.0) a un hito intermedio, para tener antes una versión publicada. Con esto se cerró Construcción y la entrega se mantuvo el 15/12.
- **Qué haríamos distinto:** Estimaríamos el esfuerzo de cada caso de uso por separado, teniendo en cuenta las dependencias entre iteraciones, y planificaríamos desde el principio el trabajo en paralelo. También revisaríamos la planificación en cada reunión, en lugar de esperar a ir muy retrasados.

<!-- Repetir por cada problema importante -->

### 1.3. GitHub
- **Flujo de ramas (main / develop / feature / release / chore):** Funcionó trabajar cada caso de uso en su rama `feature/` y entrar siempre por PR a `develop`. Lo que más nos costó fue el cierre de releases (`release/`, PR a `main`, etiqueta, vuelta a `develop` y rama `chore/` para la siguiente `-SNAPSHOT`), sobre todo mantener alineadas las versiones de los módulos. También costaron los CU dependientes, como CU23 a CU25, que se encadenaron en ramas sobre otras ramas.
- **Pull requests y revisiones:** Cada PR necesitó revisión y el CI en verde. Al trabajar en paralelo hubo conflictos en `DECISIONS.md`, con números de decisión repetidos que tuvimos que renumerar, y en los POM. Algunos PR crecieron demasiado y hubo que rehacerlos, como el de CU23 (#92, sustituido por #97).
- **Issues y tablero:** Un issue por caso de uso con la plantilla del proyecto, y otro por cada fallo detectado (#86, #91, #99 y #120), corregido en una rama `bugfix/`.
- **CI (GitHub Actions):** Ejecuta `mvn -B verify` con Java 21 en cada push y PR. Los fallos venían casi siempre de versiones del POM padre desalineadas entre ramas y de pruebas rotas al integrar módulos que dependían unos de otros.
- **Wiki y actas:** Una página por acta con plantilla común y un índice. Las decisiones se registran en `DECISIONS.md` con su enlace al acta, y los planes y resultados de pruebas, en páginas de la wiki por caso de uso.

### 1.4. Maven
- **Estructura multimódulo y POM padre:** Un POM padre (`radiodiagnostico`) con un módulo por iteración (D-005) nos permitió compilar y probar todo con un solo `mvn verify`. Lo que más problemas dio fue mantener el `<parent><version>` igual en todos los módulos: cada vez que cambiaba el padre, alguna rama quedaba desalineada y fallaba el CI. También tuvimos que cuidar las dependencias internas para no crear ciclos; por ejemplo, `agendas` no puede depender de `it05` porque `it05` ya depende de `agendas`. Algunos CU se quedaron en `servidor` y `cliente` en lugar de crear un módulo nuevo (D-016 y D-018).
- **Versionado y releases (`-SNAPSHOT`, `release/x.y.z`, etiquetas):** Las primeras releases (v0.1.0 y v0.2.0) las cerramos ajustando las versiones a mano. A partir del 07/12 aplicamos el procedimiento de la asignatura (D-022): `develop` en `-SNAPSHOT`, rama `release/` para publicar y rama `chore/` para avanzar a la siguiente versión. La incidencia más repetida fue que algunos módulos cambiaban de código sin subir su versión. Al final decidimos publicar la 1.0.0 en lugar de la 0.4.0 (D-039) y alinear las versiones de los módulos con ella (D-041).
- **Pruebas y cobertura (Surefire, JaCoCo, umbral del 75 %):** Centralizamos Surefire y JaCoCo en el POM padre (D-008), con una regla de JaCoCo que exige un 75 % de cobertura de líneas por módulo. En la v1.0.0 pasan las 929 pruebas y todos los módulos superan el 75 %; el más bajo es `it06`, con un 81,1 %. La mayor dificultad fue probar las pantallas JavaFX sin pantalla real, en el CI.
- **Generación del sitio (`site`, `site:stage`):** El sitio no se genera en el CI. Lo generamos en local con `mvn clean install site site:stage` y de ahí sacamos las capturas de Surefire y JaCoCo para la wiki.

---

**Nota que creemos que vamos a obtener:** 8,5 / 10

### 2.1. Justificación
- **Puntos fuertes:** Entregamos los 41 casos de uso en la v1.0.0. Pasan las 929 pruebas sin fallos y todos los módulos superan el 75 % de cobertura de líneas; el más bajo es `it06`, con un 81,1 %. Hemos seguido Git Flow con PR revisados y CI, y publicado cuatro releases con el procedimiento de la asignatura. Cada decisión está registrada en `DECISIONS.md` con su contexto y su motivo. La wiki incluye planes de pruebas por caso de uso, una guía de despliegue y un manual de usuario.
- **Puntos débiles:** Tuvimos que replanificar dos veces y varias iteraciones se cerraron con retraso. Faltan diagramas de análisis y diseño de algunos casos de uso. Hay decisiones de la fase final que no llegaron a aprobarse en acta. Diez casos de uso tienen servicio pero no pantalla, y los datos se guardan en memoria, sin persistencia.
- **Grado de cumplimiento de lo planificado:** 41 de 41 casos de uso completados e integrados (100 %). Las 15 iteraciones están cerradas y el producto se entregó el 15/12, en la fecha prevista. La v0.1.0 se adelantó al 30/11 y, después, se publicaron la v0.2.0, la v0.3.0 y la v1.0.0.

### 2.2. Traza de un requisito funcional (de requisito a release)

**Requisito elegido:** RF21 – Modificar los datos de los pacientes registrados

| Paso | Artefacto | Enlace |
|---|---|---|
| 1 | Requisito funcional | [RF21 en Requisitos y casos de uso](Requisitos-y-casos-de-uso#requisitos-funcionales) |
| 2 | Caso de uso y ficha | [CU21 en Fichas de casos de uso](Fichas-de-casos-de-uso#cu21) |
| 3 | Diagramas de análisis y diseño | [CU21 en Análisis y diseño](An%C3%A1lisis-y-dise%C3%B1o#cu21--modificar-los-datos-de-pacientes) |
| 4 | Issue | [#25](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/25) |
| 5 | Rama `feature/CU21` | [feature/CU21](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/tree/feature/CU21) |
| 6 | Commits principales | [7d0399b](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/commit/7d0399b) modificación con registro compartido · [bb4552e](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/commit/bb4552e) usuario y fecha de cada cambio · [61d3049](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/commit/61d3049) API HTTP · [a653f79](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/commit/a653f79) pantalla JavaFX |
| 7 | Pruebas JUnit, tabla de casos y resultados | [Plan de pruebas del CU21](CU21‐Plan‐de‐pruebas) · [docs/pruebas/CU21.md](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/22eaf13/docs/pruebas/CU21.md) |
| 8 | Pull request a `develop` (CI en verde y aprobación) | [PR #72](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/72), integrado el 30/11 |
| 9 | Rama `release/x.y.z` y PR a `main` | [release/0.2.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/tree/release/0.2.0) · [PR #83](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/83) · vuelta a `develop` con el [PR #84](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/84) |
| 10 | Etiqueta y Release en GitHub | [v0.2.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.2.0) (04/12) |
| 11 | Acta en la que se registra | [Acta 07/12](Acta-07-12): D-015 (se puede modificar también el DNI) y D-017 (publicación de la v0.2.0) |

Esta traza muestra que el proceso deja rastro de principio a fin. El requisito se convierte en una ficha con criterios de aceptación y en diagramas, y se desarrolla en una rama propia ligada a su issue. Las pruebas se diseñan antes de integrar y el código entra en `develop` solo por PR con el CI en verde. Se publica con el procedimiento de release y la decisión de diseño que surgió por el camino (D-015) queda aprobada en acta.

---

## 3. Autoevaluación personal

### Iván Mozos Cabañas (Coordinador del equipo)
- **Nota individual que creo merecer:** 9 / 10
- **Justificación:** Como coordinador, creé el repositorio y protegí `main` y `develop` para que todo entrara por PR con revisión. Propuse el reparto de los casos de uso (D-009), me encargué de las entregas y, en la recta final, revisé y fusioné buena parte de los PR del equipo y fui avisando de lo que le faltaba a cada uno. Implementé y probé mis seis casos de uso (CU11, CU12, CU13, CU30, CU31 y CU32), cada uno con su servidor HTTP, su pantalla JavaFX, sus pruebas JUnit y su plan de pruebas en la wiki. Lo que haría mejor: al principio tardé en revisar los PR de los compañeros y dejé las pantallas para el final.
- **Qué he aprendido / en qué he mejorado:** a coordinar a un equipo que trabaja sobre el mismo repositorio: repartir el trabajo, decidir el orden de los merges y resolver los conflictos entre ramas. También a organizar un proyecto Maven multimódulo con sus versiones y releases, y a probar pantallas JavaFX para que pasen en el CI

### Álvaro García Alonso (Ingeniero de casos de uso)
- **Nota individual que creo merecer:** 9 / 10
- **Justificación:** Como ingeniero de casos de uso, redacté las decisiones sobre los requisitos (D-003), elaboré los diagramas de casos de uso y mantuve la trazabilidad entre requisitos, casos de uso y decisiones. Implementé y probé los siete casos de uso que tenía asignados. Cada uno incluye su servidor HTTP, su pantalla JavaFX, sus pruebas JUnit y su plan de pruebas en la wiki.
- **Qué he aprendido / en qué he mejorado:** a utilizar Git y GitHub en un proyecto en equipo: trabajar con ramas `feature/`, `bugfix/`, `release/` y `chore/`, abrir pull requests y revisarlos, resolver conflictos, etiquetar versiones y publicar releases

### Carlos González Navarro (Analista de sistemas)
- **Nota individual que creo merecer:** 8.5 / 10
- **Justificación:** Como analista de sistemas, creo que merezco un 8.5 porque he cumplido con la captura de requisitos y los modelos de análisis del dominio, sacando además adelante varios casos de uso completos con sus pruebas y documentación en la Wiki y DECISIONS.md. Pese a algunos imprevistos de planificación y conflictos en Git, supe resolverlos a tiempo para mantener el proyecto estable y verificado
- **Qué he aprendido / en qué he mejorado:** Técnicamente, he aprendido a trabajar de verdad en un flujo colaborativo con Git (ramas, Pull Requests y conflictos) y a manejar un proyecto en Maven midiendo calidad y cobertura con Surefire y JaCoCo. Además, he mejorado mucho a la hora de aterrizar requisitos en modelos claros desde el inicio para facilitar las pruebas y la integración con el resto del equipo.

### Miguel Ángel Molina Soto (Arquitecto)
- **Nota individual que creo merecer:** 8 / 10
- **Justificación:** Como arquitecto, creo que merezco un 8 porque he cumplido con el rol: redacté las decisiones que fijan la estructura del proyecto (D-004, varios casos de uso por iteración; D-005, un módulo Maven por iteración; D-006, replanificación; y D-007, características de calidad ISO 25010) e implementé el módulo `integracion` con las simulaciones de SSO, HCE, admisión y RIS/PACS (CU37 a CU40), cuya API usaron después otros módulos como `it03`, `it07` e `it10`. Este módulo tiene 29 pruebas y un 100 % de cobertura de líneas. Además, implementé y probé CU14, CU26 y CU27 en el módulo `agendas` y escribí en la wiki los planes de pruebas de mis siete casos de uso. No me pongo más nota porque mis aportaciones se concentraron en pocas fechas (17/11 y 11/12) y las validaciones y pruebas de CU14, CU26 y CU27 necesitaron correcciones tras la revisión de un compañero.
- **Qué he aprendido / en qué he mejorado:** Técnicamente, he aprendido a diseñar la arquitectura de un proyecto multimódulo con Maven, cuidando las dependencias entre módulos para evitar ciclos y midiendo calidad y cobertura con Surefire y JaCoCo. También he aprendido a aislar los sistemas externos tras interfaces simuladas para que el resto del equipo pudiera trabajar sin depender de ellos, y a trabajar de verdad en un flujo colaborativo con Git Flow (ramas, pull requests, CI y resolución de conflictos).

### Rodrigo Nieto de la Mata (Ingeniero de pruebas)
- **Nota individual que creo merecer:** 8 / 10
- **Justificación:** Como ingeniero de pruebas, trabajé en Java en la asignación (CU23), reprogramación (CU24) y cancelación de citas (CU25) y en la gestión de huecos de agenda (CU29), que comparte la disponibilidad con CU14. También trabajé en el cambio de prioridad de las pruebas pendientes y su efecto en la lista de espera de CU27 (CU28), en el historial de pruebas realizadas (CU08) y en la consulta de seguimientos y revisiones periódicas (CU10). Preparé ramas, PR y documentación de requisitos, análisis, diseño y pruebas. Los siete casos están en `develop` y en la v1.0.0, con pruebas unitarias y de integración en JUnit verificadas con Maven y JaCoCo.

  Usé ChatGPT y Codex para analizar el proyecto, generar código y pruebas, ejecutar verificaciones, localizar y corregir errores, preparar documentación y trabajar con GitHub. La integración de las citas se retrasó al encadenar ramas de distintos casos y ajustar las versiones de Maven. El equipo corrigió después un cruce en la lista de espera. Sigue pendiente entregar al paciente el aviso que genera CU24. En CU08 se comprobó en una prueba de integración la fecha registrada por CU17. El servidor de demostración arranca con su propio registro y comparte puerto con CU09.
- **Qué he aprendido / en qué he mejorado:** A organizar el trabajo en ramas, preparar cambios para revisión y usar la integración continua para detectar fallos entre módulos. Las pruebas me ayudaron a entender qué pasa cuando una cita cambia y hay que mantener al día la solicitud y la agenda. Para otro proyecto, acordaría desde el principio qué datos deben compartir los módulos y probaría su arranque conjunto antes de la entrega.

### Javier Sánchez-Bermejo Raez (Diseñador de interfaces)
- **Nota individual que creo merecer:** <7 / 10>
- **Justificación:Como responsable junto a mi compañero de pareja del Paso 3 del Problema 1 (Aparcamiento), creo que merezco un 7 porque he cumplido íntegramente con el rol asignado dentro del flujo de trabajo en cadena del equipo: implementé en JUnit 5 (AparcamientoTest.java) los 121 casos de prueba diseñados por la pareja anterior para las unidades Estancia y CalculadoraAparcamiento, cubriendo los criterios Each Use (22 casos), Pairwise (88 casos), cobertura de decisiones (5 casos) y MC/DC (7 casos), todos superados sin fallos ni errores. Mediante JaCoCo verifiqué un 100 % de cobertura de instrucciones y líneas (y un 93 % de ramas, justificado por la condición redundante en D5) en la lógica de negocio (aparcamiento.dominio), dejando fuera de alcance la capa de interfaz (aparcamiento.ui) conforme al diseño previo. Además, gestioné la integración siguiendo Git Flow (rama hotfix creada desde develop, subida mediante pull request #10 sin conflictos) y documenté los resultados y evidencias de cobertura en la Wiki del repositorio. No me pongo más nota porque mi contribución en este bloque se concentró principalmente en la fase final de implementación y verificación del ciclo, dependiendo de las entregas previas de análisis y diseño, y la configuración del entorno local (JDK 21, Maven y umbrales de JaCoCo) requirió varios ajustes iniciales antes de automatizar la ejecución.
- **Qué he aprendido / en qué he mejorado:Técnicamente, he aprendido a traducir diseños sistemáticos de caja negra (Each Use y Pairwise) y caja blanca (decisiones y MC/DC) a suites de pruebas automatizadas en JUnit 5, así como a configurar y analizar informes de ejecución y cobertura con Maven Surefire y JaCoCo diferenciando la lógica de negocio de la capa de presentación. A nivel metodológico, he reforzado el trabajo colaborativo real en Git Flow (gestión de ramas hotfix y develop, revisión mediante pull requests y trazabilidad documental en la Wiki del proyecto) y la importancia de respetar las especificaciones diseñadas por otros compañeros del equipo.

---

## 4. Evaluación de la asignatura

- **Valoración general:** <qué nos ha parecido>
- **Lo que nos ha gustado:**
  - <…>
- **Lo que no nos ha gustado:**
  - <…>
- **Qué cambiaríamos:**
  - <…>

---

## 5. Consejos para los alumnos del próximo curso

1. **Planificad con margen y en paralelo.** No pongáis una iteración por día. Estimad cada caso de uso, mirad qué depende de qué y dejad que se solapen las iteraciones independientes desde el principio. Revisad la planificación en cada reunión.
2. **Usad ramas pequeñas y PR cortos.** Una rama `feature/` por caso de uso, siempre desde `develop` actualizado. Integrad pronto y a menudo: cuanto más vive una rama, más conflictos tendréis. Pedid revisión de alguien distinto del autor.
3. **Cuidad las versiones de Maven desde el primer día.** Tened `develop` siempre en `-SNAPSHOT` y alinead el `<parent>` de todos los módulos cada vez que cambie. Subid la versión del módulo en el mismo PR que cambia su código y seguid el procedimiento de cierre de release.
4. **Diseñad las pruebas antes de programar.** Preparad la tabla de casos con clases de equivalencia, valores límite y conjetura de errores, y después escribid el JUnit. El 75 % de cobertura es el mínimo, no el objetivo: lo importante es que las aserciones detecten fallos.
5. **Escribid el acta el mismo día.** Que cada decisión tenga su entrada en `DECISIONS.md` con el acta que la aprueba, y que cada compromiso tenga responsable, fecha e issue. Completarlo después cuesta mucho más.
6. **Usad la IA, pero revisad lo que genera.** Ahorra mucho tiempo de código y pruebas, pero hay que darle diagramas e instrucciones claras y revisar siempre el resultado antes de integrarlo.
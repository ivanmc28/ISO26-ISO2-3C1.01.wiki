## Plan para la gestión de la calidad

Seguimos la norma **ISO/IEC 25010**, con la terminología de clase. Por ejemplo, la característica que la norma llama «capacidad de uso» es la que en la [D-007](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-007--características-de-calidad-prioritarias-iso-25010) llamamos «usabilidad».

Este plan recoge qué características de calidad son importantes para nuestro sistema, por qué las hemos elegido y cómo controlamos su cumplimiento durante el desarrollo. Para cada característica establecemos requisitos medibles, criterios de aceptación y evidencias de verificación.

Seguimos la idea de *quality by design*: convertimos la calidad en requisitos medibles, de R7 a R19, que se suman a los requisitos no funcionales R1 a R6 de [[Requisitos y casos de uso]]. Los comprobamos al cerrar cada iteración.

### Priorización de las características

Siguiendo el ejemplo de los coches de clase, cada interesado reparte un 100 % entre las ocho características y el peso global es la media. Añadimos al equipo de desarrollo como quinto interesado, porque es quien sufre la mantenibilidad.

| Interesado | Adec. funcional | Fiabilidad | Seguridad | Compatibilidad | Mantenibilidad | Capacidad de uso | Eficiencia de desempeño | Portabilidad |
|---|--:|--:|--:|--:|--:|--:|--:|--:|
| Paciente | 20 | 15 | 25 | 2 | 0 | 28 | 5 | 5 |
| Médico | 25 | 15 | 20 | 10 | 0 | 15 | 10 | 5 |
| Personal administrativo | 25 | 15 | 15 | 10 | 0 | 20 | 10 | 5 |
| Administrador | 10 | 15 | 25 | 20 | 15 | 5 | 5 | 5 |
| Equipo de desarrollo | 10 | 10 | 10 | 10 | 35 | 5 | 5 | 15 |
| **Peso global** | **18,0** | **14,0** | **19,0** | **10,4** | **10,0** | **14,6** | **7,0** | **7,0** |

Las seis características con más peso coinciden con las priorizadas en D-007. Eficiencia de desempeño y portabilidad quedan como secundarias: no tienen requisitos propios y solo se registran observaciones.

### Requisitos de calidad

Cada requisito indica la subcaracterística de ISO/IEC 25010 que concreta, la métrica, el umbral y cómo se verifica. El número de requisitos de cada característica sigue el orden de pesos: tres para seguridad y dos para cada una de las demás.

| ID | Característica · subcaracterística | Requisito | Métrica y umbral | Condiciones de medida | Verificación |
|---|---|---|---|---|---|
| R7 | Seguridad · Autenticidad | Toda ruta HTTP que devuelve o modifica datos exige un token SSO válido. Sin token, o con uno desconocido o revocado, responde `401`. | Servidores HTTP con prueba automatizada de `401` / servidores HTTP. **Umbral: 100 %** | `mvn -B verify` desde la raíz, Java 21 | Prueba JUnit del servidor de cada módulo que envía una petición sin token y comprueba `401` |
| R8 | Seguridad · Confidencialidad | Un usuario autenticado solo accede a las operaciones que permite su rol (R6). Si no tiene permiso, la respuesta es `403` y no se devuelven datos. | Servidores HTTP con prueba automatizada de `403` / servidores HTTP. **Umbral: 100 %** | Igual que R7 | Prueba JUnit que llama a la ruta con un rol no autorizado y comprueba `403` y el cuerpo sin datos |
| R9 | Seguridad · Responsabilidad | Todo acceso a la historia clínica electrónica queda registrado con usuario, paciente, fecha y hora, y el registro no se puede modificar. | Accesos a la HCE registrados / accesos realizados. **Umbral: 100 %**. Operaciones de modificación del registro disponibles: **0** | Pruebas de `it03` con la HCE simulada | Pruebas de CU36 sobre el decorador `HceAuditada` y el registro inmutable (D-021) |
| R10 | Adecuación funcional · Completitud funcional | El producto entregado implementa todos los casos de uso de la especificación. | CU implementados e integrados en la release / 41 CU. **Umbral: 100 %** en la release final | Contenido de la Release de GitHub | Tabla de iteraciones de [[Planificación]] y notas de la Release |
| R11 | Adecuación funcional · Corrección funcional | Cada caso de uso tiene pruebas trazadas a sus criterios de aceptación y la release se publica sin fallos. | Pruebas con fallo o error en la release. **Umbral: 0**. CU con plan de pruebas enlazado / CU implementados. **Umbral: 100 %** | `mvn -B clean verify` sobre la etiqueta de la release | Informes de Surefire por módulo y tabla de planes del [[Informe de pruebas]] |
| R12 | Fiabilidad · Tolerancia a fallos | Una entrada inválida (campo obligatorio ausente, formato incorrecto o duplicado) se rechaza con `400` o `409`, sin `500` y sin modificar el estado. | Casos de entrada inválida con estado comprobado tras el error / casos de entrada inválida diseñados. **Umbral: 100 %** | Pruebas JUnit y pruebas manuales de los planes de cada CU | Planes de pruebas: por ejemplo, CP-CU20-02 y CP-CU20-05, y CP-CU34-04 y CP-CU34-05 |
| R13 | Fiabilidad · Madurez | Los defectos detectados se corrigen y se cubren con una prueba de regresión antes de publicar. | Issues de tipo fallo abiertos que afectan a la release. **Umbral: 0** | Issues de GitHub en la fecha de la release | Revisión de issues al cierre y prueba de regresión enlazada en la corrección |
| R14 | Capacidad de uso · Protección frente a errores de usuario | Toda operación irreversible disponible en una pantalla pide confirmación antes de ejecutarse. | Operaciones irreversibles con confirmación / operaciones irreversibles con pantalla. **Umbral: 100 %** | Pantallas JavaFX del módulo `cliente` | Revisión de las pantallas y prueba manual de cancelar la confirmación |
| R15 | Capacidad de uso · Capacidad de aprendizaje | Cada pantalla tiene en el manual los pasos para usarla y los mensajes habituales. | Pantallas JavaFX descritas en el [[Manual de usuario]] / pantallas JavaFX. **Umbral: 100 %** | Clases JavaFX ejecutables de `cliente` | Comparación de las clases `Aplicacion*` con el manual al cerrar la release |
| R16 | Compatibilidad · Interoperabilidad | Los sistemas externos (SSO, HCE, admisión y RIS/PACS) se usan solo a través de las interfaces de `integracion`. Las implementaciones simuladas solo se crean en el `main` de cada servidor. | Clases de negocio que crean una implementación simulada. **Umbral: 0** | Código de `src/main` de todos los módulos salvo `integracion` | Búsqueda de `new *Simulado` en el código y revisión de los resultados |
| R17 | Compatibilidad · Coexistencia | Todos los servidores de la release pueden ejecutarse a la vez en la misma máquina. | Pares de servidores de distinto CU que usan el mismo puerto. **Umbral: 0** | Puertos definidos en los `main` y en la [[Guía de despliegue]] | Revisión de la tabla de puertos y arranque simultáneo de todos los servidores |
| R18 | Mantenibilidad · Capacidad de ser probado | Cada módulo Maven con código de producción mantiene una cobertura de líneas mínima. | Cobertura de líneas por módulo (JaCoCo, `BUNDLE`, `LINE`, `COVEREDRATIO`). **Umbral: ≥ 75 %** | `mvn -B verify` desde la raíz. La regla `check` del POM padre hace fallar la compilación por debajo del umbral | Informes de JaCoCo de cada módulo |
| R19 | Mantenibilidad · Modularidad | Las dependencias entre módulos van en un solo sentido: no hay ciclos, `integracion` no depende de ningún módulo y `cliente` no depende de ningún módulo de negocio. | Ciclos de dependencias entre módulos: **0**. Dependencias de `cliente` o `integracion` hacia módulos de negocio: **0** | `pom.xml` de cada módulo | Maven detiene la compilación si hay un ciclo. Revisión de las dependencias declaradas |

### Resultados en la v1.0.0 · 15/12/2026

Medidos sobre la [v1.0.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v1.0.0) (commit `2b7e8af`) con Java 21 y `mvn -B clean verify` desde la raíz.

| ID | Resultado | Estado |
|---|---|---|
| R7 | Los 10 módulos con servidor HTTP (`servidor`, `it03`, `it05`, `it06`, `it07`, `it09`, `it10`, `it11`, `it12` e `it13`) tienen pruebas de `401`. Las pantallas de `cliente` tienen pruebas de cómo muestran `401` y `403`. | Cumplido por módulo. Falta un inventario de rutas para comprobarlo ruta a ruta |
| R8 | Los mismos 10 módulos tienen pruebas de `403`. | Cumplido por módulo. Igual que R7 |
| R9 | El decorador `HceAuditada` de `it03` registra cada acceso a la HCE y sus pruebas de CU36 pasan. | Cumplido |
| R10 | 41 de 41 CU integrados en la v1.0.0. Diez CU solo tienen servicio y no tienen pantalla (CU14, CU15, CU17, CU18 y CU23 a CU27, más CU29); el manual lo indica. | Cumplido |
| R11 | 929 pruebas, 0 fallos, 0 errores y 0 omitidas. En el [[Informe de pruebas]] faltan por enlazar los planes de CU01 a CU04, CU09, CU19, CU23 a CU25, CU29, CU35 y CU41. | Pruebas cumplidas. Trazabilidad incompleta (NC-02) |
| R12 | Los planes revisados (CU20 y CU34) comprueban `400` y `409` y que el estado no cambia. | Cumplido en los planes revisados. Revisión del resto pendiente |
| R13 | Sin fallos abiertos asociados a la v1.0.0. Los defectos #91 (CU31) y #99 (CU23) se corrigieron con pruebas de regresión (D-035 y D-034). | Cumplido |
| R14 | La única operación irreversible con pantalla es la baja de paciente (CU22), que pide confirmación. Los cambios y cancelaciones de cita del paciente quedan como solicitudes que tramita Admisión. | Cumplido (1/1) |
| R15 | Las 15 pantallas JavaFX ejecutables aparecen en el manual de usuario. | Cumplido (15/15) |
| R16 | Las simulaciones solo se crean en los `main` de los 13 servidores. | Cumplido |
| R17 | `ServidorOpiniones` (CU09, `it09`) y `ServidorHistorial` (CU08, `it11`) usan el puerto 8091 y no pueden ejecutarse a la vez. Los servidores alternativos de 8087 y 8088 (`ServidorSolicitudes` y `ServidorSeguimientos`) están incluidos en los principales, así que no cuentan. | **No cumplido** (NC-01) |
| R18 | Todos los módulos superan el 75 % de líneas. El más bajo es `it06`, con un 81,1 %. | Cumplido |
| R19 | La compilación del reactor no detecta ciclos. `integracion` y `cliente` solo dependen del POM padre. | Cumplido |

**Observaciones sobre las características secundarias**

- **Portabilidad:** el equipo desarrolla en Windows y el CI compila y prueba en Ubuntu (`ubuntu-latest`, Temurin 21), sin diferencias.
- **Eficiencia de desempeño:** no se han medido los tiempos de respuesta. Todos los datos se guardan en memoria.

### No conformidades

| ID | Requisito | Descripción | Acción propuesta | Estado |
|---|---|---|---|---|
| NC-01 | R17 | CU08 y CU09 comparten el puerto 8091. | Asignar un puerto libre a uno de los dos servidores y actualizar su pantalla, la [[Guía de despliegue]] y el [[Manual de usuario]]. | Abierta |
| NC-02 | R11 | Faltan enlaces a los planes de pruebas de 12 CU, y CU35 no tiene plan. | Enlazar los planes de `docs/pruebas/` y redactar el de CU35. | Abierta |
| NC-03 | R7, R8 | La seguridad se comprueba por módulo, no ruta a ruta. | Hacer un inventario de rutas HTTP con su prueba de `401` y `403`. | Abierta |

### Impacto en la planificación y el coste

Estas horas se suman a las de cada iteración. Ninguna iteración llega a los dos días de esfuerzo: la más cargada, la 14, pasa de 80 a 90 horas, es decir, 1,9 días de equipo (90 horas entre 48). Por eso caben en las fechas previstas y la fecha de fin sigue siendo el 14/12/2026 de la D-006. La entrega sigue siendo el 15/12/2026.

El coste añadido es de 44 h × 26 €/h = **1.144 €**, y el coste total sube de 12.984 € a **14.128 €**. Las herramientas no añaden coste de licencia.


### Seguimiento

Al cierre de cada iteración revisamos el *quality gate* y las no conformidades en la reunión de equipo, y lo dejamos en acta. Una iteración supera el *quality gate* si:

1. `mvn -B verify` termina en verde en el CI, sin fallos ni errores (R11).
2. Cada módulo modificado tiene al menos un 75 % de cobertura de líneas (R18).
3. Cada servidor HTTP nuevo o modificado tiene pruebas de `401` y `403` (R7 y R8).
4. Cada CU cerrado tiene su plan de pruebas enlazado en el [[Informe de pruebas]] (R11).
5. No quedan fallos abiertos que afecten a lo que se publica (R13).


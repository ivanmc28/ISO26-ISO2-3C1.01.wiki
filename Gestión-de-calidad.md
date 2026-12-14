## Plan para la gestión de la calidad

Seguimos la norma **ISO/IEC 25010**, con la terminología de clase. Por ejemplo, la característica que la norma llama «capacidad de uso» es la que en la [D-007](Decisiones) llamamos «usabilidad».

Este plan recoge qué características de calidad son importantes para nuestro sistema, por qué las hemos elegido y cómo vamos a controlar su cumplimiento durante el desarrollo. Para cada característica establecemos requisitos medibles, criterios de aceptación y evidencias de verificación.

Seguimos la idea de *quality by design*: convertimos la calidad en requisitos medibles, de R7 a R19, además de los ya existentes R1 y R6, y los comprobamos al cerrar cada iteración.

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

### Impacto en la planificación y el coste

Estas horas se suman a las de cada iteración. Ninguna iteración llega a los dos días de esfuerzo: la más cargada, la 14, pasa de 80 a 90 horas, es decir, 1,9 días de equipo (90 horas entre 48). Por eso caben en las fechas previstas y la fecha de fin sigue siendo el 14/12/2026 de la D-006. La entrega sigue siendo el 15/12/2026.

El coste añadido es de 44 h × 26 €/h = **1.144 €**, y el coste total sube de 12.984 € a **14.128 €**. Las herramientas no añaden coste de licencia.

### Seguimiento

Al cierre de cada iteración revisamos el *quality gate* y las no conformidades en la reunión de equipo, y lo dejamos en acta. Los umbrales y los pesos son estimaciones que revisaremos con datos reales.
En esta página de la wiki vamos a aportar la correspondiente documentación de las fases del proyecto, las iteraciones, los costes estimados, las fechas de entrega y las versiones del software. Además estimaremos y discutiremos los costes de las licencias de los modelos LLM o el gasto en tokens, comparándolo con el coste humano tradicional.


## **Planificación del Proyecto y Fases PUD 🧩** 

**_Consideraciones generales_**:

(Hemos cogido varios datos de los ejemplos y ejercicios que vienen reflejados en las diapositivas y apuntes como las horas base de trabajo, sueldos medios de trabajadores, así como formas de calcular ciertos parámetros…)
Somos 6 personas y hemos decidido que la capacidad diaria de cada uno sea 8 horas, por ende, la capacidad total diaria es: 48 horas (6x8h).
Los salarios de cada integrante es:

- Coordinador / Jefe de Proyecto: 35 €/h
- Ingeniero de Casos de Uso: 30 €/h
- Analista de Sistemas: 28 €/h
- Arquitecto: 24 €/h
- Ingeniero de Pruebas: 20 €/h  
- Diseñador de Interfaces: 19 €/h

Para realizar los calculos correspondientes hemos considerado hacer una media de los salarios del equipo: 26 euros/hora.
El coste se calcula como las horas del proyecto multiplicadas por el salario media
Mientras que los días estimados los hemos calculado así: Días = horas / (6 * 8h) Siendo 6 el número de integrrantes.
Los costes de It.0 (1.000 €) e It.14 (2.000 €) son fijos por restricción del enunciado del proyecto.
Cálculo de días: Horas totales divididas entre 48.

| Iteración | Fase | Casos de Uso | RADIP | Horas | Coste | Días (Esfuerzo) | Inicio | Fin |
|---|---|---|---|---|---|---|---|---|
| 0 | Inicio | Visión, casos de uso y plan | No aplica | 40 | 1.000 € (Fijo) | 0,83 | 31/10/2026 | 31/10/2026 |
| 1 | Elaboración | CU37, CU38, CU39, CU40 | R:10, A:15, D:15, I:14, P:12 | 66 | 1.716 € | 1,38 | 01/11/2026 | 01/11/2026 |
| 2 | Elaboración | CU33, CU34 | R:4, A:4, D:4, I:4, P:4 | 20 | 520 € | 0,42 | 02/11/2026 | 02/11/2026 |
| 3 | Elaboración | CU35, CU36 | R:2, A:4, D:4, I:4, P:2 | 16 | 416 € | 0,33 | 03/11/2026 | 03/11/2026 |
| 4 | Elaboración | CU20, CU21, CU22 | R:4, A:4, D:4, I:6, P:4 | 22 | 572 € | 0,46 | 04/11/2026 | 04/11/2026 |
| 5 | Construcción | CU23, CU24, CU25, CU29 | R:6, A:7, D:7, I:9, P:6 | 35 | 910 € | 0,73 | 05/11/2026 | 05/11/2026 |
| 6 | Construcción | CU01, CU02, CU03, CU04 | R:4, A:4, D:5, I:8, P:4 | 25 | 650 € | 0,52 | 06/11/2026 | 06/11/2026 |
| 7 | Construcción | CU11, CU12, CU13 | R:5, A:7, D:8, I:6, P:5 | 31 | 806 € | 0,65 | 07/11/2026 | 07/11/2026 |
| 8 | Construcción | CU14, CU26, CU27, CU28 | R:6, A:8, D:10, I:8, P:6 | 38 | 988 € | 0,79 | 08/11/2026 | 08/11/2026 |
| 9 | Construcción | CU05, CU06, CU07, CU09 | R:5, A:5, D:6, I:9, P:5 | 30 | 780 € | 0,63 | 09/11/2026 | 09/11/2026 |
| 10 | Construcción | CU15, CU16, CU17, CU18 | R:6, A:9, D:10, I:9, P:6 | 40 | 1.040 € | 0,83 | 10/11/2026 | 10/11/2026 |
| 11 | Construcción | CU08, CU10 | R:2, A:3, D:3, I:4, P:2 | 14 | 364 € | 0,29 | 11/11/2026 | 11/11/2026 |
| 12 | Construcción | CU30, CU31, CU32 | R:4, A:5, D:6, I:6, P:4 | 25 | 650 € | 0,52 | 12/11/2026 | 12/11/2026 |
| 13 | Construcción | CU19, CU41 | R:3, A:5, D:5, I:5, P:4 | 22 | 572 € | 0,46 | 13/11/2026 | 13/11/2026 |
| 14 | Transición | No hay | No aplica | 80 | 2.000 € (Fijo) | 1,67 | 14/11/2026 | 14/11/2026 |
| **Total** | | | | **504** | **12.984 €** | | | |


## Implementación de la inteligencia artificial y su coste/rendimiento 🤖
Al planificar el proyecto, usar agentes de IA cambia bastante cómo calculamos los tiempos. Como la herramienta nos genera el código, ahorramos muchas horas a la hora de programar y preparar las pruebas base. A cambio, el equipo humano se centra mucho más en el análisis y el diseño, dejando muy claros los diagramas para que el agente sepa exactamente qué tiene que hacer. Además, hemos dejado tiempo extra para revisar a fondo el código que nos devuelve y corrgir sus fallos, evitando confiarnos demasiado. En cuanto al dinero, los 12.984 € del presupuesto final cubren solo nuestras horas de trabajo (calculadas a una media de 26 €/hora para los 6 miembros del equipo), ya que la IA nos sale gratis usando la licencia de la UCLM en lugar de pagar por ella.

## Nueva planificación
La planificación incorpora la replanificación de D-006 y el solapamiento de iteraciones recogido en [D-013][d013], aprobada en el [acta del 30/11](Acta-30‐11). Las fechas corresponden a 2026. El fin real se registra cuando se completa y verifica todo el alcance de la iteración. Una versión puede incluir casos de uso de una iteración que siga abierta.

Según [D-013][d013], la primera release, [v0.1.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.1.0), se adelantó a un hito intermedio de la iteración 4 y se publicó el 30/11. Incluye CU20, CU34, CU11, CU30 y CU37–CU40. Las fechas de cierre previstas son el 04/12 para Elaboración, el 11/12 para Construcción y el 14/12 para Transición, con entrega el 15/12.

**Iteraciones solapadas ([D-013][d013])**

- **Elaboración:** las iteraciones 2, 3 y 4 avanzan en paralelo del 26/11 al 03/12.
- **Construcción:** las iteraciones 5 a 8 empiezan el 05/12; las iteraciones 9 a 12 se suman el 07/12, y la 13 el 09/12. Del 07/12 al 11/12 coinciden todas las que siguen abiertas.
- **Transición:** la iteración 14 empieza el 12/12, después del cierre previsto de Construcción, y no se solapa con otras.


| It. | Fase | Casos de uso | Inicio | Fin previsto | Fin real | Versión del módulo | Release publicada | Decisión de desviación |
|---|---|---|---|---|---|---|---|---|
| 0 | Inicio | Visión, requisitos, Maven y configuración | 19/10 | 31/10 | Cerrada al 09/11, según D-006 | POM padre 0.1.0 | — | D-006 |
| 1 | Elaboración | Integraciones · CU37–CU40 | 17/11 | 17/11 | 17/11 | integracion 0.1.0 · 1.0.0 en v1.0.0 (D-041) | [v0.1.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.1.0) · CU37–CU40 | D-006, [D-013][d013] |
| 2 | Elaboración | Administración · CU33, CU34 | 23/11 | 03/12 | 04/12 | cliente 1.3.0 y servidor 1.2.0. En v1.0.0: cliente 1.4.0 y servidor 1.2.0 | [v0.1.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.1.0) · CU34. [v0.3.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.3.0) · CU33 | D-012 · JavaFX. [D-013][d013] · Paralelo con It. 3 y 4 |
| 3 | Elaboración | Auditoría · CU35, CU36 | 25/11 | 04/12 | 07/12 | it03 0.1.0 (CU35) · 0.2.0 (CU36) · 1.0.0 en v1.0.0 (D-041) | [v0.2.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.2.0) · CU35. [v0.3.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.3.0) · CU36 | [D-013][d013] · Paralelo con It. 2 y 4 |
| 4 | Elaboración | Pacientes · CU20, CU21, CU22 | 26/11 | 04/12 | 04/12 | cliente y servidor 1.2.0. En v1.0.0: cliente 1.4.0 y servidor 1.2.0 | [v0.1.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.1.0) · CU20. [v0.2.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.2.0) · CU21 y CU22 | D-011 · JavaFX. [D-013][d013] · Paralelo con It. 2 y 3; adelanto de la release [v0.1.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.1.0). D-014 · CU20 adelantado. D-017 · Release de cierre de la It. 4 |
| 5 | Construcción | Gestión de citas · CU23, CU24, CU25, CU29 | 05/12 | 09/12 | 12/12 | it05 1.0.0 | [v1.0.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v1.0.0) · CU23, CU24, CU25 y CU29 | [D-013][d013] · Paralelo con It. 6 a 13. Revisar D-010 porque CU11 ya está integrado |
| 6 | Construcción | Citas del paciente · CU01, CU02, CU03, CU04 | 05/12 | 10/12 | 14/12 | it06 1.0.0 | [v1.0.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v1.0.0) · CU01–CU04 | [D-013][d013] · Paralelo con It. 5 y 7 a 13, sujeto al contrato de citas |
| 7 | Construcción | Solicitudes médicas · CU11, CU12, CU13 | 05/12 | 07/12 | 07/12 | it07 0.1.0 (CU11) · 0.2.0 (CU12, CU13) · 1.0.0 en v1.0.0 (D-041). cliente 1.3.0 · 1.4.0 en v1.0.0 | [v0.1.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.1.0) · CU11. [v0.3.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.3.0) · CU12 y CU13 | [D-013][d013] · Paralelo con It. 5, 6 y 8 a 12. D-014 · CU11 adelantado. D-017 · CU12 empezado el 04/12. D-019 · Reparto de CU12. D-024 · CU13 |
| 8 | Construcción | Agendas y listas de espera · CU14, CU26, CU27, CU28 | 05/12 | 08/12 | 13/12 | agendas 0.1.0 (CU14, CU26, CU27) · 1.0.0 (CU28) | [v0.3.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.3.0) · CU14, CU26 y CU27. [v1.0.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v1.0.0) · CU28 | [D-013][d013] · Paralelo con It. 5 a 7 y 9 a 12. D-014 · CU14, CU26 y CU27 adelantados |
| 9 | Construcción | Notificaciones · CU05, CU06, CU07 | 07/12 | 11/12 | 12/12 | it09 1.0.0 | [v1.0.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v1.0.0) · CU05, CU06, CU07 y CU09 | [D-013][d013] · Paralelo con It. 5 a 8 y 10 a 13. Traslado de CU09 pendiente de aprobar |
| 10 | Construcción | Realización e informes clínicos · CU17, CU18, CU15, CU16 | 07/12 | 10/12 | 10/12 | it10 1.0.0 | [v1.0.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v1.0.0) · CU15, CU16, CU17 y CU18 | [D-013][d013] · Paralelo con It. 5 a 9 y 11 a 13 |
| 11 | Construcción | Seguimiento del paciente · CU08, CU10, CU09 | 07/12 | 11/12 | 14/12 | it11 1.0.0 (CU08, CU10). CU09 en it09 1.0.0 (D-038) | [v1.0.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v1.0.0) · CU08, CU10 y CU09 | [D-013][d013] · Paralelo con It. 5 a 10, 12 y 13. D-014 · CU10 adelantado. Traslado de CU09 pendiente de aprobar |
| 12 | Construcción | Informes de gestión · CU30, CU31, CU32 | 07/12 | 09/12 | 09/12 | it12 0.1.0 (CU30, CU31) · 1.0.0 (CU32) | [v0.1.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.1.0) · CU30. [v0.3.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v0.3.0) · CU31. [v1.0.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v1.0.0) · CU32 | [D-013][d013] · Paralelo con It. 5 a 11 y 13. D-014 · CU30 adelantado. CU31 y CU32 también empezados el 23/11 |
| 13 | Construcción | Estadísticas · CU19, CU41 | 09/12 | 11/12 | 14/12 | it13 1.0.0 | [v1.0.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v1.0.0) · CU19 y CU41 | [D-013][d013] · Paralelo con It. 5, 6 y 9 a 12 |
| 14 | Transición | Integración final, regresión, despliegue y manual | 12/12 | 14/12 | 15/12 | POM padre 1.0.0. Módulos en 1.0.0, salvo cliente 1.4.0 y servidor 1.2.0 (D-041) | [v1.0.0](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/releases/tag/v1.0.0) · Release final con los 41 CU | Entrega el 15/12 |

[d013]: https://github.com/ivanmc28/ISO26-ISO2-3C1.01/blob/develop/DECISIONS.md#d-013--actualizar-la-planificación-y-adelantar-la-primera-release
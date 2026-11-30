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


Iteración | Fase | Caso de uso | Inicio | Fin previsto | Fin real | Versión del módulo | Release | Decisión de desviación
-- | -- | -- | -- | -- | -- | -- | -- | --
0 | Inicio | Visión, requisitos, Maven y configuración | 19/10 | 31/10 | Cerrada a 09/11, según D-006 | POM padre 0.1.0-SNAPSHOT | — | D-006
1 | Elaboración | Integraciones. CU37 SSO, CU38 HCE, CU39 admisión, CU40 RIS/PACS | 17/11 | 02/12 | — | integracion 0.1.0-SNAPSHOT | 0.1.0 · CU37–CU40 | D-006
2 | Elaboración | Administración. CU33 parámetros, CU34 roles y permisos | 23/11 | 03/12 | — | cliente y servidor 1.0.0-SNAPSHOT | 0.1.0 · CU34 | D-012 · JavaFX
3 | Elaboración | Auditoría. CU35 actividades, CU36 accesos clínicos | 25/11 | 04/12 | — | Pendiente | Pendiente | Solapamiento con It. 4 por registrar
4 | Elaboración | Pacientes. CU20 alta, CU21 modificación, CU22 baja | 16/11 | 04/12 | — | cliente y servidor 1.0.0-SNAPSHOT | 0.1.0 · CU20 | D-011 · JavaFX. Adelanto de la release por aprobar
5 | Construcción | Gestión de citas. CU23 asignar, CU24 reprogramar, CU25 cancelar, CU29 huecos | 05/12 | 09/12 | — | Pendiente | Pendiente | Revisar D-010, ya que CU11 está integrado
6 | Construcción | Citas del paciente. CU01 consultar, CU02 confirmar, CU03 solicitar cambio, CU04 solicitar cancelación | 05/12 | 10/12 | — | Pendiente | Pendiente | Inicio en paralelo con It. 5, sujeto al contrato de citas
7 | Construcción | Solicitudes médicas. CU11 solicitar, CU12 prescribir seguimientos, CU13 consultar estado | 24/11 | 04/12 | — | it07 0.1.0-SNAPSHOT | 0.1.0 · CU11 | Adelanto respecto a D-010 por registrar
8 | Construcción | Agendas y listas de espera. CU14 consultar agendas, CU26 jornadas, CU27 listas de espera, CU28 prioridades | 17/11 | 03/12 | — | agendas 0.1.0-SNAPSHOT, en rama | Pendiente | Trabajo adelantado por registrar
9 | Construcción | Notificaciones. CU05 citas y recordatorios, CU06 preparación, CU07 informe disponible | 05/12 | 11/12 | — | Pendiente | Pendiente | Traslado del CU09 pendiente de aprobar
10 | Construcción | Realización e informes clínicos. CU17 realización, CU18 incidencias, CU15 crear informes, CU16 consultar informes e imágenes | 05/12 | 10/12 | — | Pendiente | Pendiente | —
11 | Construcción | Seguimiento del paciente. CU08 historial, CU10 seguimientos, CU09 incidencias y encuestas | 30/11 | 11/12 | — | Pendiente | Pendiente | Trabajo adelantado y traslado del CU09 por registrar
12 | Construcción | Informes de gestión. CU30 ocupación, CU31 espera, CU32 cancelaciones | 24/11 | 09/12 | — | it12 0.1.0-SNAPSHOT | 0.1.0 · CU30 | Trabajo adelantado por registrar
13 | Construcción | Estadísticas. CU19 estadísticas del médico, CU41 estadísticas globales | 09/12 | 11/12 | — | Pendiente | Pendiente | —
14 | Transición | Integración final, regresión, despliegue y manual | 12/12 | 14/12 | — | Según los módulos incluidos | Pendiente | Entrega el 15/12







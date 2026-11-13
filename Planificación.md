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





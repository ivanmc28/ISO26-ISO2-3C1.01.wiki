# Diseño de pruebas · CU31 – Generar informes de tiempos de espera

**Requisito:** RF31 · **Iteración:** 12 · **Módulo:** `it12` · **Issue:** [#52](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/52)

## Comportamiento esperado

El personal administrativo elige un periodo y, si quiere, un tipo de prueba. El informe da el número de solicitudes del periodo, cuántas tienen cita y el tiempo medio y máximo, en días, entre la solicitud y la cita. Si no se indica tipo, o viene en blanco, se cuentan todos los tipos. Las solicitudes que aún no tienen cita se cuentan, pero no entran en el medio ni en el máximo. El informe se exporta a CSV; la impresión queda fuera.

## Bloque 1 · Cálculo del informe (`InformeTiemposEspera`)

Pruebas JUnit en `it12/src/test/java/es/uclm/esi/iso2/informes/InformeTiemposEsperaTest.java`. Las solicitudes se simulan con una `FuenteEsperas` en memoria (las reales son de otra iteración).

| ID | Regla | Prueba | Resultado esperado | Técnica |
|---|---|---|---|---|
| CP31-01 | Medio y máximo por tipo | `medioYMaximoPorTipo` | Tipo `rm` (sin distinguir mayúsculas): 3 solicitudes, 2 con cita, medio 7 días y máximo 10. La que no tiene cita no cuenta para el tiempo | Equivalencia |
| CP31-02 | Sin tipo de prueba | `todosLosTiposSiNoSeIndica` | Tipo nulo o en blanco: se cuentan las solicitudes de todos los tipos | Equivalencia y valores límite |
| CP31-03 | Periodo sin solicitudes | `periodoSinSolicitudesDaCeros` | Informe con ceros, sin error | Valores límite |
| CP31-04 | Periodo no válido | `periodoInvalido` | Inicio o fin nulos, inicio después del fin o fuente nula: `IllegalArgumentException` | Valores límite |
| CP31-05 | Exportar | `exportaCsv` | CSV con cabecera y una línea con el periodo, el tipo (`TODOS` si no se indica) y los datos; informe nulo rechazado | Equivalencia |
| CP31-06 | Datos de la solicitud | `validaSolicitud` | Identificador, tipo o fecha de solicitud ausentes, o cita anterior a la solicitud: `IllegalArgumentException` | Conjetura de errores |

**Ejecución:** `mvn -B verify` desde la raíz. Cobertura mínima de líneas por módulo: 75 %.

## Resultado de los tests

CU31 está en `develop`. Los datos son de la última ejecución, sobre la rama de CU30, que ya incluye este caso de uso.

Ejecución de `mvn -B clean verify` en `feature/CU30` (PR [#106](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/106)) el 08/12/2026, sobre `develop` con CU32 ya fusionado: `BUILD SUCCESS`, 487 pruebas entre todos los módulos, 0 fallos y 0 errores.

| Módulo | Pruebas | Fallos | Errores | Cobertura de líneas | Cobertura de ramas |
|---|:---:|:---:|:---:|:---:|:---:|
| `it12` | 47 | 0 | 0 | 96,90 % | 91,95 % |

Mínimo exigido: 75 % de líneas por módulo.

**Informe de JaCoCo**

![JaCoCo de it12](imagenes/CU30-jacoco-it12.png)

# Diseño de pruebas · CU32 – Generar informes de cancelaciones

**Requisito:** RF32 · **Iteración:** 12 · **Módulo:** `it12` · **Issue:** [#53](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/53)

## Comportamiento esperado

El personal administrativo elige un periodo y obtiene el número de citas canceladas y su desglose por motivo, con el porcentaje de cada uno. Los límites del periodo se incluyen. El informe se exporta a CSV; la impresión queda fuera.

## Bloque 1 · Cálculo del informe (`InformeCancelaciones`)

Pruebas JUnit en `it12/src/test/java/es/uclm/esi/iso2/informes/InformeCancelacionesTest.java`. Las cancelaciones se simulan con una `FuenteCancelaciones` en memoria (las reales son de otra iteración).

| ID | Regla | Prueba | Resultado esperado | Técnica |
|---|---|---|---|---|
| CP32-01 | Total y motivos | `cuentaTotalYMotivosEnElPeriodoConLimitesIncluidos` | Cuenta las del primer y el último día, no las de fuera del periodo, y desglosa por motivo con su porcentaje | Valores límite |
| CP32-02 | Un solo día | `unSoloDia` | Inicio igual al fin: solo las de ese día | Valores límite |
| CP32-03 | Sin cancelaciones | `sinCancelacionesEnElPeriodo` y `fuenteSinListaDevuelveInformeVacio` | Informe vacío con total 0 | Equivalencia |
| CP32-04 | Periodo y fuente no válidos | `periodoInvalido` y `fuenteNula` | `IllegalArgumentException` | Valores límite y equivalencia |
| CP32-05 | Motivos escritos distinto | `motivosConEspaciosSeAgrupan` | Un mismo motivo con espacios de más cuenta como uno | Conjetura de errores |
| CP32-06 | Exportar | `exportaCsv`, `exportaCsvVacio` y `exportarInformeNulo` | CSV con una línea por motivo y la fila `TOTAL`, con `;` y comillas escapados; vacío: cabecera y `TOTAL;0;0.00`; nulo rechazado | Equivalencia y conjetura de errores |
| CP32-07 | Datos de la cancelación | `cancelacionInvalida` | Identificador, fecha, motivo o quién cancela ausentes: `IllegalArgumentException` | Conjetura de errores |

**Ejecución:** `mvn -B verify` desde la raíz. Cobertura mínima de líneas por módulo: 75 %.

## Resultado de los tests

CU32 está en `develop` (PR [#69](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/69)). Los datos son de la última ejecución, sobre la rama de CU30, que ya incluye este caso de uso.

Ejecución de `mvn -B clean verify` en `feature/CU30` (PR [#106](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/106)) el 08/12/2026, sobre `develop` con CU32 ya fusionado: `BUILD SUCCESS`, 487 pruebas entre todos los módulos, 0 fallos y 0 errores.

| Módulo | Pruebas | Fallos | Errores | Cobertura de líneas | Cobertura de ramas |
|---|:---:|:---:|:---:|:---:|:---:|
| `it12` | 47 | 0 | 0 | 96,90 % | 91,95 % |

Mínimo exigido: 75 % de líneas por módulo.

**Informe de JaCoCo**

![JaCoCo de it12](imagenes/CU30-jacoco-it12.png)

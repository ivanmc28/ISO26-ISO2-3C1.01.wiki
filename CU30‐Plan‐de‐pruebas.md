# Diseño de pruebas · CU30 – Generar informes de ocupación de agendas

**Requisito:** RF30 · **Iteración:** 12 · **Módulos:** `it12` y `cliente` · **Issues:** [#51](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/51) y [#73](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/issues/73) (pantalla)

## Comportamiento esperado

El personal administrativo elige un periodo y obtiene, por cada agenda, las franjas que tiene en ese periodo, cuántas están ocupadas y el porcentaje de ocupación. El informe se puede exportar a CSV.

## Bloque 1 · Cálculo del informe (`InformeOcupacion`)

Pruebas JUnit en `it12/src/test/java/es/uclm/esi/iso2/informes/InformeOcupacionTest.java`. Las agendas se simulan con una `FuenteAgendas` en memoria (las reales son de otra iteración).

| Criterio de aceptación | Pruebas |
|---|---|
| Se puede elegir el periodo | límites incluidos, un solo día, sin franjas en el periodo, periodo nulo, desde > hasta |
| Porcentaje de ocupación por agenda | varias agendas, agenda sin franjas (0 %), sin agendas, fuente nula |
| Exportar o imprimir | exportación CSV (formato, escape de `;` y comillas, informe vacío, informe nulo) |
| Pasa los tests | `mvn -B -q verify` |

## Bloque 2 · Operación HTTP en `ServidorInformes` (`GET /informes/ocupacion`)

Parámetros `desde` y `hasta` (`AAAA-MM-DD`, ambos incluidos) y, opcional, `formato=csv`. Solo para el personal administrativo. Pruebas en `it12/src/test/java/es/uclm/esi/iso2/informes/ServidorInformesTest.java`.

| ID | Regla | Entradas | Resultado esperado | Técnica |
|---|---|---|---|---|
| CP30-20 | Ocupación del periodo | Dos días con franjas antes, dentro y después; una agenda sin franjas | `200`, una línea por agenda: 4 franjas, 3 ocupadas, 75.00; y 0 % | Valores límite |
| CP30-21 | Exportar | `formato=csv` | `200` `text/csv` como descarga `ocupacion-agendas.csv`, con `;` escapado | Clases de equivalencia |
| CP30-22 | Periodo o formato no válidos | Falta una fecha, fecha vacía, formato `10/01/2027`, `2027-02-30`, desde > hasta, `formato=pdf` | `400` con el motivo | Valores límite y conjetura de errores |
| CP30-23 | Solo administrativos | Cada rol distinto de `ADMINISTRATIVO` | `403` | Clases de equivalencia |
| CP30-24 | Sesión obligatoria | Sin cabecera, token inválido y esquema Basic | `401` con `WWW-Authenticate` | Clases de equivalencia |
| CP30-25 | Método y ruta | `POST` y una ruta desconocida | `405` (`Allow: GET`) y `404` | Conjetura de errores |
| CP30-26 | Datos de demostración | Un día cualquiera | Tres agendas con 8 franjas y ocupación entre 0 y 100 % | Clases de equivalencia |

## Bloque 3 · Pantalla JavaFX (`AplicacionInformesOcupacion`)

Dos selectores de fecha (por defecto, del día 1 del mes a hoy), «Generar informe», una tabla con agenda, franjas, ocupadas y % de ocupación, y «Exportar CSV», que guarda el informe mostrado en el fichero que se elija.

| ID | Regla | Entradas | Resultado esperado | Técnica |
|---|---|---|---|---|
| CP30-27 | Contrato con el servidor | Cliente contra un servidor HTTP de prueba | Envía la sesión y el periodo; interpreta las filas (porcentaje con coma), la lista vacía, una fila incompleta y los errores | Clases de equivalencia |
| CP30-28 | Contrato de exportación | Pedir el CSV | Añade `formato=csv` al mismo periodo | Clases de equivalencia |
| CP30-29 | Estado inicial | Abrir la pantalla | Mes en curso y «Exportar CSV» deshabilitado | Clases de equivalencia |
| CP30-30 | Generar | Periodo válido | Botón bloqueado hasta la respuesta; tabla con las agendas; se habilita exportar | Clases de equivalencia |
| CP30-31 | Periodo en la pantalla | desde > hasta; una fecha vacía | Aviso sin llamar al servidor | Valores límite |
| CP30-32 | Errores al generar | `403`, informe vacío y fallo de conexión | Mensaje; no se puede exportar | Conjetura de errores |
| CP30-33 | Exportar | Informe generado y fichero elegido | El CSV recibido se guarda tal cual en el fichero | Clases de equivalencia |
| CP30-34 | Errores al exportar | Cancelar el selector, fichero no escribible, `401`, fallo de conexión, cambiar el periodo | No hace nada; avisos; al cambiar el periodo hay que volver a generar | Conjetura de errores |

**Ejecución:** `mvn -B verify` desde la raíz.

## Resultado de los tests

Ejecución de `mvn -B clean verify` en `feature/CU30` (PR [#106](https://github.com/ivanmc28/ISO26-ISO2-3C1.01/pull/106)) el 08/12/2026, sobre `develop` con CU32 ya fusionado: `BUILD SUCCESS`, 487 pruebas entre todos los módulos, 0 fallos y 0 errores.

| Módulo | Pruebas | Fallos | Errores | Cobertura de líneas | Cobertura de ramas |
|---|:---:|:---:|:---:|:---:|:---:|
| `it12` | 47 | 0 | 0 | 96,90 % | 91,95 % |
| `cliente` | 82 | 0 | 0 | 94,90 % | 84,48 % |

Mínimo exigido: 75 % de líneas por módulo.

**Informes de JaCoCo**

![JaCoCo de it12](imagenes/CU30-jacoco-it12.png)

![JaCoCo de cliente](imagenes/CU30-jacoco-cliente.png)
